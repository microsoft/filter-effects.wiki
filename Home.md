# Architecture #

The example architecture is kept simple; the main functionality is implemented in two classes: [MainPage](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/MainPage.xaml.cs) and [FilterPreviewPage](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPreviewPage.xaml.cs). However, for easy addition of new filters, a simple, abstract base class for each filter is implemented, namely [AbstractFilter](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/AbstractFilter.cs). Implementing a filter requires but few lines of code (see, for example, [CartoonFilter.cs](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/CartoonFilter.cs)). [DataContext class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/DataContext.cs) implements the singleton pattern and holds the memory streams of camera data. [FilterPropertiesControl class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPropertiesControl.xaml.cs) is custom XAML control which is populated by a concrete filter class. The control is composed of other controls which can be used to manipulate the properties of the filter associated with the control.

# Accessing the captured photo #

The data of the captured photo is owned by `MainPage` class (see [MainPage.xaml.cs](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/MainPage.xaml.cs)):

```c#
DataContext dataContext = FilterEffects.DataContext.Singleton;

// Reset the streams
dataContext.ImageStream.Seek(0, SeekOrigin.Begin);
dataContext.ThumbStream.Seek(0, SeekOrigin.Begin);

CameraCaptureSequence sequence = _photoCaptureDevice.CreateCaptureSequence(1);
sequence.Frames[0].CaptureStream = dataContext.ImageStream.AsOutputStream();
sequence.Frames[0].ThumbnailStream = dataContext.ThumbStream.AsOutputStream();

await _photoCaptureDevice.PrepareCaptureSequenceAsync(sequence);
await sequence.StartCaptureAsync();
```

Note that you need `ID_CAP_ISV_CAMERA` capability to access camera device.

# Processing the image #

The images are processed by the `FilterPreviewPage` class:

```c#
// Create a session that we will use with all the filters
IBuffer buffer = dataContext.ImageStream.GetWindowsRuntimeBuffer();
EditingSession session = new EditingSession(buffer);

// Perform the filtering
using (session)
{
    foreach (AbstractFilter filter in _filters)
    {
        filter.SetBuffer(buffer);
        filter.DefineFilter(session);

        await filter.RenderToBitmapAsync(session);
        session.UndoAll();
    }
}
```

Each filter implements the abstract method `DefineFilter()`. Here is an example of how it is implemented in  [CartoonFilter.cs](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/CartoonFilter.cs):

```c#
public override void DefineFilter(EditingSession session)
{
    session.AddFilter(FilterFactory.CreateCartoonFilter(_distinctEdges));
}
```

`RenderToBitmapAsync()` is implemented by the base class:

```c#
public async Task RenderToBitmapAsync(EditingSession session)
{
    await session.RenderToBitmapAsync(_filteredBitmap, OutputOption.PreserveAspectRatio);
    _previewBitmap.Invalidate(); // Force a redraw
}
```

# Rendering the processed image to JPEG format #

For preview images we used the thumb data stream, but for the image to be saved, let's use the `CaptureStream` for better quality:

```c#
AbstractFilter filter = _filters[selectedIndex];
EditingSession session = new EditingSession(dataContext.ImageStream.GetWindowsRuntimeBuffer());

using (session)
{
    filter.DefineFilter(session);
    IBuffer data = await session.RenderToJpegAsync();
    ...
```

# Saving the rendered image into media library #

```c#
MediaLibrary library = new MediaLibrary();

// data is IBuffer instance that contains the rendered JPEG image:
// IBuffer data = await session.RenderToJpegAsync();
library.SavePictureToCameraRoll(FileNamePrefix + DateTime.Now.ToString() + ".jpg", data.AsStream());
```

Note that you need `ID_CAP_MEDIALIB_PHOTO` capability to store images into the media library.

# Adding a new filter #

You can modify the existing filter or you can easily add a new one. For a new filter, just implement [the abstract base class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/AbstractFilter.cs). Basically, the only method you need to implement is `DefineFilter()`. Tip: For an easy start, copy the source of any of the existing filters. To add the new filter to the collection, just add a new line to `CreateFilters()` method of [FilterPreviewPage](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPreviewPage.xaml.cs) class:

```c#
private void CreateFilters()
{
    _filters = new List<AbstractFilter>();
    _filters.Add(new OriginalImageFilter()); // This is for the original image and has no effects
    _filters.Add(new CarShowFilter());
    _filters.Add(new SadHipsterFilter());
    _filters.Add(new EightiesPopSongFilter());
    _filters.Add(new CartoonFilter());
    _filters.Add(new MyNewFilter()); // <-- This is the line to add
}
```

# Creating a custom control to modify the filter properties #

The `FilterPropertiesControl` class, implemented in [FilterPropertiesControl.xaml](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPropertiesControl.xaml) and [FilterPropertiesControl.xaml.cs](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPropertiesControl.xaml.cs), is placeholder for custom controls used to manipulate the filter properties. Since different filters have different kind of parameters, the controls are filter specific. Thus, a concrete filter class, derived from `AbstractFilter`, has to know how to populate the controls. Below is an example of how the controls are populated for the [CarShowFilter class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/CarShowFilter.cs):

```c#
public override bool AttachControl(FilterPropertiesControl control)
{
    _control = control;
    Grid grid = new Grid();

    int rowIndex = 0;
    TextBlock brightnessText = new TextBlock();
    brightnessText.Text = AppResources.Brightness;
    Grid.SetRow(brightnessText, rowIndex++);

    Slider brightnessSlider = new Slider();
    brightnessSlider.Minimum = 0.0;
    brightnessSlider.Maximum = 1.0;
    brightnessSlider.Value = _brightness;
    brightnessSlider.ValueChanged += brightnessSlider_ValueChanged;
    Grid.SetRow(brightnessSlider, rowIndex++);

    TextBlock saturationText = new TextBlock();
    saturationText.Text = AppResources.Saturation;
    Grid.SetRow(saturationText, rowIndex++);

    Slider saturationSlider = new Slider();
    saturationSlider.Minimum = 0.0;
    saturationSlider.Maximum = 1.0;
    saturationSlider.Value = _saturation;
    saturationSlider.ValueChanged += saturationSlider_ValueChanged;
    Grid.SetRow(saturationSlider, rowIndex++);

    TextBlock lomoVignettingText = new TextBlock();
    lomoVignettingText.Text = AppResources.LomoVignetting;
    Grid.SetRow(lomoVignettingText, rowIndex++);
    RadioButton lowRadioButton = new RadioButton();
    lowRadioButton.GroupName = _lomoVignettingGroup;
    TextBlock textBlock = new TextBlock();
    textBlock.Text = AppResources.Low;
    lowRadioButton.Content = textBlock;
    lowRadioButton.Checked += lowRadioButton_Checked;
    Grid.SetRow(lowRadioButton, rowIndex++);

    RadioButton medRadioButton = new RadioButton();
    medRadioButton.GroupName = _lomoVignettingGroup;
    textBlock = new TextBlock();
    textBlock.Text = AppResources.Medium;
    medRadioButton.Content = textBlock;
    medRadioButton.Checked += medRadioButton_Checked;
    Grid.SetRow(medRadioButton, rowIndex++);

    RadioButton highRadioButton = new RadioButton();
    highRadioButton.GroupName = _lomoVignettingGroup;
    textBlock = new TextBlock();
    textBlock.Text = AppResources.High;
    highRadioButton.Content = textBlock;
    highRadioButton.Checked += highRadioButton_Checked;
    Grid.SetRow(highRadioButton, rowIndex++);

    switch (_lomoVignetting)
    {
        case LomoVignetting.Low: lowRadioButton.IsChecked = true; break;
        case LomoVignetting.Medium: medRadioButton.IsChecked = true; break;
        case LomoVignetting.High: highRadioButton.IsChecked = true; break;
    }

    for (int i = 0; i < rowIndex; ++i)
    {
        RowDefinition rd = new RowDefinition();
        grid.RowDefinitions.Add(rd);
    }

    grid.Children.Add(brightnessText);
    grid.Children.Add(brightnessSlider);
    grid.Children.Add(saturationText);
    grid.Children.Add(saturationSlider);
    grid.Children.Add(lomoVignettingText);
    grid.Children.Add(lowRadioButton);
    grid.Children.Add(medRadioButton);
    grid.Children.Add(highRadioButton);

    control.ControlsContainer.Children.Add(grid);
            
    return true;
}
```

# See also #

* [Camera Explorer example](https://github.com/nokia-developer/camera-explorer) for advanced camera implementation

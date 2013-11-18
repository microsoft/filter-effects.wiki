![Screenshot 1](https://raw.github.com/nokia-developer/filter-effects/master/doc/screenshots/filter_effects_ss_3_small.png)&nbsp;
![Screenshot 2](https://raw.github.com/nokia-developer/filter-effects/master/doc/screenshots/filter_effects_ss_4_small.png)&nbsp;
![Screenshot 3](https://raw.github.com/nokia-developer/filter-effects/master/doc/screenshots/filter_effects_ss_8_small.png)

# Overview #

![Architecture](https://raw.github.com/nokia-developer/filter-effects/master/doc/filter_effects_architecture.png)

The example architecture is kept simple; the main functionality is implemented in two classes: [MainPage](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/MainPage.xaml.cs) and [FilterPreviewPage](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPreviewPage.xaml.cs). However, for easy addition of new filters, a simple, abstract base class for each filter is implemented, namely [AbstractFilter](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/AbstractFilter.cs). Implementing a filter requires but few lines of code (see, for example, [CartoonFilter.cs](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/CartoonFilter.cs)). [DataContext class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/DataContext.cs) implements the singleton pattern and holds the memory streams of camera data. [FilterPropertiesControl class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPropertiesControl.xaml.cs) is a custom XAML control which is populated by a concrete filter class. The control is composed of other controls which can be used to manipulate the properties of the filter associated with the control.

# Capturing a photo #

The implementation for capturing a photo is located in the `MainPage` class (see [MainPage.xaml.cs](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/MainPage.xaml.cs)). The class for capturing photos, provided by the Windows Phone framework, is [PhotoCaptureDevice](http://msdn.microsoft.com/en-us/windowsphone/windows.phone.media.capture.photocapturedevice%28v=vs.105%29.aspx). To initialise the class instance, you must provide the sensor location, defining which physical camera to use (front or back), and the resolution for the images to capture. Initialising the camera may take a while, so it must be done asynchronously to avoid blocking the user interface (UI):

```c#
private PhotoCaptureDevice _photoCaptureDevice = null; // Class member

...

private async Task InitializeCamera(CameraSensorLocation sensorLocation)
{
    ...

    PhotoCaptureDevice device = await PhotoCaptureDevice.OpenAsync(sensorLocation, initialResolution);
    await device.SetPreviewResolutionAsync(previewResolution);
    await device.SetCaptureResolutionAsync(captureResolution);
    _photoCaptureDevice = device;
}
```

Capturing a photo is implemented `MainPage.Capture()`:

```c#
private async Task Capture()
{
    ...

    DataContext dataContext = FilterEffects.DataContext.Singleton;

    // Reset the streams
    dataContext.ImageStream.Seek(0, SeekOrigin.Begin);
    dataContext.ThumbStream.Seek(0, SeekOrigin.Begin);

    CameraCaptureSequence sequence = _photoCaptureDevice.CreateCaptureSequence(1);
    sequence.Frames[0].CaptureStream = dataContext.ImageStream.AsOutputStream();
    sequence.Frames[0].ThumbnailStream = dataContext.ThumbStream.AsOutputStream();

    await _photoCaptureDevice.PrepareCaptureSequenceAsync(sequence);
    await sequence.StartCaptureAsync();

    ...
```

Note that you need `ID_CAP_ISV_CAMERA` capability to access the camera device.

# Processing the image data #

The image processing is managed (**but not implemented**) by the [FilterPreviewPage class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPreviewPage.xaml.cs):

```c#
private async void CreatePreviewImages()
{
    DataContext dataContext = FilterEffects.DataContext.Singleton;

    ...

    foreach (AbstractFilter filter in _filters)
    {
        filter.Buffer = dataContext.ImageStream.GetWindowsRuntimeBuffer();
        filter.Apply();
    }
}
```

Most of the image processing logic is implemented in the abstract base class, [AbstractFilter](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/AbstractFilter.cs). The derived classes only define the filters to use and their properties; each filter implements the abstract method `SetFilters()`. Here is an example of how it is implemented in [CarShowFilter.cs](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/CarShowFilter.cs):

```c#
public class CarShowFilter : AbstractFilter
{
    ...

    protected LomoFilter _lomoFilter; // Class member

    ...

    protected override void SetFilters(FilterEffect effect)
    {
        effect.Filters = new List<IFilter>() { _lomoFilter };
    }
```

Calling `AbstractFilter.Apply()` will schedule an image processing procedure. If there is no queue, the buffer is processed right away (in `AbstractFilter.Render()`):

```c#
public abstract class AbstractFilter : IDisposable
{
    ...

    // Members
    private FilterEffect _effect; // The filters are set by the derived class in SetFilters()
    private WriteableBitmap _previewBitmap; // This is bound to the preview image shown on the screen
    private WriteableBitmap _tmpBitmap;

    ...

    protected async void Render()
    {
        ...

        // Render the filters first to the temporary bitmap and copy the changes then to the preview bitmap
        using (WriteableBitmapRenderer renderer = new WriteableBitmapRenderer(_effect, _tmpBitmap))
        {
            await renderer.RenderAsync();
        }

        _tmpBitmap.Pixels.CopyTo(_previewBitmap.Pixels, 0);
        _previewBitmap.Invalidate(); // Force a redraw
    
        ...
```

# Modifying the filter properties #

## Creating a custom control to modify the filter properties ##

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
    brightnessSlider.Value = _lomoFilter.Brightness;
    brightnessSlider.ValueChanged += brightnessSlider_ValueChanged;
    Grid.SetRow(brightnessSlider, rowIndex++);

    TextBlock saturationText = new TextBlock();
    saturationText.Text = AppResources.Saturation;
    Grid.SetRow(saturationText, rowIndex++);

    Slider saturationSlider = new Slider();
    saturationSlider.Minimum = 0.0;
    saturationSlider.Maximum = 1.0;
    saturationSlider.Value = _lomoFilter.Saturation;
    saturationSlider.ValueChanged += saturationSlider_ValueChanged;
    Grid.SetRow(saturationSlider, rowIndex++);

    TextBlock lomoVignettingText = new TextBlock();
    lomoVignettingText.Text = AppResources.LomoVignetting;
    Grid.SetRow(lomoVignettingText, rowIndex++);

    RadioButton highRadioButton = new RadioButton();
    highRadioButton.GroupName = _lomoVignettingGroup;
    TextBlock textBlock = new TextBlock();
    textBlock.Text = AppResources.High;
    highRadioButton.Content = textBlock;
    highRadioButton.Checked += highRadioButton_Checked;
    Grid.SetRow(highRadioButton, rowIndex++);

    RadioButton medRadioButton = new RadioButton();
    medRadioButton.GroupName = _lomoVignettingGroup;
    textBlock = new TextBlock();
    textBlock.Text = AppResources.Medium;
    medRadioButton.Content = textBlock;
    medRadioButton.Checked += medRadioButton_Checked;
    Grid.SetRow(medRadioButton, rowIndex++);

    RadioButton lowRadioButton = new RadioButton();
    lowRadioButton.GroupName = _lomoVignettingGroup;
    textBlock = new TextBlock();
    textBlock.Text = AppResources.Low;
    lowRadioButton.Content = textBlock;
    lowRadioButton.Checked += lowRadioButton_Checked;
    Grid.SetRow(lowRadioButton, rowIndex++);

    switch (_lomoFilter.LomoVignetting)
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

## Modifying filter properties on the fly ##

When you want to modify the filter properties so that the changes can be previewed instantaneously while maintaining smooth user experience, you are faced with two problems:

1. If the filter property value changes when the rendering process is ongoing, `InvalidOperationException` is thrown.
2. Rendering to a bitmap which is already being used for rendering may lead to unexpected results.

One could think that catching the exception thrown in case 1 would suffice, but then the user might start wondering why the changes he wanted to make did not have an effect to the image. In addition to the poor user experience (UX), you would still have to deal with the second issue.

To solve both problems, a simple state machine can be implemented. In [AbstractFilter class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/AbstractFilter.cs) we have defined three states and declared a property, `State`, to keep track of the current state:

```c#
public abstract class AbstractFilter : IDisposable
{
    protected enum States
    {
        Wait = 0,
        Apply,
        Schedule
    };

    private States _state = States.Wait;
    protected States State
    {
        get
        {
            return _state;
        }
        set
        {
            if (_state != value)
            {
                _state = value;
            }
        }
    } 
```

The transitions are as follows:
* `Wait` to `Apply` when a request for processing is received.
* `Apply` to `Schedule` when a new request is received while processing the previous request.
* `Schedule` to `Apply` when the previous processing is complete and a pending request is taken to processing.
* `Apply` to `Wait` when the previous processing is complete and no request is pending.

The state is managed by two methods in `AbstractFilter` class: `Apply()` which is public and `Render()` which is protected:

```c#
public void Apply()
{
    switch (State)
    {
        case States.Wait: // State machine transition: Wait -> Apply
            State = States.Apply;
            Render(); // Apply the filter
            break;
        case States.Apply: // State machine transition: Apply -> Schedule
            State = States.Schedule;
            break;
        default:
            // Do nothing
            break;
    }
}
```

As you can notice, `Render()` –- which does the actual processing –- will only be called when the current state is `Wait`.

```c#
protected async void Render()
{
    // Apply the pending changes to the filter(s)
    foreach (var change in _changes)
    {
        change();
    }

    _changes.Clear();

    // Render the filters first to the temporary bitmap and copy the changes then to the preview bitmap
    using (WriteableBitmapRenderer renderer = new WriteableBitmapRenderer(_effect, _tmpBitmap))
    {
        await renderer.RenderAsync();
    }

    _tmpBitmap.Pixels.CopyTo(_previewBitmap.Pixels, 0);
    _previewBitmap.Invalidate(); // Force a redraw

    switch (State)
    {
        case States.Apply: // State machine transition : Apply -> Wait
            State = States.Wait;
            break;
        case States.Schedule: // State machine transition: Schedule -> Apply
            State = States.Apply;
            Render(); // Apply the filter
            break;
        default:
            // Do nothing
            break;
    }
}
```

Note that some of the error handling is omitted from the snippet above. Pay also attention to the part in the beginning of the method, namely this part:

```c#
    // Apply the pending changes to the filter(s)
    foreach (var change in _changes)
    {
        change();
    }

    _changes.Clear();
```

The type of `_changes` is `List<Action>` and it is a protected member variable of the class `AbstractFilter`. The list is populated by the derived classes; every single change to filter properties is added to the list before a new request to process the image is made. This is how we can **generalise the property change** regardless of the filter or the type of the property. Here, for example, is the code for when the user adjusts the `Brightness` property of the lomo filter in [CarShowFilter](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/CarShowFilter.cs):

```c#
protected void brightnessSlider_ValueChanged(object sender, System.Windows.RoutedPropertyChangedEventArgs<double> e)
{
    _changes.Add(() => { _lomoFilter.Brightness = 1.0 - e.NewValue; });
    Apply();
    _control.NotifyManipulated();
}
```

# Saving the processed image #

The image saving is implemented in `FilterPreviewPage.SaveButton_Click()` method:

```c#
private async void SaveButton_Click(object sender, EventArgs e)
{
    ...

    AbstractFilter filter = _filters[selectedIndex];
    IBuffer buffer = await filter.RenderJpegAsync(dataContext.ImageStream.GetWindowsRuntimeBuffer());
    ...
```

Note that a separate helper method, `RenderJpegAsync()`, is implemented by the [AbstractFilter class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/AbstractFilter.cs):

```c#
public async Task<IBuffer> RenderJpegAsync(IBuffer buffer)
{
    using (BufferImageSource source = new BufferImageSource(buffer))
    using (JpegRenderer renderer = new JpegRenderer(_effect))
    {
        return await renderer.RenderAsync();
    }
}
```

After the image data has been processed and the filtered image data is rendered to the buffer, it can be saved to the camera roll in media library (in `FilterPreviewPage.SaveButton_Click()`):

```c#
    ...

    using (MediaLibrary library = new MediaLibrary())
    {
        library.SavePictureToCameraRoll(FileNamePrefix + DateTime.Now.ToString() + ".jpg", buffer.AsStream());
    }

    ...
```

Note that you need `ID_CAP_MEDIALIB_PHOTO` capability to store images into the media library.

# Extending the example with a new filter #

You can modify the existing filter, or you can easily add a new one. For a new filter, just implement [the abstract base class](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/AbstractFilter.cs). Basically, the only method you need to implement is `SetFilters()`.

**Tip:** For an easy start, copy the source of any of the existing filters. To add the new filter to the collection, just add a new line to `CreateFilters()` method of [FilterPreviewPage](https://github.com/nokia-developer/filter-effects/blob/master/FilterEffects/FilterPreviewPage.xaml.cs) class:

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

# Further reading #

* Nokia Imaging SDK in [the Nokia Lumia Developer's Library](http://developer.nokia.com/Resources/Library/Lumia/#!nokia-imaging-sdk.html)
* [Nokia Imaging SDK API Reference](http://developer.nokia.com/Resources/Library/Imaging_API_Ref/#!index.html)
* Wiki article: [Optimizing Imaging SDK use for rapidly changing filter parameters](http://developer.nokia.com/Community/Wiki/Optimizing_Imaging_SDK_use_for_rapidly_changing_filter_parameters) by Verdavaine Yan

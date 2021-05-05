[This page is work-in-progress]

For the HF to persist Form metrics, the Form will need to implement the `IMetrics` interface. Any arbitrary information can be stored and retrieved for the form and any controls within interface using `SetMetrics` and `GetMetrics`.

## Implementing `IMetrics`
To begin adding support for metrics to your `Form` (and, optionally, any child controls), specify the `IMetrics` interface on your `Form` class. In this example, we'll be adding metrics to a non-modal `Settings` form. The modality of the form is explicitly mentioned here as a Settings form would typically be modal, but in this example we're being non-modal and storing the form's `WindowState` for a more complete example.

```csharp
internal partial class Settings : Form, IMetrics
{
    // Form body
}
```

Now that we've specified we're implementing `IMetrics`, we'll need to implement the relevant members of the interface. First, we start by giving this particular metrics "bag" a name; a unique name should be specified for each IMetrics implementation as to not clash with other implementations that we may have elsewhere (eg. the application's main form).

```csharp
public string MetricsName => "Settings";
```

Now that we've named our implementation, we should define the class that will contain our metrics; the contents of the class will be (de)serialised to/from disk as-and-when required. The class needs to derive from `Metric`.

In this example, we'll be storing the size of the form, its location, state (`Normal`, `Maximized`, `Minimized`), and the currently-active `TabPage` of a `TabControl`.

```csharp
/// <summary>Contains metric information for the <see cref="Settings"/> form.</summary>
public class SettingsMetrics : Metric
{
    public Point Location;
    public Size Size;
    public FormWindowState State;

    public string ActiveTabPageName;
}
```

...
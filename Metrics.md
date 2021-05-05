_[This page is work-in-progress as the Forms support in Hiroix Framework is being reworked slightly to make the below easier]_

For HF to persist metrics for a Form and/or its children, the Form will need to implement the `IMetrics` interface. Any arbitrary information can be stored and retrieved for the form and any controls within interface using `SetMetrics` and `GetMetrics`.

## Implementing `IMetrics`
To begin adding support for metrics to our `Form` (and, optionally, any child controls), specify the `IMetrics` interface on your `Form` class. In this example, we'll be adding metrics to a non-modal `Settings` form. The modality of the form is explicitly mentioned here as a Settings form would typically be modal, but in this example we're being non-modal so we can store the form's `WindowState` for a more complete example.

```csharp
internal partial class Settings : Form, IMetrics
{
    // Form body
}
```

We'll need a class to define the metrics we'll be storing. The contents of the class will be (de)serialised to/from disk as-and-when required. The class needs to derive from `Metric`.

In this example, we'll be storing the size of the form, its location, state (`Normal`, `Maximized`, `Minimized`), and the currently-active `TabPage` of a `TabControl`.

```csharp
/// <summary>Contains metric information for the <see cref="Settings"/> form.</summary>
public class SettingsMetrics : Metric
{
    public Point Location { get; set; }
    public Size Size { get; set; }
    public FormWindowState State { get; set; }

    public string ActiveTabPageName { get; set; }
}
```

Now that we've specified we're implementing `IMetrics` and the class which to contain the metric information, we'll need to implement the relevant members of the interface.

### MetricsName
First, we start by giving this particular metrics "bag" a name; a unique name should be specified for each `IMetric`s implementation as to not clash with other implementations that we may have elsewhere (eg. the application's main form) as all `IMetric` are stored within a single collection. We're using the name of the current Form, here (eg. `Settings`).

```csharp
public string MetricsName => this.Name;
```

Next, we'll need to provide the Setting and Getting implementations.

### SetMetrics
`SetMetrics` is used for setting - that is, storing - current metric information, which is then persisted out to disk. This involves creating an instance of our previously-defined `SettingsMetrics` class, setting its relevant properties, and then inserting it within the main metrics collection.

```csharp
public void SetMetrics(MetricsFile file)
{
    SettingsMetrics metrics = new()
    {
        Location = this.Location,
        Size = this.Size,
        ActiveTabPageName = this.tabMain.SelectedTab.Name
    };

    file.Set(this, metrics);
}
```
For the Hiroix Framework to persist metrics for a Form and - optionally - its children, the Form will need to implement the `IMetrics` interface. Any arbitrary information can be stored and retrieved for the form (and any controls) using `SetMetrics` and `GetMetrics`.

## Implementing `IMetrics`
To begin adding support for metrics to our `Form` (and, optionally, any child controls), specify the `IMetrics` interface on your `Form` class. In this example, we'll be adding metrics to a non-modal `Settings` form. The modality of the form is explicitly mentioned here as a Settings form would typically be modal, but in this example we're being non-modal so we can store the form's `WindowState` for a more complete example.

```csharp
internal partial class Settings : Form, IMetrics
{
    // Form body
}
```

We'll need a class to define the metrics we'll be storing. The contents of the class will be (de)serialised to/from disk as-and-when required. The class needs to derive from `Metric`.

In this example, we'll be storing the size of the form, its `Location`, `Size`, and the currently-active `TabPage` of a `TabControl`.

```csharp
/// <summary>Contains metric information for the <see cref="Settings"/> form.</summary>
public class SettingsMetrics : Metric
{
    public Point Location { get; set; }
    public Size Size { get; set; }

    public string ActiveTabPageName { get; set; }
}
```

Now that we've specified we're implementing `IMetrics` and the class which to contain the metric information, we'll need to implement the relevant members of the interface to make use of the properties we provided.

### MetricsName
First, we start by giving this particular metrics "bag" a name; a unique name should be specified for each `IMetric`s implementation as to not clash with other implementations that we may have elsewhere (eg. the application's main form) as all `IMetric` are stored within a single collection. We're using the name of the current Form, here (eg. `Settings`).

```csharp
public string MetricsName => this.Name;
```

Next, we'll need to provide the Set and Get implementations.

### SetMetrics
`SetMetrics` is used for setting metric information into our `SettingsMetrics` class, which is then persisted out to disk. This involves creating an instance of our previously-defined `SettingsMetrics` class, setting its relevant properties, and then inserting it within the main metrics collection.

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

When the form is closed, `SetMetrics` will be called by the framework so the form's current settings can be persisted across sessions to them be picked-up later by `GetMetrics`.

### GetMetrics
To load metrics from a previous session, we'll use `GetMetrics`; its job is to fetch the metrics we're interested in (`SettingsMetrics`, in this example) and apply it to the form.

```csharp
public void GetMetrics(MetricsFile file)
{
    var metrics = file.Get<SettingsMetrics>(this);

    // If no metrics from a previous session are available, then just bail.
    if (metrics is null) return;

    if (metrics.Location.HasValue)
        this.Location = metrics.Location.Value;

    if (metrics.Size.HasValue)
        this.Size = metrics.Size.Value;

    // The Populated() helper can be used instead of string.IsNullOrEmpty.
    // Not included: sanity checking the name to ensure it's valid.
    if (!string.IsNullOrEmpty(metrics.ActiveTabPageName))
        this.tabMain.SelectedTab = (TabPage)this.Controls[metrics.ActiveTabPageName];
}
```

We're using nulllable properties (and checking the corresponding `HasValue` boolean) to ensure we don't overwrite any default form/tabMain properties with invalid values.

## Putting It Altogether
Now that we've implemented `IMetrics`, we can tell the framework to make use of our implementation; there are two ways to do this.

### Automatically
The `Program.App.Forms.Register()` method will take care of registering our form with the framework so the metrics can be loaded and saved without any further code.

```csharp
Program.App.Forms.Register(this);
```

The above code is all it takes. Within the `Register()` call, the following sequence will take place.

1. The form will be added to the `Program.App.Forms.Active` collection.
1. The form's `GetMetrics` implementation will be called.
1. The form's `FormClosed` event will be subscribed to so the framework can unregister the form when it is closed.

As the `FormClosed` line alludes to, there is no need to manually call `Program.App.Forms.Unregister()` as the `Register()` call will ensure that is done automatically for us.

### Manually
If you would rather manually add the form to the `Program.App.Forms.Active` collection and manage your own Get/Set metrics calls, you can use the following code snippets.

In the form's `FormLoad` event, use:

```csharp
if (!this.DesignMode)
{
    WindowsFramework.Instance?.Forms.Active.Add(this);
    WindowsFramework.Instance?.GetMetrics(this);
}
```

In the form's `FormClosed` event, use:

```csharp
if (!this.DesignMode)
{
    WindowsFramework.Instance?.SetMetrics(this);
    WindowsFramework.Instance?.Forms.Active.Remove(this);
}
```

Our completed code looks like the following, with irrelevant parts hidden for clarity.

```csharp
internal partial class Settings : Form, IMetrics
{

    private void Settings_Load(object sender, EventArgs e)
    {
        Program.App.Forms.Register(this);
    }

#region Implementation: IMetrics
    public string MetricsName => this.Name;

    public void GetMetrics(MetricsFile file)
    {
        var metrics = file.Get<SettingsMetrics>(this);

        // If no metrics from a previous session are available, then just bail.
        if (metrics is null) return;

        if (metrics.Location.HasValue)
            this.Location = metrics.Location.Value;

        if (metrics.Size.HasValue)
            this.Size = metrics.Size.Value;

        // The Populated() helper can be used instead of string.IsNullOrEmpty.
        // Not included: sanity checking the name to ensure it's valid.
        if (!string.IsNullOrEmpty(metrics.ActiveTabPageName))
            this.tabMain.SelectedTab = (TabPage)this.Controls[metrics.ActiveTabPageName];
    }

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
#endregion
}

/// <summary>Contains metric information for the <see cref="Settings"/> form.</summary>
public class SettingsMetrics : Metric
{
    public Point Location { get; set; }
    public Size Size { get; set; }

    public string ActiveTabPageName { get; set; }
}
```
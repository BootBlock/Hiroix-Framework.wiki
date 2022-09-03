For the Hiroix Framework to persist metrics (location and sizing information) for a Form and - optionally - its children, the Form will need to implement the `IMetrics` interface. Any arbitrary information can be stored and retrieved for the form (and any controls) using `SetMetrics` and `GetMetrics`.

**Note:** The _MaterialForm_ class has greatly simplified the below and will be described soon.

## Implementing `IMetrics`
To begin adding support for metrics to our `Form` (and, optionally, any child controls), specify the `IMetrics` interface on your `Form` class. In this example, we'll be adding metrics to a `Settings` form.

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
    public Point? Location { get; set; }
    public Size? Size { get; set; }

    public string? ActiveTabPageName { get; set; }
}
```

> Note: The `DefaultValue` attribute can be used to specify the default value of a property so it won't be serialised to disk if it hasn't actually been changed. This reduces the amount of (de)serialisation processing and prevents any future changes to the property's default value from being ignored as the prior default serialised value won't be present.

Now that we've specified we're implementing `IMetrics` and the class which to contain the metric information, we'll need to implement the relevant members of the interface to make use of the properties we provided.

### MetricsName
First, we start by giving this particular metrics "bag" a name; a unique name should be specified for each `IMetric`s implementation as to not clash with other implementations that we may have elsewhere (eg. the application's main form) as all `IMetric`s are stored within a single collection. We're using the name of the current Form, here (eg. `Settings`).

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

When the form is closed, `SetMetrics` will be called by the framework so the form's current settings can be persisted across sessions so they can be picked-up later by `GetMetrics`.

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

    // Not included: validating the name to ensure it's valid.
    if (metrics.ActiveTabPageName.HasValue)
        this.tabMain.SelectedTab = (TabPage)this.Controls[metrics.ActiveTabPageName.Value];
}
```

We're using nulllable properties (and checking the corresponding `HasValue` boolean) to ensure we don't overwrite any default form/tabMain properties with unwanted values.

## Putting It All Together
Now that we've implemented `IMetrics`, we can tell the framework to make use of our implementation; there are two ways to do this.

### Automatically
The `Program.App.Forms.Register()` method will take care of registering our form with the framework so the metrics can be loaded and saved without any further code.

Within the form's `Load` event, use:

```csharp
Program.App.Forms.Register(this);
```

> Note: The `Register()` call isn't required for the application's main form (`Program.App.Forms.MainForm`) or if using `MaterialForm` as it'll be performed automatically by the framework if the form has an implementation of `IMetrics`.

Within the `Register()` call, the following sequence will take place.

1. The form is added to the `Program.App.Forms.Active` collection.
1. The form has the current Material renderer style applied to it (`Program.App.Forms.ApplyMaterial()`).
1. The form's `GetMetrics` implementation is called.
1. The form's `FormClosed` event is subscribed to so the framework can unregister the form when it is closed.

As the `FormClosed` line alludes to, there is no need to manually call `Program.App.Forms.Unregister()` as the `Register()` call will ensure that is done automatically for us.

Within `Unregister()` (either called automatically via **step 3** above or manually by yourself), the following sequence takes place.

1. The form's `FormClosed` event is unsubscribed from.
1. The form's `SetMetrics` implementation is called.
1. The form is removed from the `Program.App.Forms.Active` collection.

### Manually
If you would rather manually add the form to the `Program.App.Forms.Active` collection and manage your own Get/Set metrics calls, you can use the following code snippets.

In the form's `Load` event, use:

```csharp
if (!this.DesignMode && !this.IsAncestorSiteInDesignMode)
{
    WindowsFramework.Instance?.Forms.Active.Add(this);
    WindowsFramework.Instance?.GetMetrics(this);
}
```

In the form's `FormClosed` event, use either:

```csharp
if (!this.DesignMode && !this.IsAncestorSiteInDesignMode)
{
    WindowsFramework.Instance?.SetMetrics(this);
    WindowsFramework.Instance?.Forms.Active.Remove(this);
}
```

or:

```csharp
if (!this.DesignMode && !this.IsAncestorSiteInDesignMode)
    Program.App.Forms.Unregister(this);
```

### Full Code Example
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
       if (metrics is null) return;

        if (metrics.Location.HasValue)
            this.Location = metrics.Location.Value;

        if (metrics.Size.HasValue)
            this.Size = metrics.Size.Value;

        if (metrics.ActiveTabPageName.HasValue)
            this.tabMain.SelectedTab = (TabPage)this.Controls[metrics.ActiveTabPageName.Value];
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

public class SettingsMetrics : Metric
{
    public Point? Location { get; set; }
    public Size? Size { get; set; }

    public string? ActiveTabPageName { get; set; }
}
```

_A helper class will be added to remove the need to write an implementation of `Metric` if all that is required is to store the size and location of a form._
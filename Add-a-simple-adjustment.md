## Overview

To create a simple adjustment, add to the plugin project a class inherited from the `PluginDynamicAdjustment` class. To alter the command appearance and behavior, change the properties and overwrite the virtual methods of this class.

As an example, let's add a simple adjustment to the Demo plugin that increases or decreases the counter based on the number of ticks with which the encoder is rotated.

The full source code for this topic is at [DemoPlugin/Step04](https://github.com/Loupedeck/PluginSdk/tree/master/DemoPlugin/Step04)

You can find the `CounterAdjustment` class here: [CounterAdjustment.cs](https://github.com/Loupedeck/PluginSdk/tree/master/DemoPlugin/Step04/DemoPlugin/CounterAdjustment.cs)

## Steps

1. Open the Demo plugin solution in Visual Studio.

1. In the Solution Explorer, right-click on the DemoPlugin project and select Add > Class.

1. Enter CounterAdjustment.cs as the file name and click Add. The `CounterAdjustment` class opens for editing.

1. Inherit the `CounterAdjustment` class from the `PluginDynamicAdjustment` class:

    ```
    public class CounterAdjustment : PluginDynamicAdjustment
    ```

1. Add a private counter field and set it to `0`:

    ```
    private Int32 _counter = 0;
    ```

1. Create an empty, parameterless constructor and set the command display name, description, and group name in the parent constructor parameters. To indicate that the adjustment has a reset functionality, set the parameter `hasReset` to `true`:

    ```
    public CounterAdjustment()
        : base(displayName: "Counter", description: "Counts rotation ticks", groupName: "Adjustments", hasReset: true)
    {
    }
    ```

1. Overwrite the `ApplyAdjustment` method that is called every time a user rotates the encoder to which this adjustment is assigned:

    ```
    protected override void ApplyAdjustment(String actionParameter, Int32 diff)
    {
        this._counter += diff; // Increase or decrease the counter by the number of ticks.
    }
    ```

1. Overwrite the `RunCommand` method that is called every time a user presses the encoder to which this command is assigned:

    ```
    protected override void RunCommand(String actionParameter)
    {
        this._counter = 0; // Reset the counter.
    }
    ```

1. Loupedeck can draw the current adjustment value near the encoder. To enable that functionality, overwrite the `GetAdjustmentValue` method:


    ```
    protected override String GetAdjustmentValue(String actionParameter) => this._counter.ToString();
    ```

1. To inform Loupedeck that the adjustment value has changed, call the `AdjustmentValueChanged` method:

    ```
    protected override void ApplyAdjustment(String actionParameter, Int32 diff)
    {
        this._counter += diff; // Increase or decrease the counter by the number of ticks.
        this.AdjustmentValueChanged(); // Notify the Loupedeck service that the adjustment value has changed.
    }

    protected override void RunCommand(String actionParameter)
    {
        this._counter = 0; // Reset the counter.
        this.AdjustmentValueChanged(); // Notify the Loupedeck service that the adjustment value has changed.
    }
    ```

1. Start debugging and wait until the Loupedeck software is loaded.

1. Open the Loupedeck configuration UI.

1. Put the Dynamic mode switch on the top right corner of the configuration UI to OFF.

1. In the applications dropdown list, select Demo.

1. On the left pane, under Rotation Adjustments, expand the Demo node, then expand the `Adjustments` group and ensure that the Counter adjustment is there.

1. Drag and drop the Counter command to any encoder.

1. Connect a Loupedeck console to your computer. The console shows the Counter command on the encoder screen.

1. Rotate the encoder to change the counter value.

1. Press the encoder to reset the counter value to `0`.

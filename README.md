# How to Change the Position of the Axis in Blazor Chart

## Overview

This sample demonstrates how to change the default placement of chart axes in Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) component.

**Changing the axis position using OpposedPosition property**:

[Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) supports to positioning the chart axis on its default position or to the other side of the chart. To change the axis position, set the [OpposedPosition](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartCommonAxis.html#Syncfusion_Blazor_Charts_ChartCommonAxis_OpposedPosition) property to **true** in the [ChartAxis](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartAxis.html#Syncfusion_Blazor_Charts_ChartAxis__ctor).

## Features

- **Custom axis positioning** - Demonstrates how to change the position of chart axes to meet specific visualization requirements.
- **Axis crossing support** - Configures axes to intersect at custom values for enhanced data representation.
- **Flexible Chart layouts** - Allows axes to be positioned at different locations instead of the default chart boundaries.
- **Enhanced data visualization** - Improves chart readability by aligning axes with important data ranges or reference points.
- **Custom axis configuration** - Showcases how to customize axis placement, crossing values, and rendering behavior.
- **Improved analytical insights** - Helps users interpret data more effectively by emphasizing key regions within the chart.
- **Interactive Chart experience** - Combines custom axis positioning with chart features such as tooltips, legends, and data labels.
- **Dynamic data representation** - Supports visualizing positive and negative values with axes positioned relative to the dataset.
- **Syncfusion Chart integration** - Demonstrates axis customization capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`AxisPosition.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `AxisPosition.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example:

```cshtml
@using Syncfusion.Blazor.Charts

<SfChart Title="Weather Reports">

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category" OpposedPosition=true />

    <ChartPrimaryYAxis OpposedPosition="true" />
    

    <ChartSeriesCollection>
        <ChartSeries DataSource="@WeatherReports" XName="X" YName="Y" Type="ChartSeriesType.Column" />
    </ChartSeriesCollection>

</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double Y { get; set; }
    }

    public List<ChartData> WeatherReports = new List<ChartData>
    {
        new ChartData { X = "Sun", Y = 35 },
        new ChartData { X = "Mon", Y = 40 },
        new ChartData { X = "Tue", Y = 80 },
        new ChartData { X = "Wed", Y = 70 },
        new ChartData { X = "Thu", Y = 65 },
        new ChartData { X = "Fri", Y = 55 },
        new ChartData { X = "Sat", Y = 50 }
    };
}

```

The following screenshot illustrate the output of the above code snippet.

**Output:**

![](/opposed-axis.png)

**Conclusion**

I hope you enjoyed learning how to change the position of chart axis in Blazor Chart Component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://blazor.syncfusion.com/documentation/chart/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=bootstrap5) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!

## References

* **Documentation**: https://help.syncfusion.com/chart-sdk/blazor/charts/chart-types/column

* **Online example**: https://blazor.syncfusion.com/demos/chart/column?theme=fluent2
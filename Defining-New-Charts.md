# Defining New Charts

WeeWX uses ApexCharts to generate the charts.
Both [reference documentation](https://apexcharts.com/docs/creating-first-javascript-chart/) and
[examples](https://apexcharts.com/javascript-chart-demos/) exist.
WeeWX-jas contains some basic charts.
Additional charts can be defined via the `[[[[charts]]]]` option.
This defines the chart, to use the chart it must be included on a [page](https://github.com/bellrichm/weewx-jas/wiki/Pages).
The section under the `[[[[charts]]]]` section is the name of the chart.
This can be any value.
Under the chart name, are the ApexChart options.
With the exception of the `[[[[[[series]]]]]]` option, these map direvtly to the ApexCharts options.
The `[[[[[[series]]]]]]` option can have `N` subsections.
Each section is WeeWX observation to be plotted.
weewx-jas will create the `name` and `data` options for each series.
A very simple line chart of the `inTemp` observation would look like ths.

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            [[[[charts]]]]
                [[[[[inTemp]]]]]
                    [[[[[[chart]]]]]]
                        type = "'line'"
                    [[[[[[dataLabels]]]]]]
                        enabled = false
                    [[[[[[xaxis]]]]]]
                        type = "'datetime'"   
                    [[[[[[series]]]]]]
                        [[[[[[[inTemp]]]]]]]
```

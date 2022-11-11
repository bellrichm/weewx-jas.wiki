# The `[[[[pages]]]]` section

Pages are the base building block to display data.
Pages consist of [sections](https://github.com/bellrichm/weewx-jas/wiki/Sections) and [charts](https://github.com/bellrichm/weewx-jas/wiki/Charts).
WeeWX-jas has the following pages.

| Name          | Description                                                                     |
|---------------|----------------------------------------------------------------—----------------|
| day           | Generates charts for the current day. Chart data is not aggregated.             |
| last24hours   | Generates charts for the last the last 24 hours. Chart data is not aggregated.  |
| yesterday     | Generates charts for the previous day. Chart data is not aggregated.            |
| week          | Generates charts for the current week. Chart data is aggregated by the hour.    |
| last7days     | Generates charts for previous 7 days. Chart data is aggregated by the hour.     |
| month.        | Generates charts for the current month. Chart data is aggregated by the day.    |
| last31days    | Generates charts for previous 31 days. Chart data is aggregated by the day.     |
| year          | Generates charts for the current year. Chart data is aggregated by the day.     |
| last366days   | Generates charts for previous 366 days. Chart data is aggregated by the day.    |
| month-archive | Generates charts for a historical month. Chart data is aggregated by the day.   |
| yeartoyear    | Generates charts that allow comparing data across multiple years.               |
| multiyear     | Generates charts that have my;tiple years in the x-axis.                        |
| year-archive  | Generates charts for a historical year. Chart data is aggregated by the day.    |
| debug         | Generates a d4bug page. Most useful for debugging MQTT setup.                   |

The year-archive and month-archive are more like a template that will generate a page for every
year and every year/month in the database.

The pages to include is configured by including a  [[[[[*page*]]]]] subsection for the desired named page.
The order of the [[[[[*page*]]]]] sections is the order the pages will be displayed in the menu.

## The `[[[[[page-name]]]]]` stanza

Each page to be displayed has its own section that is the name of the page.
It is one of the values listed in the above table.

### delay_seconds

The time to wait after the interval has reached before reloading the page.
This gives WeeWX time to generate the data.
The default is `60`.

### enable

When set to `false`, the page will not be displayed

### end

### in_navbar

Controls if the page shows in the navigation bar.

### mqtt

Controls if page sections are updated with MQTT data.

### reload

When true, adds code to automatically reload the page.
The default is `false`.

### start

### wait_seconds

The interval to reload the page.
A setting of 300 means the page will reload on the hour, five minutes after, 10 minutes after, etc.
The default is `300`.

### zoomControl

Adds a date range picker to limit the data displayed.
This does not change the aggregate interval.

### The `[[[[[[section-name]]]]]]` stanza

Used to include either [sections](https://github.com/bellrichm/weewx-jas/wiki/Sections) or
[charts](https://github.com/bellrichm/weewx-jas/wiki/Charts).
Each section and chart has its own stanza that is the name of the defined section or chart.

#### layout

This option is on valid in the `forecast` subsection.
It should be set to `row`

#### series_type

This option us only valid for `charts`.
The only valid value is `mqtt`
When set to `mqtt`, the chart updates with mqtt data.

The following will create a website with a `day` and `year` pages.
The `day` page will automatically reload.
Thw `year` page will have a date range picker.
This be used to ‘zoom in’.

```
[StdReport]
    [[jas]]
        [[[Extras]]]
            [[[[pages]]]]
                [[[[[day]]]]]
                    reload = True
                [[[[[year]]]]]
                    zoomControl = True
                ```

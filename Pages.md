# The `[[[[pages]]]]` section

Pages are the base building block to display data.
Pages consist of [sections](https://github.com/bellrichm/weewx-jas/wiki/Sections) and [charts](https://github.com/bellrichm/weewx-jas/wiki/Charts).
WeeWX-jas has the following pages.

| Name          | Time period                  | Data ('no' aggregation) | Sum (chart) | Sum (current)     | Min/Max        |
|---------------|------------------------------|-------------------------|-------------|-------------------|----------------|
| about         | N/A                          | N/A                     | N/A         | N/A               | N/A            |
| day           | Current day                  | Archive period          | Hour        | Current day       | Archive period |
| last24hours   | Last 24 hours                | Archive period          | Hour        | Last 24 hours     | Archive period |
| yesterday     | Previous day                 | Archive period          | Hour        | Previous day      | Archive period |
| week          | Current week                 | Hour average            | Day         | Current week      | Hour           |
| last7days     | Previous 7 days              | Hour average            | Day         | Previous 7 days   | Hour           |
| month         | Current month                | Day average             | Day         | Current month     | Day            |
| last31days    | Previous 31 days             | Day average             | Day         | Previous 31 days  | Day            |
| year          | Current year                 | Day average             | Day         | Current year      | Day            |
| last366days   | Previous 366 days            | Day average             | Day         | Previous 366 days | Day            |
| month-archive | Historical month             | Hour average            | Day         | Display month     | Day            |
| year-archive  | Historical year              | Day average             | Day         | Display year      | Day            |
| yeartoyear    | Comparing data between years | Day average             | Day         | N/A               | Day            |
| multiyear     | Multiple years in the x-axis | Day average             | Day         | N/A               | Day            |

- Time period: The period of time from which the data is displayed.
- Data ('no' aggregation): The data displayed (usually in a chart) when no aggregation is specified.
- The year-archive and month-archive are more like a template that will generate a page for every
year and every year/month in the database. Theses pages must have [navbar = primary](https://github.com/bellrichm/weewx-jas/wiki/Pages#navbar-).

## filename =

The name of a cheetah include file that will be used to generate the ‘about’ page. Note, this is only valid in the about page section.

**Note: Due to the way Cheetah compiles templates, do *not* dynamically generate this file.**

## layout =

The name of a cheetah include file that will change the layout of all pages except the ‘about’ page.

## query_string_on

Provides the ability to add a query string to requests for a `page` or requests for the page’s `data`.
This allows the serving infrastructure to use the query string as part of the cache key.
The `data` query string is the timestamp that the data was generated.
This makes it easy to ‘break’ the cache when new data has been generated.
The `page` query string is the current timestamp.
This ensures the `page` is never cached an it will be updated with the new `data` query string.
Valid values are any combination of `page` and `data`.
For example, `query_string_on = page, data` or `query_string_on = page` or `query_string_on = data`, etc.
The default value is `not set`.

**Note: Due to the way Cheetah compiles templates, do *not* dynamically generate this file.**

## The `[[[[[page-name]]]]]` stanza

The pages to display are configured by including a [[[[[*page-name*]]]]] subsection for the desired named page.
The order of the [[[[[*page-name*]]]]] sections is the order the pages will be displayed in the navigation menu.
It is one of the values listed in the [above table](https://github.com/bellrichm/weewx-jas/wiki/Pages#the-pages-section).

### chart_modal =

Overrides the [chart_modal](https://github.com/bellrichm/weewx-jas/wiki/Miscellaneous#chart_modal) at the page level.

### delay_seconds =

The time to wait after the interval has reached before reloading the page.
This gives WeeWX time to generate the data.
The default is `60`.

### enable =

When set to `false`, the page will not be displayed

### end =

For charts that display multiple years of data, controls the ending year to display.

### grid_cols =

Override the default [grid_cols](https://github.com/bellrichm/weewx-jas/wiki/Miscellaneous-Options#grid_cols-) at the page level.

### navbar =

Valid values are, `primary` or `secondary`.
When set to `primary`, the page is placed directly in the navbar.
When set to `secondary`, the page is placed in a `more` dropdown in the navbar.

### mqtt =

Controls if page sections are updated with MQTT data.


### query_string_on

Provides the ability to add a query string to requests for a `page` or requests for the page’s `data`.
Valid values are any combination of `page` and `data`.
For example, `query_string_on = page, data` or `query_string_on = page` or `query_string_on = data`, etc.
The default value is `not set`.
This overrides the `query_string_on` setting in the[Page section](https://github.com/bellrichm/weewx-jas/wiki/Pages#query_string_on)

### reload =

When true, adds code to automatically reload the page.
The default is `false`.

### start =

For charts that display multiple years of data, controls the starting year to display.

### wait_seconds =

The interval to reload the page.
A setting of 300 means the page will reload on the hour, five minutes after, 10 minutes after, etc.
The default is `300`.

### zoomControl =

Adds a date range picker to limit the data displayed.
This does not change the aggregate interval.

### The `[[[[[[section-name]]]]]]` stanza

Used to include either [sections](https://github.com/bellrichm/weewx-jas/wiki/Sections) or
[charts](https://github.com/bellrichm/weewx-jas/wiki/Charts).
Each section and chart has its own stanza that is the name of the defined section or chart.

#### layout =

This option is only valid in the `forecast` subsection.
It should be set to `row`

#### series_type =

This option is only valid for `charts`.
The only valid value is `mqtt`
When set to `mqtt`, the chart updates with mqtt data.

The following will create a website with a `day` and `year` pages.
The `day` page will automatically reload.
The `year` page will have a date range picker.
This can be used to ‘zoom in’ the date range.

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

# Pages

Pages are the base building block to display data. WeeWX-jas has the following pages.

- index - Generates the homepage, index.html. Can be configured to display different intervals of data via the `index_page_interval` option.
- day - Generates chars for the current day. The data is not aggregated
- last24hours - Generates charts for the last the last 24 hours. The data is not aggregated.
- yesterday - Generates charts for the previous day. The data is not aggregated.
- week - Generates charts for the current week. The data is aggregated by the hour.
- last7days - Generates charts for previous 7 days. The data is aggregated by the hour.
- month - Generates charts for the current month. The data is aggregated by the day.
- last31days - Generates charts for previous 31 days. The data is aggregated by the day.
- year - Generates charts for the current month. The data is aggregated by the day.
- last366days - Generates charts for previous 366 days. The data is aggregated by the day.
- month-archive
- year

Page content consists of [charts](https://github.com/bellrichm/weewx-jas/wiki/Charts) and [sections](https://github.com/bellrichm/weewx-jas/wiki/Sections). The content of a page is controlled via the `[[[[pages]]]]` option.

```
        [[[Extras]]]
            [[[[pages]]]]
                [[[[[index]]]]]
                    [[[[[[observations]]]]]]
                    [[[[[[outTemp]]]]]]
                    [[[[[[barometer]]]]]]
                [[[[[yesterday]]]]]
                    [[[[[[outTemp]]]]]]
                    [[[[[[barometer]]]]]]                    
```

## Page Options

### in_navbar  

### layout

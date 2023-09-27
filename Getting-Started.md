# Getting Started

## Overview

Like many skins, when displaying data, WeeWX-jas does not interact directly with the database.
It uses WeeWX utilities to extract the data.
These utilities run at the end of the WeeWX archive period.
Some skins, like Standard and Seasons, create images and html that can be directly displayed.
Others, like WeeWX-jas, extract the data and use Javascript libraries to create charts.

### WeeWX-jas Components

WeeWX-jas is made up of ‘pages’.
Each page is made up of four components, data, HTML, charts, and Javascript.

#### Data

This is what will be displayed in either charts or as an HTML element, like a table.
The data component is made up of the following two sub-components.

##### Data Loader

This is the code that loads the WeeWX json formatted data into WeeWX-Jas.
When displaying observations for time periods such as current conditions, this year, today, etc.;
the data that is loaded will change every archive period as more recent observations are gathered.
Assuming no changes to WeeWX-Jas nor any configuration changes, for historical time periods, such as a past month or past year, the data will not change.

##### Data Helper

This is the code manipulates the json formatted data into the format that WeeWX-Jas uses.
For example, it takes the json formatted data of observations for a given time period and finds the minimum value.

#### HTML

This is the layout of a given a page in WeeWX-jas.
Assuming no changes to WeeWX-jas nor any configuration changes, these will never change.

#### Charts

This is the Javascript that creates the charts from the data.
Assuming no changes to WeeWX-jas nor any configuration changes, these will never change.

#### Charts

This ‘glues’ the user interface together.
It does such things as formatting date/times, formatting numerical data, displaying text in the correct language, etc.
Assuming no changes to WeeWX-jas nor any configuration changes, these will never change.

### Generating WeeWX-jas pages

#### Data Loader

##### Historical Time Period

When WeeWX kicks of the report generation, it checks to see if the data has been generated.
It only generates the data if it is ‘missing’.

##### Current Time Period

To do- fill in note, yesterday is a special case and are generated once a day

#### Data Helper

##### Historical Time Period

When WeeWX kicks of the report generation, it checks to see if the Javascript  has been generated.
It only generates the Javascript if it is ‘missing’.

##### Current Time Period

The Javascript is generated once, at the end of the first archive period.

#### HTML

##### Historical Time Period

When WeeWX kicks of the report generation, it checks to see if the HTML has been generated.
It only generates the HTML if it is ‘missing’.

##### Current Time Period

The HTML is generated once, at the end of the first archive period.

#### Charts

##### Historical Time Period

When WeeWX kicks of the report generation, it checks to see if the chart has been generated.
It only generates the charts if it is ‘missing’.

##### Current Time Period

The charts are generated once, at the end of the first archive period.

#### Javascript

##### Historical Time Period

When WeeWX kicks of the report generation, it checks to see if the Javascript  has been generated.
It only generates the Javascript if it is ‘missing’.

##### Current Time Period

The Javascript is generated once, at the end of the first archive period.

### Conclusion

To do - fill in

## Prerequisites

A basic understanding of WeeWX and MQTT is required.
When creating new charts, an understanding of Apache ECharts is necessary.
To change the layout, HTML and CSS knowledge is required.

## Installation

Follow the [instructions](https://github.com/bellrichm/weewx-jas#installation) to install weewx-jas.

## Customizing

See [Customizing](https://github.com/bellrichm/weewx-jas/wiki/Customizing)

## Ask for Help

Feel free to [open an issue](https://github.com/bellrichm/weewx-jas/issues/new),
[start a discussion in github](https://github.com/bellrichm/weewx-jas/discussions/new),
or [post on WeeWX google group](https://groups.google.com/g/weewx-user).
Because weewx-jas uses javascript to create the charts, a `weewx.log` is not always useful.
But it never hurts to include one.
When doing so, see [Help! Posting to weewx user](https://github.com/weewx/weewx/wiki/Help!-Posting-to-weewx-user)
for information on capturing the log.
Often times seeing what is in the browser console is useful.
The console can be found in the browser's `developer tools`.
This is a brief introduction to [developer tools](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_are_browser_developer_tools)

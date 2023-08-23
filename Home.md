# weewx-jas (Just Another Skin)

A WeeWX skin that uses [Apache ECharts](https://echarts.apache.org/en/index.html) to chart the data.
The following javascript libraries are used in addition to Apache ECharts.

- [bootstrap](https://getbootstrap.com/)
- [moment](https://momentjs.com/)
- [pahoo-mqtt](https://www.eclipse.org/paho/index.php?page=clients/js/index.php).
- [popper](https://popper.js.org/)
- [vanilla-datetimerange-picker](https://github.com/alumuko/vanilla-datetimerange-picker)

## Getting Started

Not sure where to start? Read the [getting start notes](https://github.com/bellrichm/weewx-jas/wiki/Getting-Started).

## Description

Highly configurable.

Does not require a web server.

[Example](https://bellrichm.org/weather/#)

## Prerequisites

- WeeWX 4.6 or higher
- Python 3.5 or higher

## Installation Notes

Because there are [multiple methods to install WeeWX](http://weewx.com/docs/usersguide.htm#installation_methods), location of files can vary.
See [where to find things](http://weewx.com/docs/usersguide.htm#Where_to_find_things)
in the WeeWX [User's Guide](http://weewx.com/docs/usersguide.htm") for the definitive information.
The following symbolic names are used to define the various locations:

- *$DOWNLOAD_ROOT* - The directory containing the downloaded *weewx-jas* extension.
- *$BIN_ROOT* - The directory where WeeWX executables are located.
- *$CONFIG_ROOT* - The directory where the configuration (typically, weewx.conf) is located.

The notation vX.Y.Z designates the version being installed.
X.Y.Z is the release.

Prior to making any updates/changes, always make a backup.

## Installation

1. Download weewx-jas

    ```
    wget -P $DOWNLOAD_ROOT https://github.com/bellrichm/weewx-jas/archive/vX.Y.Z.tar.gz
    ```

    All of the releases can be found [here](https://github.com/bellrichm/weewx-jas/releases) and this is the [latest](https://github.com/bellrichm/weewx-jas/releases/latest).

2. Install weewx-jas

    ```
    wee_extension --install=$DOWNLOAD_ROOT/vX.Y.Z.tar.gz
    ```

3. Restart WeeWX

    ```
    sudo /etc/init.d/weewx restart
    ```

    or

    ```
    sudo sudo service restart weewx
    ```

    or

    ```
    sudo systemctl restart weewx
    ```

## Manual Instalation

Why? Just use [wee_extension](https://github.com/bellrichm/weewx-jas#installation). But if you must, [read on](https://github.com/bellrichm/weewx-jas/wiki/Manual-Installation).

Inspired by [neowx-material](https://neoground.com/projects/neowx-material)

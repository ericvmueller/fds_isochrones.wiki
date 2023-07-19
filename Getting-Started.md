## Background

This plugin is designed to import and display isochrones (contours of fire progression) from FDS simulations in QGIS. It therefore requires that an FDS simulation has been run (see the qgis2fds plugin for an example of how to setup an FDS simulation in QGIS). To track the fire progression, the plugin requires that FDS outputs are stored in a terrain following slice file. In your FDS file, this would looks something like:
```
&SLCF AGL_SLICE=5. QUANTITY='LEVEL SET VALUE' /
```

The plugin will read the values from the slice output and convert these to isochrones. Currently supported values for `QUANTITY` are:
* `LEVEL SET VALUE`
* `TIME OF ARRIVAL`

## Using the plugin

To use the fds_isochrones plugin in QGIS, make sure you have first installed it following [these steps](https://github.com/ericvmueller/fds_isochrones/wiki/Installation). You should then be able to load it from the `Processing Toolbox` and see a window which looks like this:

![Screenshot 2023-07-19 at 11 18 38 AM](https://github.com/ericvmueller/fds_isochrones/assets/13366803/bd9bda6f-a4e1-4f0c-9440-89bb900658f1)

The plugin takes the following inputs:
* `FDS case ide
# Strips Comfort/Drip Troubleshooting

Troubleshooting tips and tricks for Strips Comfort and Strips Drip are gathered here.

## General

### Settings are not taking effect after I change them

The device needs to be woken up after the settings are changed in the app.

Move the magnet to the rounded edge, and once the LED blinks, move the magnet away. Repeat two more times within 10 seconds. A successful wake-up is confirmed with a longer LED flash.

### Alarms are On after adding a new device

You can turn the alarms off manually by accessing the _**Maintenance**_ menu for the device, using the _**Reset water alarm**_ and _**Reset heat alarm**_ actions.

## Temperature & Heat Alarm

### The heat alarm isn't turning off

There could be a reception issue from where the Strips sensor is. Try testing the device closer to Homey, or install a Z-Wave device that supports routing in a good location to extend Homey's range.

You can turn the water alarm off manually by accessing the _**Maintenance**_ menu for the device, using the _**Reset heat alarm**_ action.

## Humidity & Water Alarm

### Humidity level is not being reported

After pairing, humidity level reporting is turned off by default. Make sure that the _**Moisture reporting period**_ is set a **non-zero value** in the advanced device settings. This value indicates the number of **hours** in between reports. The maximum is 120.

### The water alarm is not going off

1. Check if the _**Leakage alarm**_ is set to _**On**_ in the advanced device settings.  
   Remember to wake up the Strips sensor with the magnet after changing settings in the app.
2. Check if the _**Leakage alarm level**_ is not set too high.  
  On my own Strips, the humidity level was only measured as **37** even when fully immersed in water, so try setting a value below that.
3. Make sure the displayed settings are "in sync" with the actual device settings:
   * Setting the _**Leakage alarm**_ to _*Off**_ and the _**Leakage alarm level**_ to a different value than the current.
   * Wake up the device with the magnet.
   * Change the settings back to the desired values.
   * Wake up the device again.

### The water alarm isn't turning off

There could be a reception issue from where the Strips sensor is. Try testing the device closer to Homey, or install a Z-Wave device that supports routing in a good location to extend Homey's range.

You can turn the water alarm off manually by accessing the _**Maintenance**_ menu for the device, using the _**Reset water alarm**_ action.
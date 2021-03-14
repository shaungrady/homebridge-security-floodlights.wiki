# Automations

## Occupancy Motion Switches

Link the on/off state of each physical motion sensor for a given floodlight group to each switch that is grouped inside of the floodlight group's occupancy sensor.

## Floodlights

Using an app that support advanced HomeKit automations, such as "Controller for HomeKit", you will need to create three automations per floodlight group.

### `FLOODLIGHTS: ON` Automation

This automation will turn on your floodlights when the occupancy sensor is "tripped" by any of your linked motion sensors.

* **If one of these events occur**
    * Occupancy Detected: **`Yes`**
    * Occupancy Active: **`Yes`**
    * Occupancy Tampered: **`No`**
* **And ALL of the following conditions are met**
    * Occupancy Detected: **`Yes`**
    * Occupancy Active: **`Yes`**
    * Occupancy Tampered: **`No`**
* Then run your **`Floodlights On`** scene.

### `FLOODLIGHTS: DIM` Automation

This automation will set your floodlights to a dimmed scene when no motion is detected while the floodlight security system is set to **`STAY`**.


* **If one of these events occur**
    * Occupancy Detected: **`No`**
    * Occupancy Active: **`Any`**
    * Occupancy Tampered: **`No`**
    * System State: **`STAY`**
* **And ALL of the following conditions are met**
    * Occupancy Detected: **`No`**
    * Occupancy Tampered: **`No`**
    * Security System State **`equals Stay`**
* Then run your **`Floodlights Dim`** scene.

### `FLOODLIGHTS OFF` Automation

Similar to the dim automation, this will turn off your floodlights if no motion is detected while the floodlight security system is set to **`NIGHT`**.

* If one of these events occur
    * Occupancy Detected: **`No`**
    * Occupancy Active: **`Any`**
    * Occupancy Tampered: **`No`**
    * System State: **`NIGHT`**
* And ALL of the following conditions are met
    * Occupancy Detected: **`No`**
    * Occupancy Tampered: **`No`**
    * Security System State **`doesn't equal Stay`**
* Then run your **`Floodlights Off`** scene.
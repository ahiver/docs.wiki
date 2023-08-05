# Create Ardupilot Custom Build
https://custom.ardupilot.org/

For visual odometry EKF3, EKF3_EXTNAV, VISUALODOM features are needed.

{"selected_features": ["EKF3", "EKF3_EXTNAV", "TEMPCAL", "VISUALODOM", "SBUS Output", "BATTERY_SMBUS", "Camera", "Camera_MAVLink", "Camera_Servo", "RUNCAM", "AK09916", "BMM150", "HMC5843", "ICM20948", "IST8308", "LIS3MDL", "MMC3416", "QMC5883L", "RM3100", "MODE_BRAKE", "MODE_FLIP", "MODE_GUIDED_NOGPS", "MODE_SYSTEMID", "MODE_TURTLE", "MODE_ZIGZAG", "KILL_IMU", "FILESYSTEM_MISSION", "FILESYSTEM_PARAM", "FILESYSTEM_ROMFS", "FILESYSTEM_SYS", "UBLOX", "GENERATOR", "MSP", "MSP_COMPASS", "MSP_DISPLAYPORT", "MSP_GPS", "LED_CONTROL", "NOTIFY_NCP5623", "NOTIFY_NEOPIXEL", "NOTIFY_PROFILED", "PLAY_TUNE", "TONEALARM", "OSD", "OSD_PARAM", "OSD_SIDEBARS", "ADVANCED_FAILSAFE", "BARO_WIND_COMP", "DISPLAY", "GyroFFT", "NMEA_OUTPUT", "SDCARD_FORMATTING", "PrecLand", "PrecLand - Companion", "PrecLand - IRLock", "RC_CRSF", "RC_IBUS", "RC_Protocol", "RC_SBUS", "RC_SRXL", "RC_SRXL2", "RC_ST24", "RC_SUMD", "AIRSPEED", "BEACON", "GPS_MOVING_BASELINE", "MSP_BARO", "RPM", "RPM_ESC_TELEM", "RPM_HARMONIC_NOTCH", "RPM_PIN", "SPL06", "AUX_FUNCTION_STRINGS", "CRSF", "FrSky", "FrSky D", "FrSky SPort", "FrSky SPort PassThrough", "HIGHLAT2", "HOTT", "LTM", "SPEKTRUM", "QUAD", "SMARTAUDIO", "VIDEO_TX"], "git_hash_short": "9f9be8da0f"}

# Flash Firmware using STM32CubeProgrammer

- Hold down the board’s DFU button or temporarily bridge its “BOOT” pins, and plug in a USB cable (attached to your PC). Release button or unbridge once powered.
- Select the connection method: USB
- Make sure a USB port shows…that means the board is detected in DFU mode.
- Press “Connect”
- Then the boards cpu specifics will appear here.
- Press “Open file” to select the “arduXXX_with_bl.hex” file you downloaded.
- Press “Download” to flash the file to the board.

The file name will appear in the tab.
https://ardupilot.org/copter/docs/common-loading-firmware-onto-chibios-only-boards.html

# Tune Ardupilot with Mission Planner

## Memory

Make sure that freemem > 20Kb (better 64Kb)

Decreasing memory usage:
- Make sure IMU Batch Sampling (used for FFT analysis) is not running by setting [INS_LOG_BAT_MASK](https://ardupilot.org/copter/docs/parameters.html#ins-log-bat-mask) = 0.
- Try temporarily disabling logging by setting [LOG_BACKEND_TYPE](https://ardupilot.org/copter/docs/parameters.html#log-backend-type) to 0, then returning to 1 (default) after calibrating.
- Reduce the size of [LOG_FILE_BUFSIZE](https://ardupilot.org/copter/docs/parameters.html#log-file-bufsize). However, lowering below 16KB can introduce small gaps in the log. This may be used temporarily to download terrain or calibrate compass.
- Disable Terrain Following temporarily by setting [TERRAIN_ENABLE](https://ardupilot.org/copter/docs/parameters.html#terrain-enable) to 0.
- Disable SmartRTL on Copter by setting [SRTL_POINTS](https://ardupilot.org/copter/docs/parameters.html#srtl-points) = 0.
 
## Frame
Setup -> Frame Type
X for inside rotation, 
H for outside rotation

## Initial Parameters
Setup -> Initial Tune Parameters
Size in inch: 7
Battery cellcount: 6

![Screenshot 2023-07-31 10:37:14](https://github.com/ahiver/docs/assets/132704936/dcbf5f8b-2320-4da6-b1bf-71b867683f2a)

![Screenshot 2023-07-31 10:40:31](https://github.com/ahiver/docs/assets/132704936/9d72259e-d1f7-4d6f-ac1c-c813b1061389)

## Accelerometer
Setup -> Accel Calibration

Calibrate Accelerometer
Calibrate Level

## Radio

Setup -> Radio Calibration

Channels mapping:

Channel 7 to use for flight mode control: 

FLTMODE_CH = 7

RC7_OPTION = 0

Arm/Disarm switch on Channel 5:

RC5_OPTION = 153

Reverse pitch if needed:

RC2_REVERSED 1

## Motors

Enable DShot600 ESC protocol

MOT_PWM_TYPE 6

Use Setup -> Mandatory Hardware -> Servo Output to adjust mapping to correspond to the selected frame

SpeedyBee f403 motors layout on ESC:

![F405-V3-14](https://github.com/ahiver/docs/assets/132704936/1995263e-5e91-4a12-a1bb-820e463ade4f)

![motororder-quad-x-2d](https://github.com/ahiver/docs/assets/132704936/bef63af1-1427-4181-bc05-8e354b2fba69)

Result mapping:

Pos 1: Motor 4

Pos 2: Motor 1

Pos 3: Motor 2

Pos 4: Motor 3

Use Setup -> Optional Hardware -> Motor Test to check motor mapping

With correct mapping between position and Motor you get the following assignment:

A is forward right motor

B - backward right

C - backward left

D - forward left



## Battery Monitor

Defaults are invalid for SpeedyBee f405v3

I used the following:

[BATT_MONITOR](https://ardupilot.org/copter/docs/parameters.html#batt-monitor) = 4

[BATT_VOLT_PIN](https://ardupilot.org/copter/docs/parameters.html#batt-volt-pin) = 10

[BATT_CURR_PIN](https://ardupilot.org/copter/docs/parameters.html#batt-curr-pin) = 11

[BATT_VOLT_MULT](https://ardupilot.org/copter/docs/parameters.html#batt-volt-mult) = 10.885

To estimate scales: Setup -> Optional Hardware -> Battery Monitor

Formula for current evaluation from Ardupilot sources:

`current_amps = (_curr_pin_analog_source->voltage_average() - _cur_amp_offset) * _curr_amp_per_volt`

_cur_amp_offset corresponds to BATT_AMP_OFFSET

_curr_amp_per_volt corresponds to BATT_AMP_PERVOLT

Steps I used to calculate _cur_amp_offset and _curr_amp_per_volt:

1. Set BATT_AMP_OFFSET = 0, BATT_AMP_PERVOLT = 1

2. Measure real current using multimeter attached between battery and fcu in two states (current_amps): disarmed and armed. Also write down corresponding battery_current value shown in ardupilot (_curr_pin_analog_source->voltage_average()).

3. Values of battery_current will stand for corresponding _curr_pin_analog_source->voltage_average() values

4. Solve system of equations with measured values for _curr_pin_analog_source->voltage_average() and current_amps

![1690879405161](https://github.com/ahiver/docs/assets/132704936/4143aa64-8d5d-4b0d-82f0-30d6bbeb8ff9)

[BATT_AMP_OFFSET](https://ardupilot.org/copter/docs/parameters.html#batt-amp-offset) = 0.049

[BATT_AMP_PERVLT](https://ardupilot.org/copter/docs/parameters.html#batt-amp-pervlt) = 27.27

## Flight Modes

Set channel

[FLTMODE_CH](https://ardupilot.org/copter/docs/parameters.html#fltmode-ch) = 7

https://ardupilot.org/copter/docs/parameters.html#fltmode-ch

Assign AltHold, Landing, AutoTune modes

## Test Fly in stabilize mode

adjust pids if any oscilations are seen

https://ardupilot.org/copter/docs/initial-tuning-flight.html

The first priority when tuning an multirotor aircraft is to establish a stable tune, free of oscillations, that can be used to do further tests.

Arm the aircraft in STABILIZE

Increase the throttle slowly until the aircraft leaves the ground

If the aircraft starts to oscillate immediately abort the takeoff and/or land the aircraft

Reduce all the following parameters by 50%

[ATC_RAT_PIT_P](https://ardupilot.org/copter/docs/parameters.html#atc-rat-pit-p-ac-attitudecontrol-multi)

[ATC_RAT_PIT_I](https://ardupilot.org/copter/docs/parameters.html#atc-rat-pit-i-ac-attitudecontrol-multi)

[ATC_RAT_PIT_D](https://ardupilot.org/copter/docs/parameters.html#atc-rat-pit-d-ac-attitudecontrol-multi)

[ATC_RAT_RLL_P](https://ardupilot.org/copter/docs/parameters.html#atc-rat-rll-p-ac-attitudecontrol-multi)

[ATC_RAT_RLL_I](https://ardupilot.org/copter/docs/parameters.html#atc-rat-rll-i-ac-attitudecontrol-multi)

[ATC_RAT_RLL_D](https://ardupilot.org/copter/docs/parameters.html#atc-rat-rll-d-ac-attitudecontrol-multi)

## Manual Tunning of Roll and Pitch (in case of oscillations and overshooting)

Manual tuning may be required to provide a stable tune before Autotune is run, or if Autotune does not produce an acceptable tune. The process below can be done on roll and pitch at the same time for a quick manual tune provided the aircraft is symmetrical. If the aircraft is not symmetrical, then the process should be done for roll and pitch individually.

The pilot should be especially careful to ensure that ATC_THR_MIX_MAN and MOT_THST_HOVER are set correctly before manual tuning is started.

If using[ Transmitter based tuning](https://ardupilot.org/copter/docs/common-transmitter-tuning.html#common-transmitter-tuning), set the minimum value of the tuning range to the current safe value and the upper range to approximately 4 times the current value.

For each axis:
- If the vehicle already oscillates in an axis, first lower the P, D, and I terms in 50% steps until stable, before starting manual tuning.
- Increase the D term in steps of 50% until oscillation is observed
- Reduce the D term in steps of 10% until the oscillation disappears
- Reduce the D term by a further 25%
- Increase the P term in steps of 50% until oscillation is observed
- Reduce the P term in steps of 10% until the oscillation disappears
- Reduce the P term by a further 25%
- Each time the P term is changed set the I term equal to the P term.

## Fly in Altitude hold mode

- [MOT_HOVER_LEARN](https://ardupilot.org/copter/docs/parameters.html#mot-hover-learn) = 2

- Take off in STABILIZE and increase altitude to 5m

- Switch to AltHold and be ready to switch back to STABILIZE.

- Throttle should be at middle position otherwise drone will slowly descend or ascend.

- Ensure the aircraft has spent at least 30 seconds in hover to let the hover throttle parameter converge to the correct value. 

- Land and disarm the aircraft.

- [PSC_ACCZ_I](https://ardupilot.org/copter/docs/parameters.html#psc-accz-i) to 2 x [MOT_THST_HOVER](https://ardupilot.org/copter/docs/parameters.html#mot-thst-hover)

- [PSC_ACCZ_P](https://ardupilot.org/copter/docs/parameters.html#psc-accz-p) to [MOT_THST_HOVER](https://ardupilot.org/copter/docs/parameters.html#mot-thst-hover)



If AltHold starts to oscillate up and down the position and velocity controllers may need to be reduced by 50%
- PSC_POSZ_P
Position (vertical) controller P gain.
Converts the difference between the desired altitude and actual altitude into a climb or descent rate which is passed to the throttle rate controller (1.000 to 3.000)

- PSC_VELZ_P
Velocity (vertical) controller P gain.
Converts the difference between desired vertical speed and actual speed into a desired acceleration that is passed to the throttle acceleration controller (1.000 to 8.000)


**Potential Problems:**
- High vibrations can lead to the copter rapidly climbing as soon as altitude hold is engaged.
Copter slowly descends or climbs until the pilot retakes control in stabilize. Normally this is caused by not having the throttle stick in the mid position. This commonly happens when the pilot is switching into AltHold from a manual flight mode (like Stabilize) on a copter that does not hover at mid throttle.
- The motors seem to stop for a moment just as AltHold is engaged but then it soon recovers. This normally occurs when the pilot enters AltHold while climbing rapidly. The target altitude is set at the moment the pilot switches into alt hold but because the vehicle is rising quickly it flies above the target. The aggressive altitude hold controller then responds by momentarily reducing the motors to near minimum until the copter begins falling back to the target altitude. The workaround is to enter AltHold while the copter is flying at a stable altitude.
- Air pressure changes cause the vehicle to drift up or down by a couple of meters over longer period of time or for the altitude shown on the GCS to be inaccurate by a couple of meters including occasional negative altitudes (meaning altitudes below the home altitude).
- Momentary altitude loss of 1m ~ 2m when the copter levels out after a high speed forward flight. This is caused by an aerodynamic effect which leads to a momentary low pressure bubble forming on the top of the copter where the autopilot is mounted which leads the altitude hold controller to believe it is climbing so it responds by descending. There is no cure for this behaviour at the moment although increasing the EK2_ALT_M_NSE parameter reduces the effect but increases the change of Common Problem #1 listed above. The EK2_ALT_M_NSE parameter has a range from 0.1 to 10.0 and allows increments of 0.1.
- Altitude hold becomes erratic when the vehicle is close to the ground or during landing. This can be caused by the barometer being affected by pressure changes created by prop-wash. The solution is to move the autopilot out of the prop wash effect or shield it within an appropriately ventilated enclosure. https://learn.parallax.com/elev-8-v3-quadcopter-assembly-guide/step-16-shield-sensors-and-install-fc-cover


## After First flight without goggles

Increase thrust/attitude ratio from 0.1 to make throttle more responsive. Comfortable value depends on drone weight. 
ATC_THR_MIX_MAN = 0.3
(careful, too high values may cause high jump of the copter on start)


PSC_ACCZ_P = MOT_THST_HOVER * 2 = 0.4

PSC_ACCZ_I = MOT_THST_HOVER * 2 = 0.4

Adjust MOT_SPIN_ARM and MOT_SPIN_MIN

# Mavlink connection to uart

Ardupilot:

SERIAL3_PROTOCOL = 2 (MavLink 2)

SERIAL3_BAUD = 921

Test fly (hover) in AltHold or Loiter until the hover thrust value has been learned. You will know this has happened when it is hovering with the throttle at mid stick. Or you can hover in any mode and then review the log and look at the average CTUN>Tho value.

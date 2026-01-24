**🚀 EdgeTX 2.11.X Widget: “All_IN_1” – Compatible with buttons or touchscreen! 🚀**

If you fly helicopters with RotorFlight, this All_IN_1 widget (version 2.1.0) (only in French for the moment) is an all in one dashboard that displays all your essential telemetry on your radio screen. 
No more multiple, cluttered widgets – everything is grouped, customizable and highly visual! 😎

This explains all features in detail, based on the Lua code. It is home made and designed to be displayed in full screen with or without title bar.
________________________________________
**1. Main strengths, capacity management and sensor selection tool**
* 	You configure your battery directly in the display, from 1000 mAh to 10000 mAh, so you are no longer dependent on the RotorFlight setting.
* 	You must create an mAh telemetry sensor with source Curr, type Calculated, and Consomm as formula.
* 	Your remaining capacity is calculated by the widget based on your battery setting and the mAh sensor.
* 	In the widget settings, “Info Threshold”, you set a value between 20 and 50 so that the script gives you voice prompts every 3% of remaining capacity starting from this threshold.
* 	In TOOLS you select your sensors via a very simplified screen.
________________________________________
**2. Main telemetry display**
The widget reads and displays a ton of sensor data in real time:
* 	VBAT: Main battery voltage (e.g. LiPo).
* 	VBEC: BEC voltage (regulator for electronics).
* 	CURR: Current draw (in A).
* 	RPM: Revolutions per minute (e.g. rotor head for helis).
* 	RSSI: Radio signal (RX/TX link quality in %).
* 	TFBL: FBL temperature (flybarless controller).
* 	TESC: ESC temperature (motor controller).
* 	CONS: Total consumption (in mAh).
* 	VFR: Frame rate quality (in %).
* 	CHP: FBL processor load max in real time.
________________________________________
**3. Two visual display modes**
Choose between LEDS (linear bars) or ARCS (circular gauges) – switchable via a button or a global variable (GV7).
*	LEDS mode (segments.lua): Horizontal bars with 10 segments per gauge. Dynamic colors (blue/orange/red) according to thresholds (e.g. fuel >50% blue, <20% red). Shows min/max when link is weak (VFR <5%).
*	ARCS mode (arcs.lua): Circular gauges with filled arcs (270°). Configurable thickness (option “Thick”). Colors configurable like in LEDS mode. Displays an inner arc for min/max (red for alerts).
Both modes show current values plus extremes (e.g. min RSSI, max TEMP). Great for monitoring in flight! 📈
________________________________________
**4. Extremes tracking and advanced stats**
1. Mins/Max: Automatically tracks minima (e.g. RSSI min, VFR min) and maxima (e.g. TEMP max, peak current) during the flight. 
1. Resets when timer <30 s and goes back >30 s (takeoff detection).
*	Battery stats: Capacity bar (in %) with dynamic colors. Calculates:
*	Average and peak current.
*	Average consumption (mAh/min).
*	Estimated remaining time (based on current consumption, if flight time >30 s).
*	Flight counter: Automatically increments (GV8) at each detected takeoff. Displays “Flights: X”.
________________________________________
**5. Alerts and voice prompts**
*	Low fuel: Voice prompt of battery % when below the configurable threshold (“SeuilInfo”, default 40%). Speaks every 3% below it (e.g. “30 percent”).
*	Configurable alert colors:
*	Capacity: Blue >50%, Orange 20–50%, Red <20%.
*	TEMP (TFBL/TESC): Blue <40°C, Orange 40–60°C, Red >60°C.
*	RSSI/VFR: Blue >60%, Orange 40–60%, Red <40%.
*	Tracking is enabled when RSSI = 100% for >2 s (“in flight” mode). This tracking ensures correct logging of the minimum RSSI value.
________________________________________
**6. Customization and editing**
*	Widget options: In the EdgeTX interface – Line thickness, number of battery cells, alert threshold, colors (Blue/Orange/Red/Background/Arcs/Text).
*	Sensor config: In TOOLS using a simplified view to map your sensors (e.g. mAh to get cumulative consumption). Auto refresh every 100 loops.
*	Capacity editing: Clickable “LiPo: XmAh” button (touch or ENTER). Popup with +/-/value (10–200 × 100 mAh). Saved in GV1.
*	Mode change: Screen icon button. Popup with “LEDS” or “ARCS” (select with +/-/ENTER). Saved in GV7.
*	Touch debounce: For touchscreens, ignores very fast taps (<0.2 s).
________________________________________
**7. Quick installation**
1. 	Copy the /WIDGETS and /SCRIPTS/ folders to your SD card.
1. 	Add the widget to a telemetry screen in full screen with or without title bar.
1. 	Test it! If there is an error (e.g. missing file), it displays a clear message.


Be sure to also read this page to configure your encoders: https://github.com/K7MDL2/SDRPlusPlus/wiki

Dec 3, 2025 - Reworked the encoder and switch configuration scheme to make more generic. less hard coded setting up for future config file and somewhat simpler.  

Now there is only 1 dt_overlay for each device in */boot/firmware/config.txt* on RPi 5, */boot/config.txt* on RPi4.

    dtoverlay=rotary-encoder,pin_a=18,pin_b=17,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=20,pin_b=26,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=16,pin_b=19,relative_axis=1,steps-per-period=1
    dtoverlay=gpio-key,gpio=8,label="rotary-switch-8",keycode=184
    dtoverlay=gpio-key,gpio=25,label="rotary-switch-25",keycode=185

The pathnames for each device event file are defined in *main_window.h*

    const char* ENC_VFO = "/dev/input/by-path/platform-rotary@12-event";  // for PinA=GPIO18 (0x12)
    const char* ENC_AUX1 = "/dev/input/by-path/platform-rotary@14-event"; //  for PinA=GPIO20 (0x14)
    const char* ENC_AUX2 = "/dev/input/by-path/platform-rotary@10-event"; //  for PinA=GPIO16 (0x10)
    const char* ENC_AUX1_SW = "/dev/input/by-path/platform-button@19-event"; //  for PinA=GPIO25 toggle function (0x19)
    const char* ENC_AUX2_SW = "/dev/input/by-path/platform-button@8-event"; //  for PinA=GPIO8 toggle function (0x8)

These have device IDs so that we can assign a role to them later

	#define _VFO_ENC   6
	#define _AUX1_ENC  7  // encoder ID
	#define _AUX2_ENC  8

	#define _AUX1_SW  185  // GPIO SW ID (key code)
	#define _AUX2_SW  184

Create switch and encoder Role IDs that get mapped to a device ID at time of read.  More than 1 role can be assigned to an encoder, only 1 can be active at a time.

	#define _VFO 		 1  // role IDs to assign to an encoder
	#define _FFT_MIN 	 2
	#define _FFT_MAX 	 3

	#define _ZOOM 		 4
	#define _SNAP_INTERVAL   5

Function *open_encoder(int device)* is now *open_GPIO_device(int device)* as it serves any device.  It opens one of the 5 devices.

Function *read_switch(int device)* reads 1 of the switches (_AUX1_SW or _AUX2_SW) and returns a switch state value

Function *read_encoder(int device)* reads 1 of the encoders (_VFO, _AUX1_ENC, _AUX2_ENC) and returns a count value

If a switch has been pressed (e_dir != 0), the assigned function for that associated encoder is toggled (made active).  Here the first Aux encoder switch is polled and if pressed, toggles between FFT Min and FFT Max. 

    if ((e_dir = read_switch(_AUX1_SW)) !=0) { // read switch 
	//flog::info("SWITCH1: state={0}", e_dir);
	if (enc_aux1_sw == _FFT_MIN)
		enc_aux1_sw = _FFT_MAX;   // toggle role assignment
	else
		enc_aux1_sw = _FFT_MIN;
    }	

An encoder is read by calling read_encoder with the encoder ID.

    int enc_count = read_encoder(_VFO_ENC);  // read encoder assigned to VFO
    ... do stuff with enc_count ...
    possible values are -x, 0, +x.  
    Most common is +1 or -1. for 1 event since last read.  0 is no event to report
    sign is direction.

Read encoder _AUX2_ENC if Snap Interval (aka Tune Step Rate) is active

    if ((enc_aux2_sw == _SNAP_INTERVAL) && (e_dir = read_encoder(_AUX2_ENC)) != 0) {
        ... do stuff  with e_dir which is the direction.  Possible values are 0, 1
    }

Read encoder _AUX1_ENC if FFT MAX is active

    if ((enc_aux1_sw == _FFT_MAX) && (e_dir = read_encoder(_AUX1_ENC)) != 0) {
        ... do stuff  with e_dir which is the direction.  Possible values are 0, 1
    }



Dec 3, 2025 - Pushing the 2nd encoder switch now toggles between Zoom and Snap Interval.  It is very basic.  Rotate clockwise and the interval (aka tuning step rate) increases from 1Hz to 1MHz by a factor of 10 then stops.  Counterclockwise to reverse back to 1Hz.  The displayed Snap Interval is *per demod mode* and is not updated or saved today.  I have not figured out how to do that from main_window.cpp, it is done in the radio module code.

Dec 2, 2025 - Added in support for 2 encoder push switches.  The first is configured to toggle between FFT MIN and MAX.  The 2nd toggles between ZOOM and a function TBD.

Dec 1, 2025 - Refactored code to break out open file and read encoders into their own functions.  Only 1 line is needed to get result values in the main code now.  Added support to open and read up to 3 encoders.  Uses a #define device ID (E_VFO, E_FFT_MAX, E_FFT_MIN, E_ZOOM) to identify which encoder.  If the file is not open on read it will open the file and remember the file handle.  If the file cannot be opened, then an error is printed to the log and a count of zero is returned which causes no action on that read attempt.

The key to making this work is creating your device configuration in /boot/firmware/config.txt.   I have 3 entries for 3 encoders and 2 entries for the encoder pushbuttons.

    dtoverlay=rotary-encoder,pin_a=18,pin_b=17,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=20,pin_b=26,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=16,pin_b=19,relative_axis=1,steps-per-period=1
    
    dtoverlay=gpio-key,gpio=8,label="rotary-switch-8",keycode=184
    dtoverlay=gpio-key,gpio=25,label="rotary-switch-25",keycode=185

On bootup unique device event files are created that you can open for read.  

Matching config in the form of hard-coded path+filenames are in the core/src/gui/main_window.h until config is added in the future.

	#define __RASPI__  // eventually make this a CMake -Doption

    int open_encoder(int device);
    int read_encoder(int device);
    int read_switch(int device);
	
	#define E_VFO 		1
	#define E_FFT_MIN 	2
	#define E_FFT_MAX 	3
	#define E_ZOOM 		4
	#define E_FFT_TOGGLE   185
	#define E_AUX1_TOGGLE  184
	int enc_sw1 = E_FFT_MIN;
	int enc_sw2 = E_ZOOM;
	int e_dir = 0;

	#ifdef __RASPI__   // for Pi only - customize if pins are changed	
	// On a RPi5 add this line to the /boot/firmware/config.txt to enable rotary encoder in the file system
	// On a RPi4 add this line to the /boot/config.txt to enable rotary encoder in the file system
	// dtoverlay=rotary-encoder,pin_a=18,pin_b=17,relative_axis=1,steps-per-period=1
	// Do the same for additional encoders with their pin numbers
        // rotary@12 is a rotary encoder with a Pin A gpio address of hex 12, or IO18 decimal.
		const char* ENC_VFO = "/dev/input/by-path/platform-rotary@12-event";  // for PinA=GPIO18	
		const char* ENC_ZOOM = "/dev/input/by-path/platform-rotary@10-event"; //  for PinA=GPIO16
		const char* ENC_FFT_MIN = "/dev/input/by-path/platform-rotary@14-event"; //  for PinA=GPIO20
		const char* ENC_FFT_MAX = "/dev/input/by-path/platform-rotary@14-event"; //  for PinA=GPIO20 toggled function
		const char* ENC_FFT_TOGGLE = "/dev/input/by-path/platform-button@19-event"; //  for PinA=GPIO25 toggle function
		const char* ENC_AUX1_TOGGLE = "/dev/input/by-path/platform-button@8-event"; //  for PinA=GPIO8 toggle function

	#endif

Note that in this example above I have FFT_MIN and MAX sharing the same encoder.  The switch processing then toggles who owns that encoder.  Note the encoders are using pin A values of 18, 16 and 20, switch GPIO pins are 8 and 25.

Eventually I want to pass CMake a -Doptionxxx value to enable RPi features, or not. For now, is it locally defined.  

Below you can see read_encoder(device_index) used in main_windows.cpp.  This will automatically open the associated file if needed, no initialization required.

		#ifdef __RASPI__
		// Handle VFO Encoder
		int enc_count = read_encoder(E_VFO);
		if (enc_count != 0) {			
			double nfreq;
			if (vfo != NULL) {
				// Select factor depending on modifier keys
				double interval;

For switches use read_switch() the same way.  One difference is you get a key code and on/off state.  The key code is chosen to not match any normal keyboard key assignment (like 'Enter') and is used to identify the device. Then ON/OFF is used.  Additionally, a variable for each encoder switch is created and assigned the current function device ID.  It is simply toggled on each switch press.

Nov 30, 2025 - Added Basic VFO encoder into SDR++ main_window.cpp.  Cloned the Scroll wheel tuning section and replaced the wheel events with encoder dir values, -1, 0 or +1.  









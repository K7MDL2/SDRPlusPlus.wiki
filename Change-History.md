Dec 1, 2025 - Added in support for 2 encoder push switches.  The first is configured to toggle between FFT MIN and MAX.  The 2nd toggles between ZOOM and a function TBD.

Refactored code to break out open file and read encoders into their own functions.  Only 1 line is needed to get result values in the main code now.  Added support to open and read up to 3 encoders.  Uses a #define device ID (E_VFO, E_FFT_MAX, E_FFT_MIN, E_ZOOM) to identify which encoder.  If the file is not open on read it will open the file and remember the file handle.  If the file cannot be opened, then an error is printed to the log and a count of zero is returned which causes no action on that read attempt.

This config is hard-coded in the core/src/gui/main_window.h until config is added in the future.

	#define __RASPI__  // eventually make this a CMake -Doption

	#define E_VFO 		1
	#define E_FFT_MIN 	2
	#define E_FFT_MAX 	3
	#define E_ZOOM 	        4

	#ifdef __RASPI__   // for Pi only - customize if pins are changed	
	// On a RPi5 add this line to the /boot/firmware/config.txt to enable rotary encoder in the file system
	// On a RPi4 add this line to the /boot/config.txt to enable rotary encoder in the file system
	// dtoverlay=rotary-encoder,pin_a=18,pin_b=17,relative_axis=1,steps-per-period=1
	// Do the same for additional encoders with their pin numbers

		const char* ENC_VFO = "/dev/input/by-path/platform-rotary@12-event"; // for PinA=GPIO18
		// rotary@12 is a rotary encoder with a Pin A gpio address of hex 12, or IO18 decimal.
		const char* ENC_ZOOM = "/dev/input/by-path/platform-rotary@10-event"; //  for PinA=GPIO16
		const char* ENC_FFT_MIN = "/dev/input/by-path/platform-rotary@14-event"; //  for PinA=GPIO20
		const char* ENC_FFT_MAX = "/dev/input/by-path/platform-rotary@14-event"; //  for PinA=GPIO20

	#endif

This is in my /boot/firmware/config.txt   I have 2 entries for the encoder pushbuttons here also for later code work.

    dtoverlay=rotary-encoder,pin_a=18,pin_b=17,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=20,pin_b=26,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=16,pin_b=19,relative_axis=1,steps-per-period=1
    
    dtoverlay=gpio-key,gpio=8,label="rotary-switch-8",keycode=184
    dtoverlay=gpio-key,gpio=25,label="rotary-switch-25",keycode=185

Note that in this example I have FFT_MIN and MAX sharing the same encoder.  This is temporary to allow ZOOM to have an encoder.  When the push switch processing is added I can then toggle who owns the encoder.

Eventually I want to pass CMake a -Doptionxxx value to enable RPi features, or not. For now, is it locally defined.  Note my other 2 encoders are using pin A values of 16 and 20.

Below you can see read_encoder(device_index) used in main_windows.cpp.  This will automatically open the associated file if needed, no initialization required.

		#ifdef __RASPI__
		// Handle VFO Encoder
		int enc_count = read_encoder(E_VFO);
		if (enc_count != 0) {			
			double nfreq;
			if (vfo != NULL) {
				// Select factor depending on modifier keys
				double interval;

Nov 30, 2025 - Added Basic VFO encoder into SDR++ main_window.cpp.  Cloned the Scroll wheel tuning section and replaced the wheel events with encoder dir values, -1, 0 or +1.  









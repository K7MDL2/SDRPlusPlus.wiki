I have 3 encoders and 2 switches assigned to multiple roles.  One is VFO using a quality 128ppr encoder. There are 2 "Aux" encoders, these are your standard 24ppr encoders with detent with integral push switch.

Code has been added to SDR++ in core/src/gui/main_window.cpp and .h to read and process these devices for 5 "Roles".  The Aux encoders share 2 Roles each.  The push switch toggles the active Role.

1. VFO
2. FFT Max
3. FFT Min
4. Zoom
5. Snap Interval

Below is how they are configured and used today.  There is no config file yet.

_______________________________________

There is 1 dt_overlay line for each device in */boot/firmware/config.txt* on RPi 5, */boot/config.txt* on RPi4.

    dtoverlay=rotary-encoder,pin_a=18,pin_b=17,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=20,pin_b=26,relative_axis=1,steps-per-period=1
    dtoverlay=rotary-encoder,pin_a=16,pin_b=19,relative_axis=1,steps-per-period=1
    dtoverlay=gpio-key,gpio=25,label="rotary-switch-25",keycode=185
    dtoverlay=gpio-key,gpio=8,label="rotary-switch-8",keycode=184
   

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

Switch and encoder Role IDs get mapped to a device ID at time of read.  More than 1 role can be assigned to an encoder, only 1 can be active at a time.

	#define _VFO 		 1  // role IDs to assign to an encoder
	#define _FFT_MIN 	 2
	#define _FFT_MAX 	 3

	#define _ZOOM 		 4
	#define _SNAP_INTERVAL   5

Function *open_GPIO_device(int device)* opens one of the 5 devices.  This is done automatically when you read the device, no need to call it yourself.

Function *read_switch(int device)* reads 1 of the switches (_AUX1_SW or _AUX2_SW) and returns a switch state value.  Opens the event file if needed.

Function *read_encoder(int device)* reads 1 of the encoders (_VFO, _AUX1_ENC, _AUX2_ENC) and returns a count value.   Opens the event file if needed.

If a switch has been pressed ( read_switch(device ID) != 0 ), the assigned Role for that associated encoder is toggled (made active).  Here the first Aux encoder switch is polled and if pressed, toggles between FFT Min and FFT Max roles. 

    if ((e_dir = read_switch(_AUX1_SW)) !=0) { // read switch 
	//flog::info("SWITCH1: state={0}", e_dir);
	if (enc_aux1_sw == _FFT_MIN)
		enc_aux1_sw = _FFT_MAX;   // toggle role assignment
	else
		enc_aux1_sw = _FFT_MIN;
    }	

An encoder is read by calling read_encoder with the encoder ID.

    int enc_count = read_encoder(_VFO_ENC);  // read encoder assigned to VFO
    ... if enc_count != 0 then do stuff with enc_count ...
    enc_count possible values are -x, 0, +x.  
    Most common is +1 or -1 but could be higher if multiple events came fast since last read.  0 is no event to report
    sign is direction.

Read encoder _AUX2_ENC if Snap Interval (aka Tune Step Rate) is active

    if ((enc_aux2_sw == _SNAP_INTERVAL) && (e_dir = read_encoder(_AUX2_ENC)) != 0) {
        ... do stuff  with e_dir which is the direction.  Possible values are -x & +x
    }

Read encoder _AUX1_ENC if FFT MAX is active

    if ((enc_aux1_sw == _FFT_MAX) && (e_dir = read_encoder(_AUX1_ENC)) != 0) {
        ... do stuff  with e_dir which is the direction.  Possible values are -x & +x.
    }

You can assign any role to any device dynamically.  The long-term goal is to map role assignments to devices via a config file.

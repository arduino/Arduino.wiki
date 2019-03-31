Arduino: 1.8.2 (Windows 8.1), Board: "Arduino/Genuino Uno"

In file included from C:\Users\Digvijay\Desktop\arduino programs\New folder (2)\retrowatch-master\RetroWatch_Arduino\RetroWatchArduino_u8glib\RetroWatchArduino_u8glib.ino:32:0:

bitmap.h:1269: error: variable 'bitmap_array' must be const in order to be put into read-only section by means of '__attribute__((progmem))'

 PROGMEM const unsigned char* bitmap_array[] = {

                                           ^

RetroWatchArduino_u8glib:124: error: variable 'weekString' must be const in order to be put into read-only section by means of '__attribute__((progmem))'

 PROGMEM const char* weekString[] = {"", "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"};

                                ^

RetroWatchArduino_u8glib:125: error: variable 'ampmString' must be const in order to be put into read-only section by means of '__attribute__((progmem))'

 PROGMEM const char* ampmString[] = {"AM", "PM"};

                                ^

RetroWatchArduino_u8glib:162: error: variable 'strIntro' must be const in order to be put into read-only section by means of '__attribute__((progmem))'

 PROGMEM const char* strIntro[] = {"Retro", "Watch", "Arduino v1.0"};

                              ^

exit status 1
variable 'bitmap_array' must be const in order to be put into read-only section by means of '__attribute__((progmem))'

This report would have more information with
"Show verbose output during compilation"
option enabled in File -> Preferences.

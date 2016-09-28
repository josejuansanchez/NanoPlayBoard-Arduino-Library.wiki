### COMMANDS IDs
```
ID_POTENTIOMETER_READ       10
ID_POTENTIOMETER_SCALE_TO   11

ID_LDR_READ                 20
ID_LDR_SCALE_TO             21

ID_RGB_ON                   30
ID_RGB_OFF                  31
ID_RGB_TOGGLE               32
ID_RGB_SET_COLOR            33
ID_RGB_SET_INTENSITY        34

ID_BUZZER_PLAY_TONE         40
ID_BUZZER_STOP_TONE         41

ID_LEDMATRIX_PRINT_CHAR     50
ID_LEDMATRIX_PRINT_PATTERN  51
ID_LEDMATRIX_PRINT_STRING   52
ID_LEDMATRIX_PRINT_IN_LAND  53
```

### JSON Messages
```
{"id":0}
{"id":1}
{"id":2, "r":0, "g":255, "b":0}
{"id":3, "frequency":440, "duration":10}
{"id":4, "text":"hello dublin"}
{"id":5, "pattern":[16, 72, 8, 72, 16]}
```
These controls operate from the Arduino side, which means that with exception of the ambient light from the monitor, lighting effects, or "modes" can be running without the Processing application running.

Lines 42 - 62 set up the variables and pin connection between our breadboard and Arduino, so here definitions can be changed if different input pins are being used.

```
  #define OFF_PIN 8
  #define AMBIENT_PIN 7
  #define WHITE_PIN A0
  #define COLOR_PIN A1
```

Because of the use of button switches, pressing one changes a Boolean variable, while turning off all the rest. A.k.a., turns on one mode and switches off the other modes. This is what is happening in lines 105-125.

Follow that is each mode and what they actually do. For instance, if `offSwitch == true`, then the LED array is filled with zeros to turn them off.

```
  if(offSwitch == true) {
    memset(leds, 0,  NUM_LEDS * sizeof(struct CRGB)); //filling Led array by zeroes
    FastLED.show();
  }
  if(whiteSwitch == true){
    for(int i = 0; i < NUM_LEDS; i++){
      leds[i] = CRGB(whiteState/5,whiteState/5,whiteState/5);
      FastLED.show();
    }
  }
```
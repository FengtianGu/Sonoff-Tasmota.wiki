# Arilux AL-LC04 (AL-LC04:WIFI Smart RGBW Controller With 24key IR Romote,Working Voltage:DC9-12V,Output Current:RGBW,4A*4)
* https://www.banggood.com/AL-LC04-1060231.html

These devices can be configured as "generic module" with this GPIO configuration:
* GPIO04 = [51] IRrecv
* GPIO05 = [38] PWM2 (G)
* GPIO12 = [39] PWM3 (R)
* GPIO14 = [37] PWM1 (B)
* GPIO13 = [40] PWM4 (W) [Only for RGBW-Stripe]

Copy this Code to your console to use the 24 Button IR Remote

`
rule1
on IrReceived#Data=0xFFB04F do power1 on endon
on IrReceived#Data=0xFFF807 do power1 off endon
on IrReceived#Data=0xFF906F do dimmer + endon
on IrReceived#Data=0xFFB847 do dimmer - endon
on IrReceived#Data=0xFFB24D do scheme 0 endon
on IrReceived#Data=0xFF00FF do scheme 4 endon
on IrReceived#Data=0xFF58A7 do scheme 2 endon
on IrReceived#Data=0xFF30CF do scheme 3 endon
`

`
rule2
on IrReceived#Data=0xFF9867 do color2 #FF0000 endon
on IrReceived#Data=0xFFE817 do color2 #470D00 endon
on IrReceived#Data=0xFF02FD do color2 #381600 endon
on IrReceived#Data=0xFF50AF do color2 #331E00 endon
on IrReceived#Data=0xFF38C7 do color2 #332800 endon
on IrReceived#Data=0xFFD827 do color2 #00FF00 endon
on IrReceived#Data=0xFF48B7 do color2 #00330A endon
on IrReceived#Data=0xFF32CD do color2 #003314 endon
on IrReceived#Data=0xFF7887 do color2 #00331E endon
`

`
rule3
on IrReceived#Data=0xFF28D7 do color2 #003328 endon
on IrReceived#Data=0xFF8877 do color2 #0000FF endon
on IrReceived#Data=0xFF6897 do color2 #0A0033 endon
on IrReceived#Data=0xFF20DF do color2 #140033 endon
on IrReceived#Data=0xFF708F do color2 #140033 endon
on IrReceived#Data=0xFFF00F do color2 #280033 endon
on IrReceived#Data=0xFFA857 do color2 #FFFFFF endon
`

and then activate the rules

`rule1 1`
`rule2 1`
`rule3 1`

`rule1 5`
`rule2 5`
`rule3 5`

![](http://i65.tinypic.com/28i6ikk.png)

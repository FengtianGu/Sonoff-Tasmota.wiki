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
on IrReceived#Data=FFB04F do power1 on endon
on IrReceived#Data=FFF807 do power1 off endon
on IrReceived#Data=FF906F do dimmer + endon
on IrReceived#Data=FFB847 do dimmer - endon
on IrReceived#Data=FFB24D do scheme 0 endon
on IrReceived#Data=FF00FF do scheme 4 endon
on IrReceived#Data=FF58A7 do scheme 2 endon
on IrReceived#Data=FF30CF do scheme 3 endon
`

`
rule2
on IrReceived#Data=FF9867 do color2 #FF0000 endon
on IrReceived#Data=FFE817 do color2 #470D00 endon
on IrReceived#Data=FF02FD do color2 #381600 endon
on IrReceived#Data=FF50AF do color2 #331E00 endon
on IrReceived#Data=FF38C7 do color2 #332800 endon
on IrReceived#Data=FFD827 do color2 #00FF00 endon
on IrReceived#Data=FF48B7 do color2 #00330A endon
on IrReceived#Data=FF32CD do color2 #003314 endon
on IrReceived#Data=FF7887 do color2 #00331E endon
on IrReceived#Data=FF28D7 do color2 #003328 endon
`

`
rule3
on IrReceived#Data=FF8877 do color2 #0000FF endon
on IrReceived#Data=FF6897 do color2 #0A0033 endon
on IrReceived#Data=FF20DF do color2 #140033 endon
on IrReceived#Data=FF708F do color2 #140033 endon
on IrReceived#Data=FFF00F do color2 #280033 endon
on IrReceived#Data=FFA857 do color2 #FFFFFF endon
`

and then activate the rules

`rule1 1`
`rule2 1`
`rule3 1`

`rule1 5`
`rule2 5`
`rule3 5`

![](http://i65.tinypic.com/28i6ikk.png)


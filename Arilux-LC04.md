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
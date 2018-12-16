Hier ein kleines Tutorial wie ein Fake Sonoff Touch aus China mit einem ESP8285 mit Tasmota geflasht wird.
Hierbei werde ich so tun als währe es ein ESP8266 währe. (Sind quasi identische Chips) 
Wer mehr darüber erfahren will, sollte sich das [>hier<](https://de.wikipedia.org/wiki/ESP8266) durchlesen.

⚠️ Achtung Lebensgefährliche Spannung! ⚠️

Hausstromgeräte sind keins Spielzeug! Bitte macht nichts was ihr bereuen könntet! Ein Stromschlag kann tödlich enden! Ich Übernehme keinerlei Verantwortung für Sach oder Personenschäden! Falls ihr euch nicht sicher seid zieht jemanden dazu der sich mit solchen Sachen auskennt! falls ihr keinerlei Ahnung von den gefahren und der Materie habt, LASST ES BITTE EINFACH!

![](https://lh3.googleusercontent.com/zk4Bf5x2abR8JgKWoTiWskPX8jRepgXvwRnm-0-2RYTQOAYEhMcTInIVUCmSOlE6pOFo-fbwOeTZTROJoKYR_9UJUlqKRp0t0B3QLSgxr4NlLITIwi09jpW1F05kp59x3imIBAC07FGckEvOI-gNxxgq7kl5Oztc1bTAtanz_EGNcMmV2AjFdux-8DCez57Bs7PTA7ce4niTBkCOIGW-Niih6mtMDpfigu1dWZNVHUfA3fAqwCMq8A_ACHeuSUZxBWnrr_8pS422XcZh-SSFxjg--_AMOm_ELCwMeqWxauFxNnXaTSa1GV2GiSzSefbylt3hG37b4yoJZuiFoFR8_sPIcuisdAUiCmXGDa_f9_qO7p8g9trVTvWIwcUDpvuavKtxIgRrXDgeyzosoAla6yf5bRJLyEUE1kaZ-G_tb57QAU7-vkVf6fMb4EsEDrjcHSkxpLN1HpRZTmVP_xsxajWaxEawMO5t4kqD_Wz4g8YB9on8fZJArhRY7J5IVqOZCDoSKJRVN-a2bjNEds6IBhuG7TLsxjwWUuoDGM08UsB9D0iHT9EX5Kg3kZCnmeqr8Bgcaz-JZOm3IaIXpwfN10qpK6hfXJdnKPG692Wp0OuPIQqzs99k0zxvek2NGqcB65QMVchv2DLMqPxbp3jzMgeY38jcLl2q0QYvHQXOA07APAwIEaE9CQ-NWFirxHFwJEFpPNIrs--9S8mXzQ=w958-h719-no)

![](https://lh3.googleusercontent.com/JVRY5c9evusXeKW-D0b5XAt0bOpGPoPSn2esUJgbNf7Hxrw8LmJKmeJW2FV9KDDwyPi0d3piMx5rzLtOG0vcUIwkaK22LJhdp2eEWR0evDry0q8oI4sh58QJUD72N-PMKVZQUn_Vetc8ivwtPiVttvhPCB47n_zOYnwVPS19ws5N1bs_whi22ec621JimPLhVXtziMaY41L87rsg3eVfDSy0oGYAKUXh03eWc-q5Yg_rnV8ayiaqBBFmudFIQhYT7_qfWJoPjsn-0TnghlRIW84O4ILoLgtv6P8Ozxcw1fyk5FO_21-p7D_rdpxa3oDbF62MfZeAmWz-fTZTNPhSe69344MHMZWpjnXrXWBotuP38b-qGToZRwN4nJPGJWDUXbJB8NZh38jiUCdLauxU6RuG3zgV5CznBpAoe1pobe6Z8ZZSdVABP2NN3UQ8Zy_9i_Y81rNTiw8Sx6IYMhuqKtwz3om6waGYPUiOXyzw5t02rIUAzX1Z8zn5M7_CY2VzBBGSI4XbvwxZJuKghrfnQwn52jY1TOM1dHkpuWPpsZIDBFGqaxcHPj0YGlcG9QdquwObTGGtC-FYEg-QPbNwhUv5h4tlrTxXieRJBBi2jetWKzL5KIagvDObStjDMoAsM8d2Bh6jsNqTUpqcmQBouBgmy1n2w3f9E3i-riJ_cI7c8w-58YzVSuj0tUFTLPN82Vb9k2YRB7HdngLBsQ=w958-h719-no)


Zuerst müsst ihr die Steuerplatine vom Netz trennen! Achtung es handelt sie hierbei um 230V AC Spannung!

⚠️⚠️⚠️LEBENSGEFAHR!⚠️⚠️⚠️

Das Prinzip ist ähnlich wie bei den Sonoff Basic Geräten. Verbunden wird:
Ground - 3,3V - TX - RX

Allerdings brauchen wir noch einen Schalter der das GPIO 0 auf Ground zieht da die Touch Taster nicht mit GPIO 0 Verbunden sind:

![](https://lh3.googleusercontent.com/6t_mPXsg6suuALw4Z_h44b46K7X4feyVTO9sw8lS6uFrx4dMISi0AStnquQ3n8l4GMJtBONh4M_JPhjtRPTBAExehlw2mZHk3mJicWK2-2kolgGB_1VcIavHqfUlE3OaKHmCAZ4Qrx92c8CczeEMI2ITZzpe3S0bBUIPBkUsGiqAFUscg7Pg7sLrEOyVU-BubN25d8XBBfyoY4K-qklwUbuGnGXz9Enla2_XRTOMzka6FaWE8d4FmTI1_fI8Y8nd1SwimqJGOkss_ea0lcMuok80A5ZY2MPh4gBgg0ybSOV6WgIXDSwt5Rb4McKDMBIoFtBmi3oQb42vgAa93l6qJRAelSSb8Z8OH2hlSoykLW7uolah47MXFi-SKTIMKxaLeisO2wUVr68l_zwUYSFgLwo-jhaUB1gm5YTMoljKB7i3WcSVz-KXIfQF5z02O9UypBtdCFX-mAHKqdSxP7cuFFIgKhr7JTcz59AHyAAUBPy4wTNkXEwgK4c4Vzs1kszlf0KM3JTO38ePiGbryYBOS57blQ-Xt5_ulEdEqLr9ZGR3Bbtvcw3D0TI1BAotPzjePNdmqV0146RFHNg1MNKBCDXs6toPQ_WERCKAERNEUOJnNl-7a3tzrs6V7wMOk2NguC3fI0BCRYAurwr9RUNX42FHDTH3wgW-NGnbN5fHXd4do8z9d3skAwg1NqFn5YLeNtSI3a8snFtFMXRlog=w392-h390-no)

Diesen "Pin" können wir nun mit einem Taster verbinden oder ihn manuell auf GPIO 0 ziehen.

Ich habe an dieser stelle einen Taster mit dem "SW" Pad verbunden und die Gegenseite auf den GND Pin Gelötet. Dann noch die anderen Pins (3,3V-3v3,gnd-gnd,tx-rxd,rx-txd) verbinden.

![](https://lh3.googleusercontent.com/6f1-_dYCM_t1KcoWarzMYdFLfDlvbi5xGy8sEoyTdnVK30fdbHVp454xM2O2mHcvqRBKipT1iHTLxifjCuzBaltHUiZBHaQIljfRJ2fhwAMaf9Qxx5F1o2xxPtcLs5ZeglSycbhkQtcTQOZb9xyOELXbilx2ceIjD76rAJJfgOCOSkIwRIH052IN2kcFk8k4d_6tGuh6bXYDTZ8TisAGVaot4YkoyNlBWngQCS7xkrqNZjxqRuXOSE_YlOjQWa-jz5IxjqGVNwM8Ac6mud3HLRKn1NQZF_cMxl2R_hQl53qczNtw6ZEmZpsNEAaabosoVnoxl81mgl7CDYbQOfZ0SuA5wfx1H69DD5nxd4uPUvVHaxEFm4FEL7rLjV49sO924QVqVlRBdn5JKm1xsasE0ZuawJCLpoW2Zh6yTT5YGpT8wjfZIWH-3a9gBZKeSjIGo1Gs2KCYpzCZhOXdssTG_lWMbeHidPr4rybBVPnugdCwCauLtm6WC-ICUXfDdt0pxrUnvoIUkM6GdYxaamJ0D74SUNeCDhV0MAdALJBsQlPd-CCb5vDvz48QG_aOzFj8847nVQyq4VWqdR1r5thZK9CZI6WxIVdVPysSSJMAkVA5jsKfh5DLaCdRBKreSiUt0sWkOg1Y1bh4-LX6E1btGPd8XD-kr9fiSd6_-Egq1hasWJaBnYe0g84uExf_E1wAeJzj9VK7feB-wguE_A=w958-h719-no)

Somit währe das anschließen der Hardware abgeschlossen. 
Das Panel sollte nun anfangen zu leuchten (nachdem das USB am FTDI angeschlossen ist) und auch normal bedienen zu sein. 

![](https://lh3.googleusercontent.com/1stRR3Jx_kpTb2wdw_c0LT6iA4r70qNUwzizvATEeGZaCyOeXwd5vorkRNSSeBZoq5RhBmUCHEGxg0tcP36d8BFYHXf0fd4GzFvvJ2yjjPHgs0wQ7tD30CH-Wn3hZCwxtqqLhByyLe0UuJwXUSZ3jCB-2B04C4hnknic4GeufZUAMqian9CmqDZGFBOUKG_X2uyzIO5DWxfl_gVLswqqIw0Dibi2-eHDb_0WX2_0XiUNoJAXTGfUsf-Dbjpx12VCMLVSgylGEaYscBl7bPbWDtaA6gE8eCmhrCeSstmUYmE3JrOAnT6pq1hCMLyP0mxfGNNFRhIyW0c6HXaMDDi6GGhbXgwuo8C_zWznJTrV62rpNln01lSEoj8YB2rlgWw6O5llXWKCXHkp38d0gDqUcKBBjjaJTchkBBshU4GHziqzunzTGEUcZdxxI0bDCQQje3gq-wscK7qb7Lt1ObAdF2-FGjl6dcoN5ZYykjQ2BdRXx9iQU7kCpXOsTS1HUhyJ7rWf8cKT2tuO9T4tI7vwjl-KZe1Mc10ttllB6ayL7B7nzlN9OpxD5oqDz_-T57hyw9nOUY3lmBEtYTLP6mHaoXlApYhdd_YT4EhHsgUjMTRHptx8_ysuRWlyDmFnSOx6Rc4iM4sKarYesg8xTces4H4HrTcm0kMb63xAwKud26psKQ7BPvtlp_YQAmFMcZ50qW7mnagQL1H6Kl-zCQ=w958-h719-no)

Kommen wir zur Software:

Ich benutze hierzu das Programm Atom.
Nach dem ersten Start geht ihr auf File -> Settings -> Install. Dann suchen wir nach "PlattformIO" und installieren dort die "PlattformIO IDE" (nicht die terminal). Nun ist es zeit für einen Kaffee oder Energy. Das wird eine zeit dauern. Zusätzlich kann noch Clan installiert werden falls Atom danach fragt.
Wenn das ganze dann durchgelaufen ist müssen wir Artom einmal neu Starten.

Nun ladet ihr euch von [>hier<](https://github.com/arendst/Sonoff-Tasmota) die aktuelle Stable version herunter. Die findet ihr unter "releases" und dann Links in der vx.x.x in meinem Fall war es die v6.4.0. Diese entpackt ihr dann an einen beliebigen Ort.

Nun gehen wir wieder in Atom und wählen File -> Add Project Folder. Da fügen wir nun die entpackten zip Ordner ein.
Danach gehen wir in die Platform.ini dateiund machen vor dem "`;env_default = sonoff-DE`" das "`;`" weg. Nun gehen wir in den Ordner sonoff und öffnen hier die "_my_user_config.h_".
Hier wird unter: "`#define STA_SSID1`" die SSID (Name) des WLANS eingetragen.
Unter: "`#define STA_PASS1`" wird das WLAN-Passwort eingetragen.

! Hierbei muss die SSID und das Passwort zwischen den " " stehen!

Nun wählen wir Rechts den Harken (PlattformIO: Build) und Klicken drauf. Falls ihr das speichern vergessen habt werdet ihr nochmal gefragt ob ir das Projekt speichern wollt. Klickt auf "save and build".
Nun dauert es wieder eine weile. 

Wenn der Prozess durchgelaufen ist drückt ihr den Taster den ihr selber auf das Fake sonoff ding angebaut habt und schließt ihn erst dann an. Das ist notwenig um den ESP in den Programming Mode zu versetzen. Habt ihr ihn angeschlossen könnt ihr die taste wieder los lassen. Der "Fake Sonoff" sollte nun keine eingaben mehr an den Touch feldern zulassen wenn ihr alles richtig gemacht habt. 
Ist das der Fall klickt in Atom links auf den Pfeil der nach rechts zeigt (PlattformIO: Upload)
Das kann nun wieder etwas dauern. Danach wird der "Sonoff" neu Starten und ihr müsst nun die neue IP des geflashten "Sonoff"s in den Browser eingeben. Ihr solltet auf die Bekannte Tasmota Startmarke kommen. Nun nur noch das Gerät konfigurieren und fertig! ein meinem Fall ein "Sonoff T1 2CH" Natürlich solltet ihr noch die aufgelöteten Kabel und den Taster entfernen. ;)
The ESP measures the weight. 

Regression:

If old<new-10 or old>new+10 then old=old*0.2+new*0.8

elseif old>new then old=old*0.8+new*0.2

As long as the difference between the previous weight and the new is more than 10g it will modify the old value by 80%. Otherwise if the new value is lower by less than 10g it will modify the value by 20%.

Communication from ESP to Octoprint:

[U:zz;W:yy:L:xx;T:ww;R:vv;A:uu;P:tt]



Synthax: 

U: measured Weight

W: filament weight = U reduced by weight of coil and weight of empty spool

L: length of filament = W divided by density and 2.41

T: temperature

R: relative humidity

A: absolute amount of water = calculated by R, T, and Containersize

P: preassure




Communication from Octoprint to ESP:


<tara:1>  Sets offset to 0.

<cali:xx> Sets factor to xx.

<coil:xx> Sets coilweight to xx g.

<spow:xx> Sets weight of empty spool to xx g.

<dens:xx> Sets density to xx g/cm.

<cont:xx> Sets containersize to xx l.

<alti:xx> Sets altitude to xx m.

<heat:xx> Sets temperature to trigger heaterrelay to xx C.

<dele:1>  Resets all stored values in ESP to default settings.



1) first step when this works is Auto delta Calibration which must be done in the machine in COLD state. Allow it to run, it will probably take some time and do about 6 to 8 iterations. At the end of the iterations, it will show you the SD value. this value SHOULD be not more than 0.050. If it is beyond that, re-initialize the EEPROM, restore the EEPROM fail safe and save the EEPROM. Power off the machine, Power on again and redo Auto Delta Calibration till it returns a value below 0.050. Anything 0.03x is acceptable.

2) once that is done, press "save/store EEPROM". (prompt can differ from version to version)

3) determine the Z-offset : run the nozzle to the bed surface and perform the "fit paper between nozzle and bed" thing. If you can't get low enough, go to the motion menu, disable soft endstops and CAREFULLY drop the Z with 0.1mm increments till the paper is caught between nozzle and bed. (there's a different way to do this just by doing zoffset directly, but I always do it this way).
When you have determined what the Z height is to allow the paper to catch, remember that value. IF for example the Z value is -1.25 (just an example), go to the Zoffset value item in the menu, and add this value to the existing one : say the original value is -6.20, the new Z offset value must be -6.20 - 1.25 = -7.45 in this example. press Store EEPROM at that point.

4) SHUT DOWN THE MACHINE now, and power it on again. Check if the new Zoffset value is still correct. (function check EEPROM emulation)

5) Heat up the bed to 80C. Let it sit for 5 minutes to stabilize. Now do the bed level routines. When done again store to EEPROM.

6) as long as you don't move the printer or would do something physical changing on the bed, you'll not be needing to redo these routines. The only thing which can vary from circumstance to circumstance will be the Zoffset.

7) again, after storing the EEPROM, reboot the Predator and print a bed level pattern. If you're using the standard bullseye AC provides, I would suggest printing that at a higher bed temperature (65�c). You can modify the Z height by dual-pressing the rotary switch, which brings up the babystep correction menu and allows you to correct the Z height LIVE during the test. If you needed to modify it, remember to press "store" when dialed in to your satisfaction, so the machine remembers the Zoffset correction value.

"that's pretty much it"
Once that is done, i find I kinda never have to modify babystep/offset/level again. It's very much a "press print and walk away" machine after this.
Note :
1) without screen it's possible but way harder to complete
2) if this fails it means your machine is battling mechanical issues for sure

# Making the lickport

## Soldering the electronics
1. Add solder to the tabs of the IR LEDs - try to keep the solder on the backside (opposite to LED position).
2. Strip a small amount of the [colours] wire (only enough to solder to the LED) and solder the exposed wires.
3. Place the wires (using helping hands) on the backside of the LEDs (colours x,y are power, a,b are ground). Apply the soldering iron to the connection and the solder should flow quickly and connect. Be careful not to overheat the LED. DO NOT add too much solder as this will prevent the LEDs being seated flush in the 3d printed lickport.
4. Snip the IR sensor legs so they are ~2cm long. 
5. Strip the [colours] wires and solder. Add heatshrink to these cables now. Solder the wires to the sensor [colour-leg combinations].
6. Strip the wires and solder to the 5-pin connectors for each lickport (colour-order here). Colour the white part of the connector to make it easy to determine gnd, power and logic pins - this simplifies plugging into the breadboard.
6. Use the tester circuit to ensure all the components are functioning.
7. Heat the heatshrink around the IR sensor legs. Test the components are functioning again.


## Assembling the lickport
1. Print the bottom and top parts using a 3D printer. We use an Ultimaker. Ensure the plastic is opaque to IR light.
2. Trim the rafts and remove supports from the 3D printed parts.
3. Tap an M3 hole in the bottom piece (recommend tap ease!) - this will secure the lickport to a thorlabs post.
4. Ensure the bottom piece is the correct size for the thorlabs post (printers can vary). If it's too small, file it large enough to slide on.
5. File/sand the bottom of the top piece so it is smooth and then glue the botton and top pieces together (image)
6. Check the tubing holes in the top piece are large enough for your reward tubing (0.8mm ID). If not, enlarge them using a file. Do not be too rough with the 3d printed part.
7. Place one of the LEDs in the cutout at the bottom of the lickport top-piece. Hold it securely in place with a blunt (tip snipped) needle and make sure it is seated flush in the hole. Add a tiny amount of superglue that should flow around the LED. 
8. After the superglue has set (few secondS), remove the needle. Hopefully it is not stuck, if it is, a small amount of force should remove it.
9. Repeat step 7-8 for the other LED. If you added too much solder for the 2 LEDs to both sit flush, you can try and trim it.
10. Place both the sensors on the top platform of the lickport. The dome-shaped sensor should just poke out over the plastic and be aligned with the tube hole and IR LED. Test that the IR beams are being detected using the tester circuit. Importantly, each sensor should only be activated by it's corresponding LED (test by covering each LED at a time). If a sensor is activated by both LEDs either it is in the wrong place or the LED is not seated properly.
11. Once happy with the positioning of the sensors, apply a small amount of superglue to the top platform of the lickport and hold the sensor in place. Repeat this for the other sensor. Ensure the IR beam is appropriate throughout this process, using the tester circuit.
12. Once the parts are set in place, apply epoxy resin or a hot glue gun to secure them.
13. You can test the lickport is assembled correctly using a small opaque material to simulate a mouse tongue. The beam should break when the material is close to the tubing.



# Making the reward reservoirs and tubing
1. Print the lickport reservoir using a 3d printer. 




# Parts list

|Part           | Model                                          | Link         | ~Price       | Notes                                          |                                     
| ------------- | ---------------------------------------------- |--------------|--------------|------------------------------------------------|
| **Lickport**  |                                                |              |              |                                                |
| Lickport      | Custom printed                                 | [repo link](https://github.com/SaleemLab/MatrixRigs/tree/main/3DPrinting/Lickport)  |n/a           |Printed in 2 parts, bottom piece and mid/top piece  |
| IR Sensor x 2  | OPL550                                         | [DigiKey Link](https://www.digikey.co.uk/product-detail/en/tt-electronics-optek-technology/OPL550/365-1115-ND/498718) | £1.30 each |Other sensors could work, as long as they have a logical voltage output                 |
| IR LED x 2    | EMITTER IR 940NM 65MA 1206] | [DigiKey Link](https://www.digikey.co.uk/product-detail/en/everlight-electronics-co-ltd/IR26-21C-L110-TR8/1080-1357-1-ND/2676091?WT.srch=1&mkwid=sNI8BgcTk&pcrid=153586193741&pkw=_cat%3Adigikey.co.uk&pmt=b&pdv=c) | £0.37 each | Other IR emitters could work as light wavelength is compatible with sensor |
| 10-way Ribbon cable | any | [RS link](https://uk.rs-online.com/web/p/ribbon-cable/2140677) | £30/25m |  |
| 5-way pin header x 2| any | [RS link](https://uk.rs-online.com/web/p/pcb-headers/0467576)     | £ 0.30 each | |
| **Reward Delivery**|                                                |              |              |                                                
| Solenoid Valve x 2| NResearch 225P011-21 2-Way NC Pinch Valve 12VDC|            |£60each    | Gary Stevens: nresearchuk@btinternet.com           |                                        
| Valve Driver x 2 | CDS‐V01 (CoolDriveSolo Universal Valve Driver) |            |£16each   | Gary Stevens: nresearchuk@btinternet.com           |
| Silicone Tubing 1.6mm ID | Saint Gobain | [RS link](https://uk.rs-online.com/web/p/hose-pipe-flexible-tubes/4194373) | £33/15m |   |              
| Silicone Tubing 0.8mm ID | Saint Gobain | [RS link](https://uk.rs-online.com/web/p/hose-pipe-flexible-tubes/3139454) | £36/15m |   |             
| Jam jars x 2      | any big enough to fit valves     |      |    | Surround with acoustic foam, cut holes in lids for tubing |    |
| Reward Reservoir | Custom printed                              | [repo link](https://github.com/SaleemLab/MatrixRigs/tree/main/3DPrinting/Lickport)   | n/a         | We attach to our shelving with velcro |
| Tubing Luers  | Cole & Parmer, testing others                  |    [Amazon link1](https://www.amazon.co.uk/Syringe-Adapter-Clear-Male-Luer-Connector-Kit-Coupler/dp/B0BMDVDT1T/ref=pd_bxgy_sccl_1/262-2142572-9193923?pd_rd_w=ZfrSS&content-id=amzn1.sym.79b812bf-5c8b-4c0c-851c-784423adaff5&pf_rd_p=79b812bf-5c8b-4c0c-851c-784423adaff5&pf_rd_r=P94D5RAB15A8XTFAN718&pd_rd_wg=RIzwz&pd_rd_r=0e224c22-ee0a-4599-9c29-688f64975f98&pd_rd_i=B0BMDVDT1T&psc=1) [Amazon link2](https://www.amazon.co.uk/Syringe-Adapter-Clear-Female-Connector-Kit-Coupler/dp/B0BM9QPS3M/ref=sr_1_5?crid=1R4CQFASOP37&keywords=luer+1%2F16+male+and+female+adapter&qid=1676466491&sprefix=luer+1%2F16+male+and+femal+adapter%2Caps%2C68&sr=8-5)          |  ?          |  Need 1.6mm-1.6mm ID and 1.6mm-0.8mm ID  | 
| 50ml Syringes x 2 | any  | n/a | n/a | 
| **Circuit and microcontroller**|                                                |              |              |                                                
| 12V power supply    | any | [RS link](https://uk.rs-online.com/web/p/ac-dc-adapters/7023259) | £14 | We use 4-pin DIN connectors (only using 2 pins for power/gnd) instead of the standard connector options: [RS - male]( https://uk.rs-online.com/web/p/products/5336742/) / [RS - female](https://uk.rs-online.com/web/p/products/5332706/) 
| Breadboard | any  | n/a | n/a | 
| Jumper Cables | any  | n/a | n/a | 
| 560 &Omega; resistors | any | n/a | n/a |
| Microcontroller | Arduino Nano Every | [ThePiHut link](https://thepihut.com/products/arduino-nano-every-with-headers?variant=32106484629566&currency=GBP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gclid=Cj0KCQiA6LyfBhC3ARIsAG4gkF89qNj2vo80kTpjZXFoWHwUzJ4VPZQzHi8FT-0X8iULlXDuwSWRJq8aAufbEALw_wcB) | £14.50 | Any microncontroller that can perform [external interrupts](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/) should work using our code logic.


## Arduino input and output mapping
Wheel - D18 D19 on nano every for tracking both forward and backward rotation 
Lickport IR detection - D2 for left and D3 for right 
Solenoid - D11 for left tube and D12 for right tube


## Lickport maintenance
Cleaning: flush tubing at least twice per week - warm soapy water followed by distilled water.
Tubing and connectors can also be left to soak in warm soapy water.
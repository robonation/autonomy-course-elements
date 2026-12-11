# Underwater Magnetically Activated Light Build Guide

### Overview

The Underwater Magnetically-Activated Light is a test unit with the same magnetometer and LEDs as the Pipeline Sensor Lights used in RoboSub 2026 and RobotX 2026.

This is presented as a standalone unit that teams can build to practice and train their systems. This unit is battery powered, whereas the competition unit is powered from shore.

This unit does not have to be duplicated exactly. The components that should be the same are the magnetometer and the LED ring.

<figure><img src="../.gitbook/assets/image (31).png" alt="" width="375"><figcaption><p>Modeled Competition Unit (Node)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (32).png" alt=""><figcaption><p>Fully Assembled Test Unit</p></figcaption></figure>

#### Key specs:

* Magnetometer
  * Adjustable distance from outside of the top cover: 0.2" (5mm) to 0.5" (13mm)
  * Centrally located, inside the LED Ring
* LED Ring
  * 16 WS2812B LEDs
  * Full brightness
  * RED or GREEN

#### Triggering Conditions

* TDB mT
* Magnet held at magnetometer for 0.5 seconds

#### Source Code

GitHub repository: [Underwater-Magnetically-Activated-Light](https://github.com/robonation/Underwater-Magnetically-Activated-Light)

#### Parts List

<table><thead><tr><th width="213">Description</th><th width="110">Qty</th><th>Vendor Link</th></tr></thead><tbody><tr><td>Enclosure, ABS Plastic Electrical Box 4.9 x 4.9 x 3 inch(125 * 125 * 75mm) See note regarding seal and testing</td><td>1</td><td><a href="https://www.amazon.com/dp/B0BR52TF9M">Amazon.com</a></td></tr><tr><td>16-LED Ring, RGB WS2812</td><td>1</td><td>Pack of 1 - <a href="https://www.amazon.com/DIYmall-WS2812-WS2812B-Integrated-Drivers/dp/B0C7CD61WZ">Amazon.com</a><br>Pack of 5 - <a href="https://www.amazon.com/DIYmall-WS2812B-Integrated-Individually-Addressable/dp/B0B2D5QXG5">Amazon.com</a></td></tr><tr><td>Magnetometer, Adafruit TLV493D Triple-Axis Magnetometer, Part number 4366</td><td>1</td><td><a href="https://www.adafruit.com/product/4366">Adafruit</a><br><a href="https://www.amazon.com/dp/B0F7H2NSVK">Amazon.com</a><br><a href="https://www.digikey.com/en/products/detail/adafruit-industries-llc/4366/10481837">DigiKey</a></td></tr><tr><td>Microcontroller/Adapter, AITRIP 2 Sets ESP32-C3 MINI Development Board</td><td>1</td><td><a href="https://www.amazon.com/dp/B0DCZGQMPL">Amazon.com</a></td></tr><tr><td>Thermistor, NTC Thermistor 10k Bead with wires</td><td>1</td><td><a href="https://www.digikey.com/en/products/detail/vishay-ametherm/PANE103395/6237006">DigiKey</a></td></tr><tr><td>Power Bank, DFRobot, DFR0969 Two x 18650 battery holder power bank</td><td>1</td><td><a href="https://www.digikey.com/en/products/detail/dfrobot/DFR0969/18069244?">DigiKey</a></td></tr><tr><td>18650 3.7V Lithium Battery</td><td>2</td><td>Self source</td></tr><tr><td>Capacitor, 1000uF 16V 10x17mm Electrolytic Capacitor</td><td>1</td><td>15-pack <a href="https://www.amazon.com/dp/B0CMQBD1C3">Amazon.com</a><br><a href="https://www.digikey.com/en/products/filter/aluminum-electrolytic-capacitors/58?s=N4IgjCBcpgbFoDGUBmBDANgZwKYBoQB7KAbRAGYBOAJnOoAYQBdAgBwBcoQBldgJwCWAOwDmIAL4FYlBCGSR02fEVIgALGDAAOSgHZmbTpB79hYySAZqZ0Oaky4CxSGTD13AAgCtAMQMgOLgBVIQF2AHkUAFkcNCwAVz4cCQIGXRskeyUnVTgPADV-QOMQsMiYuMTk8QtqXPd6eJ8POHyPAFEMHER%2BQgwAT3YBRA8AYTRWNEQwwj5mcSA">DigiKey search</a></td></tr><tr><td>Resistor, 10KΩ ¼ Watt</td><td>1</td><td>Self source</td></tr><tr><td>Resistor, 470Ω ¼ Watt</td><td>1</td><td>Self source</td></tr><tr><td>Component Mounting Plate, 2.5 mm (0.09") thick X 108 mm X 115 mm Acrylic sheet</td><td>1</td><td><a href="https://robonation.box.com/s/fg0y689bzp8ray9rp0da4gd1w5w96nn4">PDF Mechanical Drawing</a><br><a href="https://robonation.box.com/s/jgdhhn6te9vgo0u9a0ie1fci8y7bt18t">STEP File</a></td></tr><tr><td>3D Printed Base Plate (ESP32-Sensor Mount Support Base)</td><td>1</td><td><a href="https://robonation.box.com/s/yio9oo0o220zbbxuz4tkoa2002nbt10z">STEP File</a></td></tr><tr><td>3D Printed Sensor/LED Mounting Plate Adjustment Standoff</td><td>4</td><td><a href="https://robonation.box.com/s/5o239bgr3geznowuaw0umzpi3trg1kik">STEP File</a></td></tr><tr><td>3D Printed Sensor/LED Mounting Plate</td><td>1</td><td><a href="https://robonation.box.com/s/hdonsq5sjw5aetlonih1egxxy9b53bun">STEP File</a></td></tr><tr><td>LED Supply Wiring Harness (male connector)<br>BTF-LIGHTING JST SM 3 Pin Connectors for WS2812B</td><td>1</td><td>20 Pair Pack <a href="https://www.amazon.com/dp/B01DC0KIT2">Amazon.com</a><br>Contains male and female connectors</td></tr><tr><td>LED Driver Wiring Harness (female connector)<br>BTF-LIGHTING JST SM 3 Pin Connectors for WS2812B</td><td>1</td><td>Use above link</td></tr><tr><td>Thermistor Wiring Harness</td><td>1</td><td>Uses 10K resistor (self source) and female Dupont connector terminals<br>See photo in this guide</td></tr><tr><td>ESP32 Power/Ground Jumpers, Dupont Female-Female jumper wires 2 (PWR/GND) x 20 cm long. Can substitute with other wires</td><td>1</td><td>Reference 240 pcs set <a href="https://www.amazon.com/REXQualis-Rainbow-Breadboard-Compatible-Projects/dp/B0F8VDMHRT">Amazon.com</a><br>Check DigiKey, Mouser, Adafruit, etc.</td></tr><tr><td>Magnetometer Jumpers, Dupont Female-Female jumper wires 4 (PWR/GND/SDA/SCL) x 10 cm long. Can substitute with other wires</td><td>1</td><td>Use above link</td></tr><tr><td>M3 x 8mm Long Pan Head Machine Screw</td><td>4</td><td>Comes with DFRobot power bank</td></tr><tr><td>M3 x 12 mm Long Flat Head Machine Screw, steel or stainless steel</td><td>4</td><td>Reference <a href="https://www.amazon.com/uxcell-M3x12mm-Machine-Stainless-Fasteners/dp/B07WJKPCZY">Amazon.com</a><br>May be available at local hardware stores in smaller quantities</td></tr><tr><td>M2 x 5 mm Long Nylon Pan Head Machine Screw</td><td>2</td><td>Reference <a href="https://www.amazon.com/MECCANIXITY-Phillips-Assortment-Fasteners-Assembly/dp/B0FMF1V7WJ">Amazon.com</a><br>May be available at local hardware stores in smaller quantities</td></tr><tr><td>M2 Nylon Hex Nut</td><td>2</td><td>Comes with kit linked above<br>May be available at local hardware stores in smaller quantities</td></tr><tr><td>M3 Nylon Insert Locking Hex Nut, steel or stainless steel</td><td>4</td><td>Assorted kit <a href="https://www.amazon.com/BNUOK-206PCS-Locknuts-Assortment-Stainless/dp/B0F62DG4DV">Amazon.com</a><br>May be available at local hardware stores in smaller quantities</td></tr><tr><td>Male pin headers, 1-position. Standard 2.54mm pitch type compatible with Dupont headers</td><td>7</td><td>Reference <a href="https://www.amazon.com/Breadboard-20x40-pin-55x40-pin-Compatible-Projects/dp/B0FDBK8YTY">Amazon.com</a><br>Wires may be soldered directly LED ring instead of using header pins on ring and Dupont terminals on wires</td></tr></tbody></table>

Parts Notes:

The following parts may be substituted:

1. The **enclosure** listed is IP67 and was tested at 10 psig for 4 hours.
2. The **microcontroller** was chosen for size and convenience connecting the wires.
3. The **thermistor** is optional. The thermistor is used to measure the internal air temperature and the LEDs are powered off at a set threshold in code.
4. The **capacitor** can be substituted for other physical sizes and ratings; 470uF to 1000uF is recommended.
5. The **3D printed parts** may be redesigned or eliminated completely. The LED ring and magnetometer can be taped to the enclosure cover.
6. The **power bank** was leftover from another project and is well suited, but may be easily substituted.
7. All **wiring harnesses** may be substituted. The LED power and driver wiring harnesses are standard LED connector pigtails

#### 3D Printed Part Files

<img src="../.gitbook/assets/file.excalidraw (35).svg" alt="Base Plate (ESP32-Sensor Mount Support Base)" class="gitbook-drawing">

&#x20;

<img src="../.gitbook/assets/file.excalidraw (36).svg" alt="" class="gitbook-drawing">

&#x20;

<img src="../.gitbook/assets/file.excalidraw (37).svg" alt="" class="gitbook-drawing">

#### Fabricated Parts

<img src="../.gitbook/assets/file.excalidraw (38).svg" alt="" class="gitbook-drawing">

#### Enclosure - Additional Information

<figure><img src="../.gitbook/assets/IMG_2886.JPG" alt="" width="375"><figcaption></figcaption></figure>

Various enclosures were tested. Only the enclosures with silicone seals will seal against water pressure. Enclosures with black foam seals leak at low pressures. The enclosure referenced in the parts list was tested at 10 psi (equivalent of 23 feet in freshwater) for 2 hours. Longer period tests were performed at lower pressures.

#### ESP32

<figure><img src="../.gitbook/assets/ESP32-C3 Super Mini Pinout (Assembled Top).jpg" alt=""><figcaption></figcaption></figure>

#### System Schematic

Note: SDA and SCL on the ESP32 were not used for the magnetometer due to a library conflict. The magnetometer's SDA and SCL pins are connected to GPIO6 and GPIO7 respectively and configured in the source code.

<figure><img src="../.gitbook/assets/Magnetically-Activated-Light-Schematic-v3.png" alt=""><figcaption></figcaption></figure>

#### Construction

Solder pin headers as shown

<img src="../.gitbook/assets/file.excalidraw (39).svg" alt="" class="gitbook-drawing">

<figure><img src="../.gitbook/assets/Thermistor-Wiring.png" alt="" width="457"><figcaption><p>Thermistor Schematic</p></figcaption></figure>

<figure><img src="../.gitbook/assets/IMG_2905.JPG" alt=""><figcaption><p>Assembled Thermistor</p></figcaption></figure>

<img src="../.gitbook/assets/file.excalidraw (40).svg" alt="LED Supply Wiring Harness" class="gitbook-drawing">

&#x20;

<img src="../.gitbook/assets/file.excalidraw (41).svg" alt="LED Driver Wiring Harnes" class="gitbook-drawing">

<figure><img src="../.gitbook/assets/IMG_2908.JPG" alt=""><figcaption><p>Magnetometer Jumpers</p></figcaption></figure>

<figure><img src="../.gitbook/assets/IMG_2909.JPG" alt=""><figcaption><p>ESP32 Power/Ground Jumpers</p></figcaption></figure>

<img src="../.gitbook/assets/file.excalidraw (42).svg" alt="ESP32 Installed on Base" class="gitbook-drawing">

Solder two sets of male pin headers to the 5V rail of the power bank.\
The photo shows three sets. Add more sets as needed for additional power connections.

<figure><img src="../.gitbook/assets/IMG_2924.JPG" alt="" width="563"><figcaption><p>Power Bank</p></figcaption></figure>

Remove the power bank's base plate if it was pre-installed.

Mount power bank on outside of the short flange of the base plate with screws supplied with the power bank.

Mount the magnetometer board to the sensor/LED mounting plate using two M2 x 5 nylon pan head machine screws and hex nuts.

Set the LED ring on the sensor/LED mounting plate. Use hot glue to anchor the LED to the mounting plate. Hot glue can be applied on the bottom side in the holes around the pin headers.

<figure><img src="../.gitbook/assets/LED Ring - Sensor.JPG" alt=""><figcaption></figcaption></figure>

Mount the electronics assembly to the base plate using four M3 x 12mm flat head machine screws and nylon insert lock nuts.\
\
Use hot glue to anchor any Dupont connectors that feel loose.

<figure><img src="../.gitbook/assets/System Wiring.JPG" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Electronic Stack.JPG" alt=""><figcaption><p>Assembled Electronics Stack</p></figcaption></figure>

#### Testing

A 10mm x 3mm thick neodymium magnet will trigger a 1.5mT threshold at 23mm from the face. An 18mm x 3mm thick neodymium magnet will trigger a 1.5mT threshold at 39mm from the face. Magnet orientation (face vs edges) of course matters.\
You will need to experiment and choose the magnet.

---
description: >-
  A waterproof electronics enclosure with an LED ring and a magnetic field
  sensor.
---

# Light Node with Magnetometer Build Guide

The light nodes consist of a clear-cover waterproof enclosure with a magnetometer and an RGB LED Ring. The components listed in the table are the components that will be used on the competition system, but they will be configured on a custom PCB ([PCB can be found here](https://oshpark.com/shared_projects/ppDrSQNF)) if you would like to have them manufactured with the BOM in [GitHub](https://github.com/robonation/Underwater-Magnetically-Activated-Light/blob/c0ce1b23784e9a4497a19054850d8421620918b9/BOM.md) or as a [Digikey List](https://www.digikey.com/en/mylists/list/DV9FJEQ5HM)). &#x20;

The WetLink Penetrators are not required for testing a single light node provided you are able to power the system internally. They will be installed on the competition light nodes for power.&#x20;

### Parts List

<table><thead><tr><th>Item</th><th width="82.60003662109375">Qty</th><th>Link</th></tr></thead><tbody><tr><td>Adafruit 16 RGB LED Ring</td><td>1</td><td><a href="https://www.adafruit.com/product/1463">Adafruit</a></td></tr><tr><td>Adafruit Magnetometer (Breakout of same component used on custom PCB)</td><td>1</td><td><a href="https://www.adafruit.com/product/4488?gad_source=1&#x26;gad_campaignid=21079227318&#x26;gbraid=0AAAAADx9JvTsCUlxs6Y-vesZhOHt0Npfd&#x26;gclid=CjwKCAjw8arQBhB9EiwAfIKdQmHoC8M_D6tyDaVDJjP4-v11OYH1tpL-fKJ3lzmLdVxIMZBPkBaJrBoCsVYQAvD_BwE">Adafruit</a></td></tr><tr><td>Polycase ML-22F*1508 Enclosure</td><td>1</td><td><a href="https://www.polycase.com/ml-22f#ML-22F*1508">Polycase</a></td></tr><tr><td>Blue Robotics WetLink Penetrator</td><td>2</td><td><a href="https://bluerobotics.com/store/cables-connectors/penetrators/wlp-vp/">Blue Robotics</a></td></tr><tr><td>Microcontroller (ESP32 used)</td><td>1</td><td><a href="https://www.sparkfun.com/esp32-c3-mini-development-board.html">Example microcontroller</a></td></tr><tr><td>Cat 6 Ethernet Cable (for power and RS485)</td><td>1</td><td></td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

NOTE: Example of Light Nodes connected and mounted on a pipeline.

#### Key specs:&#x20;

* Magnetometer
  * 0.2in from the outside of the top cover
  * Centrally located, inside the LED Ring
* LED Ring
  * 16 WS2812B LEDs
  * Full brightness

#### Triggering Conditions

* 1.5 mT
* Magnet held at magnetometer for 2 seconds

#### Example Code

Example code hosted in [GitHub](https://github.com/robonation/Underwater-Magnetically-Activated-Light).&#x20;


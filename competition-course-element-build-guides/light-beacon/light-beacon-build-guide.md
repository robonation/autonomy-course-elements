---
description: >-
  A 3" diameter cylinder with RGB LEDs mounted on the outside (side-facing) and
  inside (reflected upwards off a cone). A 10" diameter corrugated plastic disc
  sits on top to act as a sun shield.
---

# Light Beacon Build Guide

## Parts List

<table><thead><tr><th width="371.199951171875">Item</th><th width="59.39990234375">QTY</th><th width="306.5997314453125">Link</th></tr></thead><tbody><tr><td>2m IP67 LED Strip (144LED/m)</td><td>1</td><td><a href="https://ledlights.io/products/1-5m-144leds-m-ws2812b-ws2813-ws2815-led-strips-5050rgb-programmable-colored-running-flowing-led-strip-lights-led-ribbon-dc5-12v?variant=50217894969601">2m IP67 RGB LED Strip</a><br>NOTE: Strip to be used has WS2815 LEDs, but WS2812s would also work. </td></tr><tr><td>3in PVC Pipe - 5.25in Long</td><td>1</td><td><a href="https://www.lowes.com/pd/Charlotte-Pipe-3-in-x-10-ft-Sch-40-Cellcore-PVC-DWV-Pipe/3133045?user=shopping&#x26;feed=yes-_-0?store=447&#x26;cm_mmc=shp-_-b-_-prd-_-plb-_-ggl-_-LIA_PLB_000_PRO-_-3133045-_-local-_-21001995345-_-&#x26;gclsrc=aw.ds&#x26;gad_source=1&#x26;gad_campaignid=21001995345&#x26;gbraid=0AAAAAD2B2W-zMrInyJrYj10_d3xZm56I5&#x26;gclid=Cj0KCQjwzY7VBhDwARIsAFtPvBR4z4KtmDAfy3PYk8V9tr2_2FSsIo3ev-kGsZObQNz7KPzozNK2L48aAlbbEALw_wcB">3in PVC Pipe (OD 3.5in)</a></td></tr><tr><td>3in PVC Flange</td><td>1</td><td><a href="https://flexpvc.com/cart/agora.cgi?p_id=1005-030W&#x26;name=1005-030W%20Square%20Mounting%20Flange%20Slip%20Socket%20(female)%203%20Sch%2040%20pipe&#x26;xm=on&#x26;ppinc=detail&#x26;utm_source=google&#x26;utm_medium=cpc&#x26;gad_source=1&#x26;gad_campaignid=19232377577&#x26;gclid=Cj0KCQjwh4TVBhCWARIsAG0czmoYQ3cAGiYDc2g-wc7r7gNroxzKkHQ3IlwC15U9JZoS8rn7jh8h9AAaAh4KEALw_wcB">Actual product</a><br><a href="https://robonation.box.com/s/1p4s1ncikw2hhy2adz1cvi3w3237666s">File for 3D printing</a><br><a href="https://www.homedepot.com/pep/Oatey-Fast-Set-3-in-Outside-Fit-or-4-in-Inside-Fit-PVC-Open-Hub-Toilet-Flange-435032/100344482?g_store=4634&#x26;source=shoppingads&#x26;locale=en-US&#x26;fp=ggl&#x26;pla&#x26;mtc=SHOPPING-BF-CDP-GGL-D26P-026_001_PIPE_FITTING-NA-NA-NA-PMAX-NA-NA-NA-NA-NBR-NA-NA-NEW-_PMAXTEST&#x26;cm_mmc=SHOPPING-BF-CDP-GGL-D26P-026_001_PIPE_FITTING-NA-NA-NA-PMAX-NA-NA-NA-NA-NBR-NA-NA-NEW-_PMAXTEST-17697557984--&#x26;gclsrc=aw.ds&#x26;gad_source=1&#x26;gad_campaignid=17687574624&#x26;gbraid=0AAAAADq61UdhwvVrqSkQez6tqY6QviWbl&#x26;gclid=Cj0KCQjwzY7VBhDwARIsAFtPvBTRKBja_lwoFcOeEDhz7-LuZ47GJT0Pddf92iXAff5dBCu-LwsEcbYaAoiMEALw_wcB">Similar product available more locally</a></td></tr><tr><td>3D Printed Reflector Cone Base</td><td>1</td><td><a href="https://robonation.box.com/s/zez108jcfauqonxsd1asav1sq39cv1m7">STL File</a></td></tr><tr><td>Mirrored Vinyl</td><td>1</td><td><a href="https://a.co/d/06smCRmN">Permanent Vinyl</a><br><a href="https://robonation.box.com/s/oj25yw8mwgwncgaf8sq5agfoqo0eky24">SVG for reflective vinyl cone</a> </td></tr><tr><td>Black Corrugated Plastic Sheet (10" diameter)</td><td>1</td><td><a href="https://a.co/d/0eMBqJPF">3/16in Thick Corrugated Plastic</a></td></tr><tr><td>Cable Ties</td><td>6</td><td><a href="https://a.co/d/05Gkeqwc">Clear Cable Ties</a></td></tr><tr><td>Microcontroller</td><td>1</td><td>ESP32 or similar</td></tr><tr><td>Power</td><td>1</td><td>12V LiFePO4 used</td></tr></tbody></table>

## Overview

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption><p>Rendering of Light Beacon on top of a RoboBuoy</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption><p>Rendering of cross-sectional view of inside of the Light Beacon</p></figcaption></figure>

The light beacon will consist of a 2m RGB WS2815 LED strip with silicone sleeve (IP67) wrapped around a 3in PVC pipe (actual OD of 3.5in). It is controlled by an ESP32 and externally powered by a 12V LiFePO4 battery.

### Sun Shield

A 10" diameter corrugated plastic disc sits on top of the Light Beacon to shield the side-facing lights from the sun.&#x20;

<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Hole dimensions are intended for reference but do not need to be exact. Use 3 cable ties to secure Sun Shield to Beacon.
{% endhint %}

### Reflector Cone

The reflector cone serves to direct the internal facing LED strip upwards. It consists of two parts: the support structure and the reflective vinyl.&#x20;

The support structure is 3D printed in PCTG. It has holes for drainage and a slot for the LED cable. It is mounted between the main PVC pipe body and the PVC flange.

<figure><img src="../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

The reflective vinyl is cut from a flat sheet of mirrored permanent adhesive vinyl and adhered to the support structure.&#x20;

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (11).png" alt=""><figcaption><p>Reflective vinyl and support assembly</p></figcaption></figure>

## Assembly

### Light Strip Installation

The LED strip is a single, 2m RGB LED strip with individually addressable LEDs. The external facing LEDs wrap clockwise around the PVC pipe support. The LED strip then is routed through a hole in the side of the PVC pipe support and wrapped back on itself, wrapping counter-clockwise inside the PVC pipe. There should be roughly four wraps of the LEDs on both the inside and outside of the pipe.&#x20;

<img src="../../.gitbook/assets/file.excalidraw (28).svg" alt="" class="gitbook-drawing">

The beginning of the strip is terminated by a cable tie routed around the LED strip and through 5mm holes in the side of the PVC pipe. The middle of the strip at the direction change is also captured by a cable tie, going around both the internal and external sides of the LED strip through similar 5mm holes in the side of the PVC. The end of the strip is held in compression by a small internal screw.

{% hint style="warning" %}
Take care when handling LED strip to avoid tearing LED modules from the strip. If an LED is torn, you can fix the strip by removing that segment and soldering the strip back together.&#x20;
{% endhint %}

<img src="../../.gitbook/assets/file.excalidraw (29).svg" alt="" class="gitbook-drawing">

### Sun Shield Installation

<img src="../../.gitbook/assets/file.excalidraw (30).svg" alt="" class="gitbook-drawing">

### Full Assembly

<figure><img src="../../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

### Example Code

Example code for running the Light Beacon, changing color, blink frequency, brightness from a device connected to the ESP32 over wifi can be found in [GitHub](https://github.com/robonation/light-beacon).&#x20;

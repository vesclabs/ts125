# TS125 Demo

This is a demo of an electrified Suzuki TS125 from 1982. The VESC Labs parts in use are

* [VESC Maxim 120](https://www.vesclabs.com/product/vl-maxim-120v/)
* [VESC Dash 35B](https://www.vesclabs.com/product/vesc-dash-35b/)
* [VESC Harmony32](https://www.vesclabs.com/product/vl-harmony-32/)
* [VESC ABI Encoder](https://www.vesclabs.com/product/vl-abi-encoder/)

The [cable harness](cable_harness.pdf) shows how everything is connected and in the [code directory](code) the source code for the STM32 and ESP32 on the maxim can be found.

Other than the VESC Labs parts, the following parts are required for the build

* A 12V headlight
	- Make sure that this is an LED headlight as incandescent lamps draw too much power to heat up
* A multifunctional handlebar control switch with headlight, horn and indicator buttons.
	- At the time of writing [this one](https://www.aliexpress.us/item/3256806630046987.html) was available on ali express. It is not exactly the same as on this bike, but there are many option to chose from that work.

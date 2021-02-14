# Multiplex Alternative

If price is a concern then this is a quite cheap alternative to connect multiple Flite Sensors to a single controller.
Or you might be like me and give your kegerator space priority to beer :-)

![Multiplex](multiplex.jpg "Early version using M5StickC")

## Required

* 1x [M5 Atom Lite](https://m5stack.com/products/atom-lite-esp32-development-kit)
* 1x [PaHUB I2C Hub](https://m5stack.com/products/pahub-unit)
* 1x [Flite Sensor](https://www.flitesense.com/product-page/flite-sensor)
* 1x Custom Cable GX16-4 to PH2-4P
* 1x USB-C cable (for power)

## Optional

* 1-5x Additional [Flite Sensor(s)](https://www.flitesense.com/product-page/flite-sensor)
* 1-5x [ENVII Sensor](https://m5stack.com/products/env-ii-unit) for temperature / humidity
* 1-5x Custom Cable GX16-4 to PH2-4P

## Steps

* Gather/build all required pieces
* Using the custom cable(s) plug each sensor into the hub
  * the order is not important, it’s plug and play
* Connect the Atom controller to the hub
* Build and install software on controller
* Configure the unit

## Pros

* It's quite cheaper to have a single controller than one per Flite Sensor
* You only need a single cable (USB power) going into your kegerator

## Cons

* There is no display on the Atom. This is meant to be used with an external display solution.
  * You could use a M5StickC for a small screen. YMMV.
* The Atom enclosure and (even less) the PaHUB are **not** splash proof. Liquids, including beer, does not mix well with electronics.
* The mobile (iOS/Android) apps works thru the cloud. Only the original controllers software support this feature.

## Notes

* You can start with a [direct (no hub) connection](HeadlessAlt) and add a hub when you get more sensors. Buying the hub is about the same price as a new Atom and does not requires additional USB cables for power.
* The hub has a maximum of 6 devices. Hubs can be daisy chained but that would require additional code and testing.
* This would work with an M5StickC too - that's how I [started](History)...
* You can use a hub with a single Flite Sensor too. It would not show multiplexing working, but you would be ready for more.

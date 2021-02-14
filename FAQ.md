# Frequently Asked Questions

## Can I use this to only monitor my kegerator's temperature ?

Yes. In fact that was my original, pre-flite, goal!

You can use a controller, like the [M5 Atom Lite](https://m5stack.com/products/atom-lite-esp32-development-kit), and connect the [ENVII Sensor](https://m5stack.com/products/env-ii-unit) directly to it. Power it, install the software and you're ready to go!

This can be cheaper than many bluetooth temperature sensors (at least the few I bought) where you have to frequently replace (or recharge) batteries.

```shell
$ curl http://kegerator.local./get?channel=0
{"temperature": "20.8", "temperatureUnits": "DegC", "humidity": "20.6", "humidityUnits": "%", "pressure": "102.1", "pressureUnits": "hPa" }
```

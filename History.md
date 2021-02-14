
# History

My kegerator has space for 5 kegs - at least since I moved the CO2 tank outside. I usually have 4 kegs on tap while another keg can condition/carbonate. I have an old iPad set up as a display. Anyone could see what's available - but not how much was left.

![Kegerator](kegerator.jpg "My Kegerator")

My setup has quite a tight fit - in every dimensions. I can **not** fit 5 scales, like [Plaato Kegs](https://plaato.io/products/plaato-keg), together on the floor. I also have vertical limits. I could rearrange things... but I feel I would lose more than I gain. IOW knowing how much was left inside my kegs was not worth any compromise I could think of.

Note: I know the exact dimensions as I do use one Plaato Keg unit for my external CO2 tank. You can see the CO2 tubing on the right of the picture.

## Summer 2020

On the summer of 2020 UncleD [posted](https://www.homebrewtalk.com/threads/arduino-keg-sensor-for-level-temperature-and-pressure-with-display.681549/) on HomeBrewTalk something that _really_ caught my eyes. His solution to this problem seemed to be _compatible_ with my setup. I immediately applied for the beta...

## Fall 2020

I got my first unit. While it was not a perfect fit with my setup, it was really close. Basically I had no good place to install the (5) controllers it required. I also had no wish to drill additional holes in my kegerator.

Thankfully UncleD shared a lot of information about the design of both his sensor and controller units.

### Looking for solutions

If you look at the [REST API](https://www.flitesense.com/rest-api) you can see UncleD gave thoughts for a single controller with multiple flite sensors but, as of today (2020-01-31), this is not something available commercially.

That's quite logic as multiple sensors can be accessed thru an I2C bus. Now in this cases all sensors share the same addresses, so you can't just chain them mechanically on the same bus.

I have worked with the [M5StickC](https://m5stack.com/products/stick-c) in the past (for a tiltbridge-like project). It's small, cheap and powerful controller. Having a few extra pieces left I started to code my own controller. My original plan was much simpler: I wanted to know, remotely, the temperature inside my kegerator, without continuously changing batteries on wireless bluetooth sensors.

How hard can it be to add flite sensors to that project ?

### My Ideal Solution

I started to think what would be an ideal solution for my setup... YMMV.

* Fit everything inside the kegerator (not as easy as it sound)
* Display all the data on my existing, large screen iPad
* Avoid additional holes to drill in my kegerator

That means 5 [Flite Sensor(s)](https://www.flitesense.com/product-page/flite-sensor) and one [ENVII Sensor](https://m5stack.com/products/env-ii-unit) would cover my requirements.

You can chain several I2C devices, using a single controller, with an I2C hub. The key is to have a _smart_ (multiplex) hub that will allow the same address (same one is being used by all flite sensor) to share the I2C bus without conflicts.

Then a single, flat USB cable going outside the kegerator would provide the power - and, by being flat, would not require any new hole.

So in theory that would work...

## Winter 2021

I ordered parts and, with COVID-19, that took a lot longer than usual. While _waiting_ for them I started to code with the stuff I had on hands.

The [PaHUB I2C Hub](https://m5stack.com/products/pahub-unit) has the know-how to multiplex the bus. IOW, with some extra (switching) code, you can attach the same sensor (address) multiple times on the same bus.

By coincidence it turns out it has six ports which is perfect for my temperature sensor and up to 5 flite sensors.

Multiplexing seemed to work well in theory. Here you can see my original (beta) flite sensor and a ENVII sensor. They did not share the same address but they both worked on the hub, each one only visible when the right channel was selected.

![Hub Single Flite](hub-single-flite.jpg "Single Flite and ENVII sensors")

I ordered a second flite unit to confirm it worked as expected... and it did! On the first try (not even a code update) just by plugging the sensor (kind of plug-in-play code).

![Multiplex](multiplex.jpg "Two Flite and ENVII sensors (not all visible)")

# Notes

Since I started this project there has been a few things happening...

![Headless](headless.jpg "Flite headless and M5Atom Lite controllers")

## Flite Headless Controller

That's a very nice addition and it would have solved part of my problem but

* it would require having an USB charging hub inside the kegerator. I already have and need one outside to power the iPad and Plaato/CO2 unit.
* I am limited in available height but with a 90&deg; angle USB connector I think it could fit/work (untested). Definitively worht considering before taking the DIY plunge.

## New M5 controllers

### M5Atom Lite

There's a new, largely compatible, screen-less, version of the M5StickC controller I used. It's much smaller, cheaper (even adding the cost of an USB cable) and the lack of screen is not an issue (for me) since it's meant to reside inside my kegerator. I deciced to switch to this new model.

### M5StickC Plus

There's also a new updated [M5StickC Plus](https://m5stack.com/collections/m5-core/products/m5stickc-plus-esp32-pico-mini-iot-development-kit). It has a larger screen but is a bit costlier and does not come with it's own (even if short) USB cable. In my mind it just makes the Atom Lite an even better solution for this project.

![m5 diff](m5stick-compare.jpg "Screen size difference")

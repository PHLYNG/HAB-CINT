# Materials

The goal, from a budget standpoint, is to keep this project between $100-$200. For CTU students, these materials will be provided to you by the Engineering Lab.

For other users, what you end up spending will rely heavily on several different factors. For example: do you have some materials on hand already? Do you develop a design that doesn't require something on the list provided here?

Another thing to consider is that in many cases, making a single purchase of a certain item will ensure that you have enough material for several flights. For example, most sensors are rarely sold as individual units and more typically come in packs of 2 or 5. The power bank that is listed below is relatively more expensive than AA batteries, however that particular model flew successfully in 5 different flights before it landed in water in its final flight.

With that said, let's take a look at the core sensor package for your HAB payload.

## Sensor Package

The sensor package for this payload are basic but they are, either altogether or some combination of, the foundation of any complex payload project you might create later on.

1. [Real Time Clock - DS3231](https://a.co/d/0bGsMs1b)
2. [Temperature and Pressure - MS5611](https://a.co/d/01ImdkOY)
3. [Inertial Measurement Unit - GY-521](https://a.co/d/0gLBPZdt)

If all you fly in your payload is this sensor package, you will still learn a lot.

The Real Time Clock (RTC) and MS5611 both are a means of correlating scientific data your payload might be collecting. For example, x seconds into the flight, y data was collected. Alternatively you could say at x altitude (determined by converting pressure readings), y data was collected.

The Inertial Measurement Unit (IMU) can tell you how your payload is oriented throughout the flight. That could be important if you have a sensor that requires an orientation that is perpendicular to the Earth's surface as the payload is rising.

The graphic below visualizes IMU data in two different ways. The left hand side shows the orientation of the payload in 3D space, while the left hand side shows where the payload is in terms of altitude relative to the flight time.

![img alt](https://github.com/PHLYNG/CTU-AE-150/blob/f84b2b25b0527a2344d09eb8b14be9175b818866/images/Screenshot%202026-10-23%20145406.png)

## Bill of Materials (BOM)

Here is a BOM for some of the key items you will need for this project. Keep in mind that this is not an exhaustive list, for it assumes that you will have basic items like glue and duct tape on hand already.

| Item Name | Price |
| --- | --- |
| [ESP32](https://a.co/d/01GqkWAz) | $16.99 |
| [Real Time Clock - DS3231](https://a.co/d/0bGsMs1b) | $19.99 |
| [Temperature & Pressure Sensor](https://a.co/d/01ImdkOY) | $10.99 |
| [Inertial Measurement Unit Sensor](https://a.co/d/0gLBPZdt) | $17.99 |
| [SD Card Reader](https://a.co/d/002QuOu7) | $6.99 |
| [SD Card](https://a.co/d/02eMf2KH) | $16.99 |
| [Breadboards & Jumper Cables](https://a.co/d/00AQujeS) | $9.99 |
| [Dupont Cables (mixed lengths)](https://a.co/d/0dOwbkRx) | $13.99 |
| [Pin Headers](https://a.co/d/0dOwbkRx) | $9.99 |
| [Perf Board](https://a.co/d/0g7VTYvM) | $9.99 |
| [Foam Board](https://a.co/d/0fbnsUoj) | $16.99 |
| [Foam Padding](https://a.co/d/01xkkik8) | $14.99 |
| [Power Bank](https://www.bestbuy.com/product/energizer-max-20000mah-15w-usb-c-3-port-universal-portable-battery-charger-power-bank-w-lcd-screen-for-smartphones-accessories-black/J36C4YXKKH) | $24.99 |

Now that we've discussed the sensors and other materials that you will need for this project, let's take a closer look at the ESP32, which is the brain that will bring everything together.

Next section: [Command & Data Handling (CDH)](Microcontroller.md)

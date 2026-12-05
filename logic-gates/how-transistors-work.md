# Overview
**Reference:** [Transistors Explained - How transistors work](https://www.youtube.com/watch?v=J4oO7PT_nzQ)

There's two types of transistors:
- Bipolar Junction Transistors:
	- NPN
	- PNP
- Field Effect (this is covered in another video)
> [!todo] Write about the Field Effect transistor

Transistors are small electronic components with two main functions:
1. Switch circuits on and off
2. Amplify signals

Small low power transistors have a resin case, and can be used for electronic circuits with small currents

Higher power transistors (larger) have a partly metal case
- This is to help remove the heat generated - it'll damage the components over time otherwise.
- Usually find these metal body transistors attached to a heat sink to help remove the unwanted heat.

We're looking at the small transistors.

They'll have a part number at the back, which we can use to get the manufacturers datasheet

Each transistor is rated to handle a certain voltage of current, so it's important to check these sheets.

Transistors have 3 pins:
- Emmiter
- Base
- Collector

Generally, from the flat side, the left pin is the emmiter, the middle is the base, and the right is the collector.
> [!important] Not all transistors use this configuration. Check the maufacturers datasheet.

# Why use transistors?
We know we can:
- Hook up a battery to a lightbulb, and it will light up.
- We can install a switch that will turn it on and off by interrupting the power supply.

Problem is, we need to manually hit that switch. A transistor is literally just a switch, but controlled by electricity.

By default, it will block electricity from flowing, but if we hook the base of the transistor to a battery, electricity will start flowing again.

# How transistors work internally
> [!note] NPN vs PNP - need to look at the chemistry in them, and also what the difference is

> [!note] Also worth adding notes on the amplification process / deamplification as well - making the signal weaker I mean.
<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Simple 2 to 1 Mux

## How to test

• S = 0 (Y follows I0, ignoring I1):
	• I0 = 0, I1 = 0 → Y = 0
	• I0 = 0, I1 = 1 → Y = 0
	• I0 = 1, I1 = 0 → Y = 1
	• I0 = 1, I1 = 1 → Y = 1
• S = 1 (Y follows I1, ignoring I0):
	• I0 = 0, I1 = 0 → Y = 0
	• I0 = 0, I1 = 1 → Y = 1
	• I0 = 1, I1 = 0 → Y = 1
	• I0 = 1, I1 = 1 → Y = 1

## External hardware

Led

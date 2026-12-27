# TRANSIT

TRANSIT estimates how much of an X-ray beam passes through a CT sample. Give its shape, size and material, and the page tells you whether the X-rays get through and shows the shadow on the detector.

**Open TRANSIT: https://shozohiramoto.github.io/TRANSIT/**

> **For reference only.** The estimate does not guarantee that a sample can be measured or reconstructed.

## How to use it

Open the page in a browser on a computer or a phone. There is nothing to install.

Answer three questions:

1. **What shape is it, seen from above?** Round, square, flat, or in a tube.
2. **How big is it?** Give the size in mm, or choose a tube.
3. **What is it made of?** Choose a material.

The answer appears at once, with a picture of the shadow. If the sample is too dark, a button suggests a size or an energy to try.

- **Passes well**: more than 10 % of the X-rays get through at every angle.
- **Partly dark**: at some angles, 10 % or less gets through.
- **Too dark**: at every angle, 10 % or less gets through somewhere in the sample.

## Draw it yourself

For any other shape, mixed materials, or graphs, press **Draw it yourself**. Your sample opens on the drawing screen, and **Simple view** takes you back.

1. Press **Rectangle** or **Ellipse** and drag on the drawing, or make a tube with **Tube…**.
2. Choose a material for each shape. If yours is not listed, open **All materials…** and press **Add…**. You can enter a chemical formula, give weight percentages, or mix materials from the list.
3. Turn the sample with the **Rotate the sample** slider. **Darkest angle** jumps to the angle where the least X-ray gets through.
4. Read the result:
   - **Shadow on the detector**: the darker it is, the less X-ray arrives there.
   - **Lowest transmission at each energy**: the lowest transmission found at any angle.
   - **Largest dark part**: the share of the field of view where transmission is 10 % or less, at the angle where that share is largest.

The **Examples** menu holds finished samples. On a phone, **⤢ Enlarge** makes the drawing larger, and **Done** goes back.

**Copy result**, on both screens, copies the result as text.

## Your sample data

- Your sample is never sent anywhere. All calculations run in your own browser.
- Your sample is gone when you close the page. To keep it, press **Save…** on the drawing screen to save a file, and load it later with **Open…**.

## What is calculated

TRANSIT treats the beam as parallel and single-energy, travelling straight through the sample, and calculates the transmission as the sample turns from 0 to 180°.

- **Included**: attenuation by photoelectric absorption and Compton scattering
- **Not included**: attenuation by elastic scattering, scattered X-rays reaching the detector, phase contrast, and detector noise
- **Sample shape**: the cross-section is taken as the same all along the rotation axis
- **Overlapping shapes**: the shape higher in the list is used
- **Energy range**: 8–30 keV

The real transmission also depends on the actual density, composition and shape of your sample.

## Files

The whole tool is one file, `index.html`. It loads no external libraries.

## Data sources

The absorption and scattering values for each element were generated with:

- [periodictable](https://github.com/python-periodictable/periodictable) (photoabsorption data by Henke et al.)
- [xraylib](https://github.com/tschoonj/xraylib) (Compton scattering cross sections)

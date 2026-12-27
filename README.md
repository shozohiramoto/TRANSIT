# TRANSIT

TRANSIT estimates how much of an X-ray beam passes through a CT sample. Draw the sample as seen from above, and the page shows the transmission at each rotation angle and the shadow on the detector.

**Open TRANSIT: https://shozohiramoto.github.io/TRANSIT/**

> **For reference only.** The estimate does not guarantee that a sample can be measured or reconstructed.

## How to use it

Open the page in a browser on a computer or a phone. There is nothing to install.

1. Choose the **X-ray energy** and the **Field of view in use**.
2. Press **Rectangle** or **Ellipse**, then drag on the drawing to add a shape. If the sample sits in a tube, make the tube with **Tube…**.
3. Choose a material for each shape. If yours is not listed, open **All materials…** and press **Add…**. You can enter a chemical formula, give weight percentages, or mix materials from the list.
4. Turn the sample with the **Rotate the sample** slider. **Darkest angle** jumps to the angle where the least X-ray gets through.
5. Read the result. **Copy result** copies it as text.

New to TRANSIT? Open one of the **Examples** first to see what a result looks like.

On a phone, press **⤢ Enlarge** to make the drawing larger, and **Done** to go back.

## Reading the result

- **Shadow on the detector**: the shadow the sample casts. The darker it is, the less X-ray arrives there.
- **Lowest transmission at each energy**: the lowest transmission found at any angle, for each energy.
- **Largest dark part**: the share of the field of view where transmission is 10 % or less, at the angle where that share is largest.

If much of the view is dark, try a thinner sample, a higher energy, or a different material or orientation, and see how the result changes.

## Your sample data

- Your sample is never sent anywhere. All calculations run in your own browser.
- Your sample is gone when you close the page. To keep it, press **Save…** to save a file, and load it later with **Open…**.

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

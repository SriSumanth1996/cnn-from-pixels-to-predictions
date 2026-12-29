# Convolutional Neural Networks — From Pixels to Predictions

**To us, it is a car. To a Convolutional Neural Network, it begins as three matrices of numbers. How does one lead to the other?**

<img width="1663" height="659" alt="Image" src="https://github.com/user-attachments/assets/d4520b8e-29c4-4673-a4da-bed04e434535" />

A photograph, 768 pixels wide and 432 pixels high. Each pixel has three colour values. That gives us **995,328 numbers**.

By the time we reach the classifier in this visualisation, we have **four**.

I built this interactive walkthrough to follow what happens in between. We’ll stay with the same photograph through all 12 stages, so you can trace each new representation back to something you’ve already seen.

## Open the visualisation

The entire lesson fits in one HTML file. Select [CNN - Let's Visualize.html](./CNN%20-%20Let%27s%20Visualize.html) in this repository, click **Download raw file**, then double-click the saved file to open it in your browser. No installation or setup is required.

Use **←** and **→** to move between stages, **Home** to restart, or select a stage directly. In *Pixels* and *Channels*, hover over the image to inspect a region.

## Start with one number

When I introduce convolution, the question I like to start with is this one.

> If a filter is 3 × 3, why are we multiplying 27 pairs of numbers? And where do all 27 products go?

Pick a small patch along the edge of the car. There are nine pixel positions in that patch. Each position has a red, a green and a blue value. The filter therefore needs nine weights for each of the three channels.

At **Step 06 · Convolution**, you can follow those multiplications individually. All three channels contribute to **one output value**.

### Try predicting the answer before you run it

The first filter is a scaled Sobel filter. It measures how much the image changes from left to right. Imagine a small greyscale patch where all three colour channels contain the same values.

| Left | Centre | Right |
|---:|---:|---:|
| 30 | 60 | 90 |
| 30 | 60 | 90 |
| 30 | 60 | 90 |

What would happen if you reversed every row? What if you changed every value to 60?

<details>
<summary><strong>Reveal the calculation</strong></summary>

For each channel, the filter in this example is approximately

$$
\frac{1}{12}
\begin{bmatrix}
-1 & 0 & 1 \\
-2 & 0 & 2 \\
-1 & 0 & 1
\end{bmatrix}
$$

The middle column contributes zero. The other two columns give us

$$
\frac{(90-30)+2(90-30)+(90-30)}{12}=20.
$$

Red, green and blue each contribute 20. The bias is zero, so the output is **60**.

| Each row of the patch | Filter response | What changed? |
|---|---:|---|
| 30, 60, 90 | +60 | The patch gets brighter towards the right. |
| 90, 60, 30 | −60 | The same change occurs in the opposite direction. |
| 60, 60, 60 | 0 | Both sides have the same intensity. |

All three patches have the same average brightness. The filter can still tell them apart.

</details>

## Follow the photograph through the network

| Steps | What you can explore | A question to keep in mind |
|---|---|---|
| **01–04** · Image, pixels, channels and tensor | Zoom into an 8 × 8 region and inspect the same location across the three colour channels. | How many values describe a single pixel? |
| **05–06** · Filter and convolution | Align a filter with the image, multiply corresponding values and add the products. | How does one filter combine three channels? |
| **07–08** · Feature maps | Follow the filter across the image, then compare smoothing, fine detail and colour sensitivity. | Which parts of the car remain visible when you change the filter? |
| **09–10** · Stacking and deeper convolution | Stack four feature maps and follow them into the next layer. | The image had three channels. Why does the next layer receive four? |
| **11–12** · Pooling and classification | Average each final map and follow the four resulting values through a feed-forward classifier. | What can the classifier still know about where a feature appeared? |

## One experiment worth trying

At **Step 08**, pick a boundary on the car and a relatively uniform patch nearby. Compare the Gaussian and Laplacian filters at both locations. Then switch to the red-sensitive filter.

The photograph has stayed exactly the same. What changed was the question the filter asked of each patch.

That distinction also explains a change you’ll see in **Step 09**. The depth of the original image is three because it has three colour channels. The depth of the next representation is four because we applied four filters. A fifth filter would give us a fifth map, even though the photograph would still be RGB.

## A note on the model

I chose illustrative weights so you can inspect the arithmetic. In a trained CNN, the network learns filter weights from examples. The final classification here demonstrates the forward calculation. It does not measure recognition accuracy on unseen images.

## Teaching and technical notes

- **Jump to a stage.** Append `#step=6` to the page URL for convolution or `#step=11` for global average pooling.
- **Source.** The HTML, CSS, JavaScript, Canvas visualisation and embedded photograph are in `CNN - Let's Visualize.html`.
- **External resources.** The page loads Inter from Google Fonts and KaTeX from jsDelivr for mathematical notation.

---

**Sri Venkata Sumanth Pisapati** · [More of my writing on machine learning and mathematical intuition](https://medium.com/@sumanthpsv)

# Digital Audio Fundamentals

Sound consists of fluctuating waves of pressure, usually in the air. A microphone turns it into a continuous audio signal {cite:p}`davis1990sound`, but a computer can only store a finite list of numbers. **Analog-to-digital conversion** makes the transition in two steps {cite:p}`smith1997dspguide`:

1. **[Sampling](./01_sampling.ipynb)** measures the signal at regular time intervals. The *sampling rate* sets the highest frequency that can be represented.
2. **[Quantization](./02_quantization.ipynb)** rounds each measurement to one of the available values. The *bit depth* sets the number of values, and therefore the dynamic range.

**Digital-to-analog conversion** performs the reverse operation for playback.

| Parameter | Determines | Common values |
| --- | --- | --- |
| Sampling rate | Frequency range (up to half the rate) {cite:p}`smith2007mdft` | 44.1 kHz (CD) {cite:p}`smith2007mdft`, 48 kHz (broadcasting studios) {cite:p}`itu646` |
| Bit depth | Dynamic range (about 6 dB per bit, for integers) {cite:p}`smith2007mdft` | 16, 24, 32 bits |
| Channels | Spatial layout | 1 (mono), 2 (stereo), 6 (5.1), 12 (7.1.4) and more |

The standard number format for sampled audio is called **PCM** (Pulse Code Modulation) {cite:p}`smith2007mdft`. Its data rate is the product of the sampling rate $f_s$, the bit depth $b$ and the number of channels $C$:

$$
\text{data rate} = f_s \cdot b \cdot C
$$

One second of stereo audio at 44.1 kHz and 16 bits takes $44100 \cdot 16 \cdot 2 = 1\,411\,200$ bits, about 176 kB. One second of 7.1.4 audio at 48 kHz and 24 bits takes $48000 \cdot 24 \cdot 12 = 13\,824\,000$ bits, about 1.7 MB.

## Integer and Floating-Point Samples

The rule of 6 dB per bit is for **integer** (fixed-point) samples. By a simple estimate, 20 bits cover the range from the threshold of hearing to the threshold of pain, which is about 120 dB. Signal processing needs extra bits: 24 bits are reasonable to work with, and 32 bits are preferable {cite:p}`smith2007mdft`.

Samples of 32 bits can also be stored in **floating point**, which works like scientific notation: a *significand* holds the significant digits and an *exponent* sets the scale. The 32 bits are divided as follows {cite:p}`smith2007mdft`:

| Part | Bits |
| --- | --- |
| Sign | 1 |
| Exponent | 8 |
| Significand | 23, plus 1 hidden bit that is not stored |

:::{attention}
"32-bit audio" can mean either format. Check whether the samples are integer or floating point.
:::

## Channel Layouts

Audio with more than one channel can be organized in three ways: channel-based, object-based and scene-based {cite:p}`itu2051`.

### Channel-Based

Each channel is associated with a specific loudspeaker. Recommendation ITU-R BS.2051 names a layout by counting the loudspeakers in the upper, middle and bottom layers. The low frequency effects (LFE) channels are counted separately {cite:p}`itu2051`:

| Common name | ITU name | Upper | Middle | Bottom | LFE | Total channels |
| --- | --- | --- | --- | --- | --- | --- |
| Stereo | 0+2+0 | 0 | 2 | 0 | 0 | 2 |
| 5.1 | 0+5+0 | 0 | 5 | 0 | 1 | 6 |
| 7.1 | 0+7+0 | 0 | 7 | 0 | 1 | 8 |
| 5.1.4 | 4+5+0 | 4 | 5 | 0 | 1 | 10 |
| 7.1.4 | 4+7+0 | 4 | 7 | 0 | 1 | 12 |
| 22.2 | 9+10+3 | 9 | 10 | 3 | 2 | 24 |

The middle layer is at the same level as the listener.

:::{attention}
The order of the channels matters when exchanging files. A WAV file can include a channel mask, which identifies the loudspeaker position of each channel {cite:p}`ebu3306`. The channels follow the order of the mask {cite:p}`wikipedia_surround`. For 5.1, this order is: front left, front right, front center, LFE, back left, back right.
:::

### Object-Based

Each audio signal is accompanied by metadata, such as its position, which can change over time. A renderer uses the metadata to play the sound in the most appropriate way for the available loudspeakers {cite:p}`itu2051`.

### Scene-Based: Ambisonics

Higher Order Ambisonics (HOA) is an example of a **scene-based** format {cite:p}`itu2051`. **Ambisonics** represents a sound scene with directional functions instead of loudspeaker signals. A decoder then computes the loudspeaker signals. The number of channels depends on the order $N$, and on whether the scene includes height {cite:p}`zotter2019ambisonics`:

$$
C_{3D} = (N + 1)^2 \hspace{1cm} C_{2D} = 2N + 1
$$

| Order $N$ | 3D (with height) | 2D (horizontal only) |
| --- | --- | --- |
| 1 | 4 | 3 |
| 2 | 9 | 5 |
| 3 | 16 | 7 |
| 7 | 64 | 15 |

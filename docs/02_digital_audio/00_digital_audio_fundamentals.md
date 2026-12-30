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

## Channels

The number of channels describes how many audio signals are stored and played together:

- **Mono**: one channel.
- **Stereo**: two channels, left and right.
- **Multichannel**: more than two channels. In an extended sense, this covers every format for spatial audio: channels for a set of loudspeakers, sound objects with their positions, or a complete sound scene {cite:p}`itu2051`.

See [Spatial Audio Formats](../08_spatial_audio/02_spatial_audio_formats.ipynb) for more on multichannel audio.

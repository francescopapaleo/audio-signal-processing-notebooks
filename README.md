# Audio Signal Processing Notebooks

An open book that explains audio signal processing with Python, plots and sound examples.

**Read it online: <https://francescopapaleo.net/audio-signal-processing-notebooks/>**

## Contents

1. Fundamentals of sound: sound waves, phase, amplitude and decibels
2. Digital audio: sampling, quantization, waveforms, levels, loudness, audio files
3. Mathematics: complex numbers, linear algebra, linear systems
4. Time analysis
5. Frequency domain: Fourier transform, filters
6. Convolution: impulse responses, sweep measurements
7. Reverberation: convolution, spring and feedback delay network reverbs
8. Spatial audio: formats, panning, Ambisonics, Wave Field Synthesis, binaural
9. Sound and music description

The table of contents is defined in `myst.yml`.

## Run the Notebooks

You need Python 3, [Git LFS](https://git-lfs.com) for the audio files, and [SoX](https://sourceforge.net/projects/sox/) for the notebook on audio files. On macOS:

```bash
brew install git-lfs sox
git lfs install
git clone https://github.com/francescopapaleo/audio-signal-processing-notebooks.git
cd audio-signal-processing-notebooks
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

If you cloned the repository before installing Git LFS, run `git lfs pull` to download the audio.

## Build the Site

The site is built with [MyST](https://mystmd.org), which needs [Node.js](https://nodejs.org) 22 or later. This is the version used to publish it:

```bash
npm install -g mystmd@1.15.0
myst start
```

If plots or images are missing in the preview, the theme cached in `_build/` is older than your MyST version. Stop the preview, delete the cached theme, and start again:

```bash
myst clean --templates --yes
myst start
```

The build publishes the outputs saved in the notebooks; it does not execute them. After changing code, run the notebook and save it before committing.

## Publishing

- `.github/workflows/notebooks.yml` runs all the notebooks. It is started by hand from the GitHub Actions page while the notebooks are under review.
- Every push to `main` builds the site and publishes it on GitHub Pages (`.github/workflows/deploy.yml`).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The state of the project and the remaining tasks are in [STATUS.md](STATUS.md).

## License

[Creative Commons Attribution-ShareAlike 4.0 International](LICENSE.md) (CC BY-SA 4.0).

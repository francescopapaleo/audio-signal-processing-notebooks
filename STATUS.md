# Repository status

Last updated: 2026-12-30.

## Review in progress

On the branch `fix/notebooks-and-mid-side`, all notebooks and audio files were put back to the original version
(commit `4da6477`). They are reviewed one at a time.

Rule: a scientific statement, formula or method is added or changed only if it is supported by scientific literature
that has been opened and read, and the source is cited on the page. Nothing is published without approval.

Earlier edits that did not follow this rule are kept, for reference only, on the local branch `archive/unverified-edits`.

The live site shows the original notebooks too, except those ticked below.

## Next steps

1. Approve the definition of intensity in `03_amplitude_power_dB` (edited locally, not committed).
2. Review `13_complex_numbers`, then continue in the order of the checklist.
3. Write the notebook on mono, stereo and mid-side from the literature, as the first page of the Spatial Audio chapter (`08_spatial_audio/01_mono_stereo_mid_side`).

## Checklist

"Does not run" was observed by executing the original notebooks. "To verify" is a possible problem that has not been
checked against the literature.

- [x] `01_sound_waves`: reviewed and published, 2026-12-30
- [x] `02_phase`: reviewed and published, 2026-12-30
- [x] `03_amplitude_power_dB`: reviewed and published, 2026-12-30; a definition of intensity is to be approved
- [x] `00_digital_audio_fundamentals`: written and published, 2026-12-30
- [x] `01_sampling`: reviewed and published, 2026-12-30
- [x] `02_quantization`: reviewed and published, 2026-12-30
- [x] `03_waveforms`: reviewed and published, 2026-12-30
- [x] `04_normalization_dc_rms`: reviewed and published, 2026-12-30
- [x] `05_loudness`: written and published, 2026-12-30
- [x] `08_spatial_audio/02_spatial_audio_formats`: written and published, 2026-12-30; shortened to an overview
- [x] `08_spatial_audio/03_amplitude_panning` and `04_binaural_audio`: content moved from the overview and published, 2026-12-30
- [x] `06_working_with_audio_files`: reviewed and published, 2026-12-30
- [ ] `13_complex_numbers`
- [ ] `14_linear_algebra_basics`: broken tutorial link
- [ ] `15_linear_and_non-linear_systems`: marked "under construction"
- [ ] `10_plot_audio`: barely started
- [ ] `11_plot_difference`: to verify, bin frequency formula
- [ ] `12_time_domain_analysis`: plots without explanations
- [ ] `16_fourier_transform`: to verify, definition of `j`
- [ ] `17_filters`: plots without explanations
- [ ] `18_convolution`
- [ ] `19_impulse_response`: title only
- [ ] `20_plot_ir_waterfall`: to verify, dB scale of magnitude spectrograms
- [ ] `21_plot_ir_zoom`: does not run (wrong audio path); the spectrogram has two time steps; `np.abs` overflows on the lowest
      32-bit integer, so the highest peak is missed
- [ ] `22_reverberation`: to verify, dB scale
- [ ] `23_convolution_reverb`: title only
- [ ] `24_spring_reverb`: to verify, dry/wet mix and trimming of the impulse response
- [ ] `25_sweep_tone_analysis`: sample rate changes from 48000 to 44100; signed by Xavier Lizarraga, permission to confirm
- [ ] `26_feedback_delay_network`: title only
- [ ] `09_sound_music_description/01_sound_music_descriptors`: definitions only
- [ ] New notebook on sound field reconstruction (Ambisonics and Wave Field Synthesis), `08_spatial_audio/05`: proposed, to be written from the literature
- [ ] New notebook on mono, stereo and mid-side, `08_spatial_audio/01_mono_stereo_mid_side`: requested, to be rewritten from the literature

## Project changes, December 2026

These changes do not affect the scientific content. They are on `main`:

- `requirements.txt`: `scipy` and `sox` added.
- License CC BY-SA 4.0 everywhere; README and contributing guide updated; repository link corrected on the home page.
- Deployment: Node 24, pinned `mystmd`, newer GitHub actions; GitHub Pages published from GitHub Actions.
- `notebooks.yml`: runs all notebooks, manual start only during the review.

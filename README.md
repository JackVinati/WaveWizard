# WaveWizard

Checks whether an audio file really has the quality it claims. A 96 kHz FLAC can be a 44.1 kHz recording that was upsampled, and a 24-bit file can be 16-bit audio padded with zeros: the file gets bigger, the sound does not get better.

[Try it on Hugging Face](https://huggingface.co/spaces/jackvinati/WaveWizard), or run it locally:

```
git clone https://github.com/JackVinati/WaveWizard.git
cd WaveWizard
pip install -r requirements.txt
python wavewizard_app.py
```

Open http://127.0.0.1:7860 and drop in some files, or type the path of a folder.

![Result for a file that says 96 kHz and 24 bit](assets/result.png)

![Its frequency spectrum, with a cliff at 21 kHz](assets/spectrum.png)

This file says 96 kHz and 24 bit. It was made from a CD-quality recording, 44.1 kHz and 16 bit, and both show.

## Reading the result

**Sample rate.** It averages the spectrum of the whole file and finds the highest frequency within 80 dB of the peak. Digital audio holds nothing above half its sample rate, so twice that frequency is an estimate of the original one. It comes out a little low, because resampling filters cut just below the limit: 42.57 kHz here means 44.1.

Look at the spectrum before trusting the number. A sharp cliff means resampling, or lossy compression if it sits between 16 and 20 kHz. A gentle slope only means quiet highs.

**Bit depth.** It counts the lowest bits that are zero in every sample. A 24-bit file with 8 of them is 16-bit audio. If the conversion added dither, or changed the volume or the sample rate after the padding, those bits are no longer zero and this cannot tell. MP3 and other lossy files have no bit depth, so they show N/A.

It also plots the waveform, spectrogram, amplitude histogram, and spectral centroid, bandwidth and rolloff.

MIT license.

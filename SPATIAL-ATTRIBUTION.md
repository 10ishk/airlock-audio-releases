# Spatial filter data

`spatial-kernels.bin` derives from the diffuse-field equalized HRTF measurements of a KEMAR dummy-head microphone by Bill Gardner and Keith Martin, MIT Media Laboratory, 1994. The MIT Media Laboratory owns the data copyright and permits use without restriction when the authors are credited. [Measurement archive and usage terms](https://sound.media.mit.edu/resources/KEMAR.html).

AirLock resamples selected impulse responses to 48 kHz and generates regularized filters for symmetric speaker placement at ±30° or ±90°. The binary stores two layouts, nine virtual directions per layout, two speaker outputs per direction, and 192 little-endian float32 taps per output.

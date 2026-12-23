# House of the Rising Sun - OPL3

MIDI file, OPL3 bank (WOPL) and audio render of an arrangement of "House of the Rising Sun", made for libADLMIDI (Nuked OPL3 emulator). All sounds are FM, no samples.

Files:
- `House of the Rising Sun - OPL3.mid` : the MIDI file (several MIDI ports, 49 OPL3 chips).
- `House of the Rising Sun - OPL3.wopl` : the instrument bank (WOPL).
- `House of the Rising Sun - OPL3.flac` / `.mp3` : render of the MIDI with the bank, in one run of adlmidiplay.
- `SHA256SUMS` : SHA-256 checksums. Check with `sha256sum -c SHA256SUMS`.

Note: the render was made with a modified libADLMIDI (native 49716 Hz output, voices of the same note on the same sample). It has not been listened to by its author, only measured.

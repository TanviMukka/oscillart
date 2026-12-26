# Oscillart

A JavaScript web app that turns typed musical notes into sine-wave art, with video recording. Built with the help of Hack Club's Oscillart build jam.

![Oscillart drawing a sequence of notes](screenshot.png)

## What it does

- Plays the notes you type as sine-wave tones
- Draws a wave for each note on a canvas
- Lets you pick the line color and volume
- Records the canvas and sound, then downloads a `.webm` video

## How to use it

1. Open `index.html` in a browser.
2. Type notes in capital letters with no spaces, using `C D E F G A B` (for example, `CCGGAAG`).
3. Click **submit**.
4. To save a clip, click **start recording** before submitting, then **stop recording** when done.

## How it works

- A `Map` links each note letter to a frequency in hertz.
- The Web Audio API plays it with an `OscillatorNode`, with a `GainNode` for volume.
- The same pitch and volume shape the wave drawn on the `<canvas>`.
- `MediaRecorder` combines the canvas stream and audio stream into one recording.

## Limitations

- Only the seven notes above: no sharps, flats or other octaves.
- Other characters, including spaces and lowercase letters, are not handled.

## Built with

HTML · CSS · JavaScript · Web Audio API · Canvas · MediaRecorder

# Soundboard

A browser-based soundboard implemented as a single HTML file. The project uses the Web Audio API to synthesize all sounds in-browser, so no external audio files are loaded.

## Features

- 12 synthetic sound pads
- Clickable pads and keyboard shortcuts
- Master volume control
- Stop all sounds button
- Real-time waveform scope visualization
- Console-style log output

## Sound Channels

The soundboard includes these channels:

- Kick
- Snare
- Hi-hat
- Clap
- Tom
- Cowbell
- Beep
- Blip
- Laser
- Alarm
- Coin
- Explosion
- Siren

## How It Works

The app is built in a single `soundboard.html` file.

- HTML builds the UI structure and pads
- CSS styles a modern terminal/window-style interface
- JavaScript creates a Web Audio API audio context
- Sounds are generated with oscillators, noise buffers, filters, and gain envelopes
- A master gain node controls overall volume
- An analyser node drives the waveform canvas visualization
- Keyboard events and click listeners trigger pads

## Run It

Open `soundboard.html` in a modern browser that supports the Web Audio API.

## Technologies Used

- HTML
- CSS
- JavaScript
- Web Audio API

## Notes

- No audio assets are required
- All sound synthesis happens in the browser
- The UI is responsive and works with both mouse and keyboard input

# Callout

A one-minute workout interval timer for iPhone. Start a round, put the phone down, and an
encouraging coach calls out the time left so you never have to look at the screen.

## How a round sounds

| Time left | Cue |
|---|---|
| 0:45 | A digital chime |
| 0:30 | "Thirty seconds!" |
| 0:15 | "Fifteen!" |
| 0:14 to 0:06 | A tick each second, with "Ten!" at 0:10 |
| 0:05 to 0:01 | "Five, four, three, two, one!" |
| 0:00 | Applause and cheering |

Turn on **Repeat** and the next round starts the moment the cheer plays, with a round
counter in the header.

## Features

- **Hands-free timing.** Every cue is spoken or sounded, so the screen is optional.
- **Plays over your music.** Cues mix with whatever is already playing and ignore the
  silent switch.
- **Keeps going when locked.** The timer and its cues run with the phone locked or the
  app in the background.
- **A ring that heats up.** The ring and background shift from teal to amber, orange and
  red as the round runs down, and the ring pulses through the final five seconds.
- **Pause, resume and reset** at any point in a round.

## Built with

- SwiftUI, Swift 6, iOS 26
- `AVAudioEngine`, with every cue scheduled at an exact host time so the calls land on
  the second (`Callout/CueAudio.swift`)
- `CalloutCore`, a pure Swift package that holds all the timing rules and their tests
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) for the Xcode project
- ElevenLabs text-to-speech for the voice lines; `SOUNDS.md` lists every sound and how it
  was made

## Build

Generate the Xcode project, then open `Callout.xcodeproj` in Xcode 26 or later and run
the `Callout` scheme:

```bash
xcodegen generate
```

To run on your own device, set your development team and a bundle ID you own in
`project.yml`.

Run the timing tests:

```bash
cd CalloutCore && swift test
```

## License

[MIT](LICENSE).

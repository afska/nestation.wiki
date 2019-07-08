[NEStation](https://rodri042.github.io/nestation) is an web NES emulator frontend (based on [jsnes](https://github.com/bfirsh/jsnes)), which supports two players net play through [WebRTC](https://webrtc.org)'s p2p data channels.

Created by [r-artworks](https://r-artworks.github.io).

# Key features
- Fullspeed NES Emulation
- Low-latency online play
- ROM Drag & Drop and easy UX
- Configurable controls
- CRT TV emulation

# Open-source libraries involved
- [jsnes](https://github.com/bfirsh/jsnes): The core of the emulator
- [quickp2p](https://github.com/rodri042/quickp2p): A library to quickly connect two peers through WebRTC
- [React](https://github.com/facebook/react): The well-known UI framework
- [NES.css](https://nostalgic-css.github.io/NES.css): An awesome NES-themed css library

# Troubleshooting

## I can't connect to my friend's party!

WebRTC does everything it can to connect you with your partner, but things may fail on rare network configurations. In those cases, a quick workaround could be enabling a [DMZ](https://en.wikipedia.org/wiki/DMZ_(computing)) on one side.

## I have stuttering issues

Then you may want to increase the **Buffer size**, in **Settings**. Lower values offer less input lag, but they can produce stuttering if network's latency is not low enough. Try increasing it until it works well.

## Some games don't work!

Well, not all the **NES mappers** are supported. Feel free to raise an issue at [here](https://github.com/bfirsh/jsnes/issues) with the game you're trying to run.

## There's a crackling sound!

Make sure you have your speakers' default format set at **44100Hz**:

![sound](https://user-images.githubusercontent.com/1631752/60781075-51310e80-a117-11e9-90fa-45b8281eae8d.png)
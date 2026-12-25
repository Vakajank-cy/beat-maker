# Beat Maker

Make beats in the browser with drums, bass and a synth.

![Beat Maker](docs/screenshot-1.png)

## Open it

- **In the browser:** https://vakajank-cy.github.io/vakajank-cy-github-io/play/beat-maker/
- **On your computer:** download `beat-maker.html` from [Releases](../../releases/latest) and double-click it.

It works on phones and computers. There is nothing to install, and your progress is saved in your browser.

## What it has

- 8 drums, a bass and a synth on a 16-step grid
- Four patterns that you arrange into a song
- Ready-made styles: hip-hop, house, trap and rock
- Tempo, swing, key, volume and mute for every instrument
- Save your song as a WAV file
- Lithuanian, Russian and English

## How it is built

One file, `index.html`: plain HTML, CSS and JavaScript, no build step. Every sound is made live with the Web Audio API; there are no sample files. The WAV export renders the same code offline.

## License

[MIT](LICENSE)

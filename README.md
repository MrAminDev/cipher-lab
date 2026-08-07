# Cipher Lab

A small interactive playground for classic ciphers. Type text on one side, watch a live wheel show the letter substitution, get the result on the other side — encrypt or decrypt, both directions.

## Preview

*(add a screenshot or gif here: `

![preview](preview.gif)

`)*

## Ciphers included

- **Caesar** — fixed shift across the alphabet
- **Vigenère** — shift that changes per letter based on a keyword
- **XOR** — byte-level XOR against a key, output as hex
- **Base64** — standard encode/decode

## Features

- A live "cipher wheel" — 26 letters arranged in a ring, the last character you typed and its encrypted counterpart both light up so you can see the substitution happen
- One button to flip direction (encrypt ↔ decrypt) instead of separate modes
- Copy-to-clipboard on the output

## Tech

Vanilla HTML/CSS/JS. No dependencies, no build step.

## Why

Built while working on a Telegram bot project involving encrypted messaging — wanted a hands-on way to actually see how each cipher moves letters around instead of just reading the math.

## Run it

```bash
npx serve .
```

## License

MIT

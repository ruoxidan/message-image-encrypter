# Message & Image Encrypter
live link: https://ruoxidan.github.io/message-image-encrypter/

A client-side tool that hides an image or an encrypted message inside a cover image using LSB steganography. Single HTML file, no dependencies.

## Features
- **Image mode:** hide one image in another with an adjustable bits-per-channel setting
- **Message mode:** AES-256-GCM encryption with a PBKDF2-derived key, password-seeded bit scattering, and optional LSB matching
- PSNR readout to measure how much the image changed

## Limitations
JPEG is not supported, and resizing or re-saving the encoded image destroys the hidden data.

## Tech
JavaScript, HTML/CSS, Canvas API, Web Crypto API

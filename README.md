# CrypticComms

Hide secret messages inside **images** and **audio files**, then pull them back out.
Messages are encrypted with **AES-256** first, so even if someone finds the hidden data, they can't read it without the key.

## How it works
1. **Encrypt** - your message is encrypted with AES-256-CBC. The key is your password hashed with SHA-256, and a random IV is used each time.
2. **Hide** - the encrypted data is turned into bits and written into the **least significant bit (LSB)** of each pixel colour (image) or audio byte (WAV). Changing only the last bit is invisible to the eye/ear.
3. **Length header** - the first 32 hidden bits store the message length, so the decoder knows where to stop.
4. **Extract + decrypt** - read the LSBs back, rebuild the ciphertext, decrypt with the same key.

## Setup
```bash
pip install -r requirements.txt
python Steganography.py
```

## Usage
- `1` Image -> `1` Encrypt -> image file, message, key, output name (saved as `.png`)
- `1` Image -> `2` Decrypt -> the `.png`, key
- `2` Audio -> `1` Encrypt -> `.wav` file, message, key, output `.wav`
- `2` Audio -> `2` Decrypt -> the `.wav`, key

Output images are saved as **PNG** (lossless) - JPEG compression would destroy the hidden bits.

## Sample files
`sample_files/` contains a test image and two WAV files.

## Credits
Original code by [Sam Shibu](https://github.com/SamShibu056/CrypticComms), shared with permission.

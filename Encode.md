# Encode
This module is located in `globals.minicrypt.Encode`.

All cryptographic algorithms in this library operate on numerical values. Since we typically want to encrypt and store strings, this module provides methods to turn a plaintext string into a list of integers, and others to turn a list into a ciphertext string. Even more methods can turn a ciphertext string into a list and back into a plaintext string.

minicrypt currently supports the following character encodings:
- 16 bit characters: the default Grey Hack characters, which range from `char(0)` to `char(65535)`. Intended for plaintext.
- 8 bit characters: a limited subset of the Grey Hack characters that holds basically all the useful ones. They range from `char(0)` to `char(255)`. Intended for plaintext.
- Base64: a useful, human-readable way to store arbitrary values in a string. Intended for ciphertext, but could be used for plaintext.
- 15 bit characters: a limited subset of the 16 bit characters, from `char(1)` to `char(32768)`. A compact way to store ciphertext in files and subwallet info, at the cost of readability.

More comprehensive documentation is coming soon; in the meantime, the source code should have decent docblocks.

## Usage

You typically won't need to call these methods directly. When you invoke most high-level methods in this library, there will be an optional argument such as `plaintext_encoding` which can be set to a string that corresponds to a specific encoding.
These flags can be one of the following:
- `"16bit"` (default for plaintext)
- `"8bit"`
- `"base64"` (default for ciphertext)
- `"15bit"`
- `"bi32"` (aka "BigInt-32". Use it if you wish to pass or obtain the raw 32-bit list of numbers)
- `[funcRef, funcRef]` (if you wish to use your own encoding / decoding functions, pass them as a list)

### Methods

##### `Encode.encodeText16(text)`
##### `Encode.encodeText15(text)`
##### `Encode.encodeText8(text)`
##### `Encode.decodeText16(input, len)`
##### `Encode.decodeText15(text, len)`
##### `Encode.decodeText8(input, len)`
##### `Encode.B32toB26(bi32)`
##### `Encode.B26toB32(bi26)`
##### `Encode.toBase64(input, len)`
##### `Encode.fromBase64(b64)`
##### `Encode.encodeHex(h)`
##### `Encode.decodeHex(input, len)`
##### `Encode.B32ToHexBE(input)`
##### `Encode.intToHex(n)`
##### `Encode.hexBytesToB32(txt)`
##### `Encode.getEncoding(type)`
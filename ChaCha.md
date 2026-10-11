# ChaCha
[ChaCha](https://en.wikipedia.org/wiki/Salsa20#ChaCha_variant) is a fast stream cipher developed by Daniel J. Bernstein, based on his own Salsa20 cipher.

It provides symmetric encryption with security on par with modern standards, achieving faster performance than AES in applications where hardware acceleration isn't available.

ChaCha encryption works by generating an arbitrarily long keystream based on a 256-bit key and a 96-bit nonce, which is then XORed with the plaintext to generate the ciphertext.

Decryption works by generating the same keystream and XORing it with the ciphertext, obtaining the plaintext.

Encryption and decryption are successive ARX (add-rotate-XOR) operations over a set number of rounds. ChaCha20, the most commonly used configuration, uses 20 rounds, though it has been argued that [8 rounds are probably good enough](https://eprint.iacr.org/2019/1492.pdf).

## Performance benchmark
This chart shows the average time in seconds it takes to encrypt and decrypt strings of variable size for ChaCha and AES in different settings:

![alt](https://github.com/Eralyen/minicrypt/blob/main/benchmark/chacha/chacha_aes_benchmark.png)

Taken in-game, using [this script](https://github.com/Eralyen/minicrypt/tree/main/benchmark/chacha).
## Usage
ChaCha has two main methods:
- `minicrypt.ChaCha.encrypt()`
- `minicrypt.ChaCha.decrypt()`

By default, `encrypt` turns any string into an encrypted base64 string, which is a concatenation of the nonce, ciphertext length, and ciphertext.

`decrypt` takes this encrypted message and attempts to decipher it, returning the original string.

This module is located in `globals.minicrypt.ChaCha`.

### Methods

##### `ChaCha.encrypt(key, plaintext, [plaintext_encoding="16bit"], [ciphertext_encoding="base64"], [nonce=null], [counter=1])`

<details open> <summary>Encrypts a plaintext.</summary>

>

> Parameters:
>
> - `key: string` - The secret key in hexadecimal format. Must be 256 bits, or 64 characters long.
> - `plaintext: string` - The string to be encrypted.
> - `plaintext_encoding="16bit": string` - (optional) The encoding for the plaintext.
> - `ciphertext_encoding="base64": string` - (optional) The encoding for the ciphertext.
> - `nonce=null: string` - (optional) The encryption nonce. Only set this if you know what you're doing, as it must never repeat. 96 bits, or 24 characters hex string.
> - `counter=1: number` - (optional) The starting value for the counter. Leaving this as 1 is safe.

> returns `string or error`:
>
> - `string` - By default a base64 string, in the form of `nonce || ciphertext`.
> - `error` - if the encryption failed.

</details>

##### `ChaCha.decrypt(key, ciphertext, [plaintext_encoding="16bit"], [ciphertext_encoding="base64"], [counter=1])`

<details open> <summary>Decrypts the ciphertext.</summary>

>

> Parameters:
>
> - `key: string` - The secret key in hexadecimal format. Must be 256 bits, or 64 characters long.
> - `ciphertext: string` - The ciphertext obtained from `ChaCha.encrypt`.
> - `plaintext_encoding="16bit": string` - (optional) The encoding for the plaintext.
> - `ciphertext_encoding="base64": string` - (optional) The encoding for the ciphertext.
> - `counter=1: number` - (optional) The starting value for the counter. It must be the same value as in the encryption.

> returns `string or error`:
>
> - `string` - The original plaintext.
> - `error` - if the decryption failed.

</details>
# ChaCha20-Poly1305
[ChaCha20-Poly1305](https://en.wikipedia.org/wiki/ChaCha20-Poly1305) is an AEAD (Authenticated Encryption with Associated Data) algorithm.

It combines ChaCha20, a stream cipher, and Poly1305, a keyed hash function that can provide a MAC (message authentication code). These two algorithms are typically faster than AES-GCM in non hardware-accelerated systems like Grey Hack.

## Usage
AEAD algorithms such as ChaCha20-Poly1305 have more features than simple ciphers like ChaCha. They support:

- Symmetric encryption
- (Optional) Additional authenticated data (AAD), in plaintext
- Authentication of the ciphertext and AAD

The AAD is useful if you need some information to be tamper-proof and associated with the ciphertext, but still legible. In TLS, the routing information is put in the AAD.

The MAC enables anyone with the same secret key to tell if the ciphertext or the AAD were modified.

The full encrypted message is a concatenation of `MAC || nonce || AEAD`, where `AEAD := padded AAD || padder ciphertext || AAD length || ciphertext length` , encoded by default in Base64.

A typical workflow using ChaCha-Poly1305 would look something like this:

- `minicrypt.ChaCha20Poly1305.encrypt()`
- `minicrypt.ChaCha20Poly1305.getAAD() ` (optional, can also be obtained with `decrypt`)
- `minicrypt.ChaCha20Poly1305.verify() ` (optional, is also run by `decrypt` by default)
- `minicrypt.ChaCha20Poly1305.decrypt()`

Take a look at `examples/` to see how to use them in practice, or read on.

This module is located in `globals.minicrypt.ChaCha20Poly1305`.
### Methods
##### `ChaCha20Poly1305.encrypt(key, plaintext, [aad=""], [plaintext_encoding="16bit"], [ciphertext_encoding="base64"], [nonce=null])`

<details open> <summary>Encrypts a plaintext, optionally appends an AAD, and authenticates the result with a MAC. Returns a base64 string.</summary>

>

> Parameters:
>
> - `key: string` - The secret key in hexadecimal format. Must be 256 bits, or 64 characters long.
> - `plaintext: string` - The string to be encrypted.
> - `aad="": string` - (optional) A string to be authenticated but not encrypted.
> - `plaintext_encoding="16bit": string` - (optional) The encoding for the plaintext and AAD.
> - `ciphertext_encoding="base64": string` - (optional) The encoding for the ciphertext.
> - `nonce=null: string` - (optional) The encryption nonce. Only set this if you know what you're doing, as it must never repeat. 96 bits, or 24 characters hex string.

> returns `string or error`:
>
> - `string` - By default a base64 string, in the form of `MAC || nonce || padded aad || padded ciphertext || aad length || ciphertext length`
> - `error` - if the encryption failed.

</details>

##### `ChaCha20Poly1305.getAAD(ciphertext, [plaintext_encoding="16bit"], [ciphertext_encoding="base64"])`

<details open> <summary>Obtains the AAD from a ciphertext without needing the secret key.</summary>

>

> Parameters:
>
> - `ciphertext: string` - The ciphertext obtained from `ChaCha20Poly1305.encrypt`.
> - `plaintext_encoding="16bit": string` - (optional) The encoding for the AAD.
> - `ciphertext_encoding="base64": string` - (optional) The encoding for the ciphertext.

> returns `string or error`:
>
> - `string` - The AAD in plaintext.
> - `error` - if the operation failed.

</details>

##### `ChaCha20Poly1305.verify(key, ciphertext, [ciphertext_encoding="base64"])`

<details open> <summary>Recalculates the MAC and checks it against the one in the ciphertext.</summary>

>

> Parameters:
>
> - `key: string` - The secret key in hexadecimal format. Must be 256 bits, or 64 characters long.
> - `ciphertext: string` - The ciphertext obtained from `ChaCha20Poly1305.encrypt`.
> - `ciphertext_encoding="base64": string` - (optional) The encoding for the ciphertext.

> returns `number or error`:
>
> - `number` - `true` if the verification succeeded, `false` if it didn't.
> - `error` - if `ciphertext_encoding` is invalid or `key` is not a hex string of length 64.

</details>

##### `ChaCha20Poly1305.decrypt(key, ciphertext, [do_verify=true], [plaintext_encoding="16bit"], [ciphertext_encoding="base64"])`

<details open> <summary>Decrypts the ciphertext after verifying the MAC.</summary>

>

> Parameters:
>
> - `key: string` - The secret key in hexadecimal format. Must be 256 bits, or 64 characters long.
> - `ciphertext: string` - The ciphertext obtained from `ChaCha20Poly1305.encrypt`.
> - `do_verify: number` - (optional) If set to false, it does not verify the MAC. Only set this to false if you want to manually use `ChaCha20Poly1305.verify` before calling this method.
> - `plaintext_encoding="16bit": string` - (optional) The encoding for the plaintext and AAD.
> - `ciphertext_encoding="base64": string` - (optional) The encoding for the ciphertext.

> returns `list or error`:
>
> - `list` - `[plaintext, aad] -> [string, string]`
> - `error` - if the decryption failed. The error code for a failed MAC verification is `"verification_failed"`.

</details>
[BLAKE3](https://en.wikipedia.org/wiki/BLAKE_(hash_function)#BLAKE3) is a cryptographic hash created by created by Jack O'Connor, Jean-Philippe Aumasson, Samuel Neves, and Zooko Wilcox-O'Hearn in 2020. It's designed to be extremely fast, as well as to support three very useful modes in one package.

## Usage
BLAKE3 supports the following modes:
- **Hashing**: a cryptographic one-way function, a very useful primitive
- **Keyed hashing**: just like regular hashing, but you can only verify if a hash and some data match if you have the correct key
- **Key derivation**: given a 256-bit secret key and an arbitrary context string, deterministically derive a brand new key that is indistinguishable from a random key.

All three modes output a 256-bit value by default, extendable by passing an optional argument.

Important note: the BLAKE3's key derivation function is **not suitable for transforming passwords created by humans** (or low-entropy secrets in general) such as "password123" into secure keys. For that purpose, it's best to use password-based key derivation functions like [Argon2](https://en.wikipedia.org/wiki/Argon2), because they are designed to be resistant against brute-force and dictionary attacks.

This module is located in `globals.minicrypt.BLAKE3`
## Methods
##### `BLAKE3.hash(input, [out_byte_len=32], [input_encoding="16bit"], [hash_encoding="hex"])`
<details open> <summary>Hashes an input string, returning a 32-byte hex string.</summary>

> Parameters:
> - `input: string` - The text to hash. By default, it supports the entire range of characters, char(0)-char(65535)
> - `out_byte_len: number` - (optional) byte length of the output hash
> - `input_encoding: string` - (optional) format to encode the input string with
> - `hash_encoding: string` - (optional) format to encode the output hash with

> returns `string or error`
> - `string` - By default a 32 byte hex string
> - `error` - if the encoding or decoding failed
</details>

##### `BLAKE3.keyedHash(key, input, [out_byte_len=32], [input_encoding="16bit"], [key_encoding = "hex"], [hash_encoding="hex"])`
<details open> <summary>Hashes an input string using a secret key, returning a 32-byte hex string.</summary>

> Parameters:
> - `key: string` - the secret key. By default a hex string, 32 bytes / 64 characters
> - `input: string` - The text to hash. By default, it supports the entire range of characters, char(0)-char(65535)
> - `out_byte_len: number` - (optional) byte length of the output hash
> - `input_encoding: string` - (optional) format to encode the input string with
> - `key_encoding: string` - (optional) format to encode the secret key with
> - `hash_encoding: string` - (optional) format to encode the output hash with

> returns `string or error`
> - `string` - By default a 32 byte hex string
> - `error` - if the encoding or decoding failed
</details>

##### `BLAKE3.deriveKey(input, context, [out_byte_len=32], [input_encoding="hex"], [context_encoding = "8bit"], [output_encoding="hex"])`
<details open> <summary>Derives a new key based on an existing key and an arbitrary context string.</summary>

> Parameters:
> - `input: string` - the original key. By default a hex string
> - `context: string` - a context string. By default it supports 8 bit characters
> - `out_byte_len: number` - (optional) byte length of the output hash
> - `input_encoding: string` - (optional) format to encode the input string with
> - `context_encoding: string` - (optional) format to encode the context string with
> - `output_encoding: string` - (optional) format to encode the output key with

> returns `string or error`
> - `string` - By default a 32 byte hex string
> - `error` - if the encoding or decoding failed
</details>

##### `BLAKE3.getHasher()`
<details open> <summary>The BLAKE3 hasher object. Allows to stream data into BLAKE3, which gets compressed right away.</summary>

> returns `Hasher`

> `hasher = BLAKE3.getHasher()`

> `hasher.update(input, [input_encoding="16bit"])`
>
>
> Parameters:
> - `input: string` - the original key. By default a hex string
> - `input_encoding: string` - (optional) format to encode the input string with
>
> returns `true or error`
> - `true` - if the encoding succeeded
> - `error` - if the encoding or decoding failed

> `hasher.finalize([out_byte_len=32], [hash_encoding="hex"])`
>
> Parameters:
> - `out_byte_len: number` - (optional) byte length of the output hash
> - `hash_encoding: string` - (optional) format to encode the output hash with
>
> returns `string or error`
> - `string` - By default a 32 byte hex string
> - `error` - if the encoding or decoding failed
</details>

##### `BLAKE3.getKeyedHasher(key, [key_encoding="hex"])`
<details open> <summary>The BLAKE3 keyed hasher object. Allows to stream data into BLAKE3, which gets compressed right away.</summary>

> Parameters:
> - `key: string` - the secret key. By default a hex string, 32 bytes / 64 characters
> - `key_encoding: string` - (optional) format to encode the secret key with
>
> returns `keyedHasher` or `error`

> `keyed_hasher = BLAKE3.getKeyedHasher()`

> `keyed_hasher.update(input, [input_encoding="16bit"])`
>
>
> Parameters:
> - `input: string` - the original key. By default a hex string
> - `input_encoding: string` - (optional) format to encode the input string with
>
> returns `true or error`
> - `true` - if the encoding succeeded
> - `error` - if the encoding or decoding failed

> `keyed_hasher.finalize([out_byte_len=32], [hash_encoding="hex"])`
>
> Parameters:
> - `out_byte_len: number` - (optional) byte length of the output hash
> - `hash_encoding: string` - (optional) format to encode the output hash with
>
> returns `string or error`
> - `string` - By default a 32 byte hex string
> - `error` - if the encoding or decoding failed
</details>
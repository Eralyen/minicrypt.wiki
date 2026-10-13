*Note: this page only applies to game mechanics for the videogame Grey Hack.*

One of the most compact ways to store arbitrary data in a string of 256 characters, as required by the subwallet info field, is by encoding that data in 15 bit characters. This particular encoding is provided by the [[Encode]] module, and is natively supported by most high level cryptographic methods in this library.

Each character represents a 15-bit value. We can't use 16-bit characters to store arbitrary 16-bit values, since some values will inevitably turn into either `char(0)`, which is a string termination character, or land in the range of `char(55296)` to `char(57343)`, which will throw a runtime error. By using 15-bit characters (spanning from `char(1)` to `char(32768)`), we avoid storing problematic characters.

*Tip: use `minicrypt.Utils.hexdump(ciphertext, "15bit")` to visualize your stored data.*

## Storing data
### Storing raw data
Plaintext: **480 bytes**, or **240 16-bit** characters, or **480 8-bit** characters => can be encoded into **256 15-bit** characters
```miniscript
// Example with 16-bit plaintext

// 240 16-bit characters = 480 bytes of data
plaintext = "P" * 240 

// `encoded` is a list: [list<number>, byte_len]
encoded = encode.encodeText16(plaintext) 

// `decoded` will be stored in the subwallet info
decoded = encode.decodeText15(encoded[0], encoded[1])

print plaintext.len + " -> " + decoded.len
// 240 -> 256
```

### Storing ChaCha encrypted data
Plaintext: **460 bytes**, or **230 16-bit** characters, or **460 8-bit** characters => Ciphertext: **256 15-bit** characters.

This is less than the raw data because 20 bytes are dedicated to storing the nonce and the length of the plaintext.

```miniscript
// Example with 16-bit plaintext

// 230 16-bit characters = 460 bytes of data
plaintext = "P" * 230

// `ciphertext` will be stored in the subwallet info
ciphertext = minicrypt.ChaCha.encrypt(key, plaintext, "16bit", "15bit")

print plaintext.len + " -> " + ciphertext.len
// 230 -> 256
```

### Storing ChaCha20-Poly1305 encrypted data
The plaintext and the AAD are padded, so it's a little more complicated than the above.
To fit the ciphertext in 256 characters, you can allocate a maximum of **27 blocks** of text between the plaintext and the AAD.

Each block holds **16 bytes**, or **8 16-bit** characters, or **16 8-bit** characters.

The blocks can be freely allocated to the AAD and the plaintext (including a 27-0 or 0-27 split). For example, if working with 16-bit plaintext, 56 characters (7 blocks) could be maximum length of the AAD, leaving a cap of 160 characters (20 blocks) for the plaintext.

Plaintext + AAD: **432 bytes**, or **216 16-bit** characters, or **432 8-bit** characters => Ciphertext: **254 15-bit** characters.

```miniscript
// Example with 16-bit plaintext

// 160 16-bit characters = 20 blocks
plaintext = "P" * 160

// 56 16-bit characters = 7 blocks
aad = "A" * 56

// total = 27 blocks

// `ciphertext` will be stored in the subwallet info
ciphertext = minicrypt.ChaCha20Poly1305.encrypt(key, plaintext, aad, "16bit", "15bit")
if ciphertext.len > 256 then exit("ERROR: ciphertext is too long")

print plaintext.len + ", " + aad.len + " -> " + ciphertext.len
// 160, 56 -> 254
```

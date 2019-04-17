# Definition
All keys dedicated to a wallet are being derived from a single seed which is stored in a file system in encrypted form. Ergo secret storage is a `.json` file containing encrypted seed and all the required cipher parameters to decrypt the seed providing the correct password. 

The file has the following structure:
```json
{
  "cipherText" : "5d0fbb2c583eaf76e9acb0c7d59e1e8dee5976bbe682d841bfe9e19400914e93",
  "salt" : "17eca5d7efd79cba681f1dea030181d162c35b21e20e6354c70b1d7956e526be",
  "iv" : "4705309fdfdccfa17d8d603d",
  "authTag" : "f31f8911e7025fc5117b8a55f6e3cb57",
  "cipherParams" : {
    "prf" : "HmacSHA512",
    "c" : 2,
    "dkLen" : 256
  }
}
```

* `cipherText` - seed in encrypted form
* `salt` - sequence of bits, known as a cryptographic salt
* `iv` - 128-bit cipher initialization vector
* `authTag ` - message auth tag
* `cipherParams`
    * `prf` - pseudo-random function with output of length `dkLen` (PBKDF2 param). Possible options for now are [`HmacSHA1`, `HmacSHA256`, `HmacSHA512`], may be extended in the future.
    * `c` - number of PBKDF2 iterations (PBKDF2 param)
    * `dkLen ` - desired bit-length of the derived key (PBKDF2 param). Now must be set to `256`, may be extended in the future.

All such files have an associated password. To derive a given `.json` file's seed, first derive the file's encryption key, this is done through taking the file's password and passing it through a key derivation function - 
PBKDF2.

Once the encryption key (DK) has been derived, the cipher text (the `cipherText` key in the file) may be decrypted using the symmetric encryption algorithm - AES-GCM.

# Test vectors

* `pass` - `rsm`
* `uuid` - `2beb7265-c5be-35ed-a72d-2b0ce9ecb5c2`
* `DK`   - `e10a68cbbff957a850c8b16f247c086e6e564eba64522428b3222c846c644b84`
* `seed` - `83d411e20780f64d1b8d73a5256e8be8d63d384b5943ff867643fdba23aa8f1d`
* `salt` - `17eca5d7efd79cba681f1dea030181d162c35b21e20e6354c70b1d7956e526be`
* `ciphertext` - `5d0fbb2c583eaf76e9acb0c7d59e1e8dee5976bbe682d841bfe9e19400914e93`
* `iv`   - `4705309fdfdccfa17d8d603d`
* `authTag`  - `f31f8911e7025fc5117b8a55f6e3cb57`

Cipher params:
* `prf`   - `HmacSHA512`
* `c`     - `2`
* `dkLen` - `256`
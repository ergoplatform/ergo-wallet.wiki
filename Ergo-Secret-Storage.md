# Definition
All keys dedicated to a wallet are being derived from a single seed which is stored in a file system in encrypted form. Ergo secret storage is a `.json` file containing encrypted seed and all the required cipher parameters to decrypt the seed providing the correct password. 

The file has the following structure:
```json
{
  "cipherText" : "fa1cb53de945bd8ae31c321df66374861ec23250996cb4101d1355d4428973e9",
  "salt" : "14c0ca3d1681e19feeaa79cbbf967c56fd74c7089eed6c65bb2da66c8412ef08",
  "iv" : "562e08c459747222b6d6364e0c985816",
  "cipherParams" : {
    "prf" : "HmacSHA512",
    "c" : 208664,
    "dkLen" : 256
  }
}
```

* `cipherText` - seed in encrypted form
* `salt` - sequence of bits, known as a cryptographic salt
* `iv` - 128-bit cipher initialization vector
* `cipherParams`
    * `prf` - pseudo-random function with output of length `dkLen` (PBKDF2 param). Possible options for now are [`HmacSHA1`, `HmacSHA256`, `HmacSHA512`], may be extended in the future.
    * `c` - number of PBKDF2 iterations (PBKDF2 param)
    * `dkLen ` - desired bit-length of the derived key (PBKDF2 param). Now must be set to `256`, may be extended in the future.

All such files have an associated password. To derive a given `.json` file's seed, first derive the file's encryption key, this is done through taking the file's password and passing it through a key derivation function - 
PBKDF2.

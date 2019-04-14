# Definition
All keys dedicated to a wallet are being derived from a single seed which is stored in a file system in encrypted form. Ergo secret storage is a `.json` file containing encrypted seed and all the required cipher parameters to decrypt the seed providing the correct password. 

The file has the following structure:
```json
{
  "cipherText" : "fa1cb53de945bd8ae31c321df66374861ec23250996cb4101d1355d4428973e9",
  "salt" : "14c0ca3d1681e19feeaa79cbbf967c56fd74c7089eed6c65bb2da66c8412ef08",
  "iv" : "562e08c459747222b6d6364e0c985816",
  "mac" : "8db4611c7a33da67ed2a58bd7958c014366705d23cac73d0b319742a64e99dd3",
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
* `mac` - encryption key MAC
* `cipherParams`
    * `prf` - pseudo-random function with output of length `dkLen` (PBKDF2 param). Possible options for now are [`HmacSHA1`, `HmacSHA256`, `HmacSHA512`], may be extended in the future.
    * `c` - number of PBKDF2 iterations (PBKDF2 param)
    * `dkLen ` - desired bit-length of the derived key (PBKDF2 param). Now must be set to `256`, may be extended in the future.

All such files have an associated password. To derive a given `.json` file's seed, first derive the file's encryption key, this is done through taking the file's password and passing it through a key derivation function - 
PBKDF2.

Once the encryption key (DK) has been derived, it should be verified through the derivation of the MAC. The MAC should be calculated as the SHA256 hash of the byte array formed as the concatenations of the first-leftmost 16 bytes of the derived key with the ciphertext key's contents, i.e.:

```SHA256(DK[0..15] ++ <ciphertext>)```
(where ++ is the concatenation operator)

This value should be compared to the contents of the Mac key, if they are different, an alternative password should be requested (or the operation cancelled).

When the DK has been verified, the cipher text (the `cipherText` key in the file) may be decrypted using the symmetric encryption algorithm - AES-CTR. To extract actual `seed` the resulted text should be unpadded using `PKCS5Padding` algorithm.

# Test vectors

* `pass` - `ifuvBztuoclenJehmbyVnl`
* `uuid` - `e0187db9-a2ae-3ee1-b8ba-a1c03a02117f`
* `DK`   - `417925ab87f5399358a562bfde232f555ebd58c9894bcbfbab9a78729b33147d`
* `seed` - `b6be455fc217104639e62ae77af249e6f700edeb5f232f617998d0a5201f0ae3`
* `salt` - `b07bdd6501e4ea822f62f7f6a479898e9d64e9c70041789ff32ceb974154b13b`
* `ciphertext` - `eebb3610d17bae957c911dc26b14b32502565a0425f0c608d587b4f232c16b12885039ce7ff025e4fe97c88d73deb161`
* `iv`   - `57cdf27a4f4a80969f1f7a8d11bb7874`
* `mac`  - `8db4611c7a33da67ed2a58bd7958c014366705d23cac73d0b319742a64e99dd3`

Cipher params:
* `prf`   - `HmacSHA512`
* `c`     - `31`
* `dkLen` - `256`
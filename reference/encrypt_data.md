# Encrypt and decrypt data and other things

Encrypt and decrypt raw data, objects, strings and files. The core
functions here are `encrypt_data` and `decrypt_data` which take raw data
and decrypt it, writing either to file or returning a raw vector. The
other functions encrypt and decrypt arbitrary R objects
(`encrypt_object`, `decrypt_object`), strings (`encrypt_string`,
`decrypt_string`) and files (`encrypt_file`, `decrypt_file`).

## Usage

``` r
encrypt_data(data, key, dest = NULL)

encrypt_object(object, key, dest = NULL, rds_version = NULL)

encrypt_string(string, key, dest = NULL)

encrypt_file(path, key, dest = NULL)

decrypt_data(data, key, dest = NULL)

decrypt_object(data, key)

decrypt_string(data, key)

decrypt_file(path, key, dest = NULL)
```

## Arguments

- data:

  (for `encrypt_data`, `decrypt_data`, `decrypt_object`,
  `decrypt_string`) a raw vector with the data to be encrypted or
  decrypted. For the decryption functions this must be data derived by
  encrypting something or you will get an error.

- key:

  A `cyphr_key` object describing the encryption approach to use.

- dest:

  The destination filename for the encrypted or decrypted data, or
  `NULL` to return a raw vector. This is not used by `decrypt_object` or
  `decrypt_string` which always return an object or string.

- object:

  (for `encrypt_object`) an arbitrary R object to encrypt. It will be
  serialised to raw first (see
  [serialize](https://rdrr.io/r/base/serialize.html)).

- rds_version:

  RDS serialisation version to use (see
  [serialize](https://rdrr.io/r/base/serialize.html). The default in R
  version 3.3 and below is version 2 - in the R 3.4 series version 3 was
  introduced and is becoming the default. Version 3 format serialisation
  is not understood by older versions so if you need to exchange data
  with older R versions, you will need to use `rds_version = 2`. The
  default argument here (`NULL`) will ensure the same serialisation is
  used as R would use by default.

- string:

  (for `encrypt_string`) a scalar character vector to encrypt. It will
  be converted to raw first with
  [charToRaw](https://rdrr.io/r/base/rawConversion.html).

- path:

  (for `encrypt_file`) the name of a file to encrypt. It will first be
  read into R as binary (see
  [readBin](https://rdrr.io/r/base/readBin.html)).

## Examples

``` r
key <- key_sodium(sodium::keygen())
# Some super secret data we want to encrypt:
x <- runif(10)
# Convert the data into a raw vector:
data <- serialize(x, NULL)
data
#>   [1] 58 0a 00 00 00 03 00 04 06 00 00 03 05 00 00 00 00 05 55 54 46 2d 38 00 00
#>  [26] 00 0e 00 00 00 0a 3f b4 ac 0a 80 00 00 00 3f ea b2 db 32 a0 00 00 3f e3 39
#>  [51] 6e e4 e0 00 00 3f c4 1f 67 fd 80 00 00 3f 7e 4e e0 60 00 00 00 3f dd d9 64
#>  [76] 1c 80 00 00 3f df db 95 b1 40 00 00 3f d2 8b 8b e9 c0 00 00 3f e7 73 c4 ec
#> [101] c0 00 00 3f e8 b8 7f 08 40 00 00
# Encrypt the data; without the key above we will never be able to
# decrypt this.
data_enc <- encrypt_data(data, key)
data_enc
#>   [1] 71 48 3d 2c d8 0f 31 1f ea e1 76 49 ef 3f f3 c8 00 5b 19 d9 00 21 fd 42 cf
#>  [26] 99 02 0e 48 b4 14 cc 93 fa 59 ae aa 81 11 bb 5f 46 4f 35 2d 7e 27 ed ec d8
#>  [51] 7e 6b e8 82 32 43 2f 71 27 b3 bd 07 6a 01 9c 19 5d 96 a8 68 b4 1a 79 f9 cd
#>  [76] 68 c9 63 3d ef 03 fb 8f a7 6e d9 37 63 a9 11 b5 2a 56 06 25 70 1f 5e 1b ef
#> [101] 79 ac ae a3 2a 6f bd 0c a4 ba 30 32 15 e3 f6 f2 76 51 c4 fc cb fe 8a 00 12
#> [126] 38 a7 34 b8 f1 b9 78 cf 14 2e ad 58 50 1a 9f c8 5a 45 74 e3 a2 9c 02 68 27
#> [151] 31
# Our random numbers:
unserialize(decrypt_data(data_enc, key))
#>  [1] 0.080750138 0.834333037 0.600760886 0.157208442 0.007399441 0.466393497
#>  [7] 0.497777389 0.289767245 0.732881987 0.772521511
# Same as the never-encrypted version:
x
#>  [1] 0.080750138 0.834333037 0.600760886 0.157208442 0.007399441 0.466393497
#>  [7] 0.497777389 0.289767245 0.732881987 0.772521511

# This can be achieved more easily using `encrypt_object`:
data_enc <- encrypt_object(x, key)
identical(decrypt_object(data_enc, key), x)
#> [1] TRUE

# Encrypt strings easily:
str_enc <- encrypt_string("secret message", key)
str_enc
#>  [1] 39 87 09 af c8 5a f3 df 3d b6 28 94 43 07 ae 2c a7 f0 fb b7 4f fa 78 8f ab
#> [26] 96 50 81 37 cb ed b2 8f 31 97 6f 3c a1 66 14 db 52 3e b5 8c 7f 97 12 5f 57
#> [51] 25 0e 4b dd
decrypt_string(str_enc, key)
#> [1] "secret message"
```

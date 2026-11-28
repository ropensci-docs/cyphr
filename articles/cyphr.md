# Introduction

This package tries to smooth over some of the differences in encryption
approaches (symmetric vs. asymmetric, sodium vs. openssl) to provide a
simple interface for users who just want to encrypt or decrypt things.

The scope of the package is to protect data that has been saved to disk.
It is not designed to stop an attacker targeting the R process itself to
determine the contents of sensitive data. The package does try to
prevent you accidentally saving to disk the contents of sensitive
information, including the keys that could decrypt such information.

This vignette works through the basic functionality of the package. It
does not offer much in the way of an introduction to encryption itself;
for that see the excellent vignettes in the `openssl` and `sodium`
packages (see `vignette("crypto101")` and `vignette("bignum")` for
information about how encryption works). This package is a wrapper
around those packages in order to make them more accessible.

## Keys and the like

To encrypt anything we need a key. There are two sorts of key “types” we
will concern ourselves with here “symmetric” and “asymmetric”.

- “symmetric” keys are used for storing secrets that multiple people
  need to access. Everyone has the same key (which is just a bunch of
  bytes) and with that we can either encrypt data or decrypt it.

- a “key pair” is a public and a private key; this is used in
  communication. You hold a private key that nobody else ever sees and a
  public key that you can copy around all over the show. These can be
  used for a couple of different patterns of communication (see below).

We support symmetric keys and asymmetric key pairs from the `openssl`
and `sodium` packages (which wrap around industry-standard cryptographic
libraries) - this vignette will show how to create and load keys of
different types as they’re used.

The `openssl` keys have the advantage of a standard key format, and that
many people (especially on Linux and macOS) have a keypair already (see
below if you’re not sure if you do). The `sodium` keys have the
advantage of being a new library, starting from a clean slate rather
than carrying with it accumulated ideas from the last 20 years of
development.

The idea in `cyphr` is that we can abstract away some differences in the
types of keys and the functions that go with them to create a
standardised interface to encrypting and decrypting strings, R objects,
files and raw vectors. With that, we can then create wrappers around
functions that create files and simplify the process of adding
encryption into a data workflow.

Below, I’ll describe the sorts of keys that `cyphr` supports and in the
sections following describe how these can be used to actually do some
encryption.

### Symmetric encryption

![Illustration of Symmetric Encryption](symmetric.png)

Illustration of Symmetric Encryption

This is the simplest form of encryption because everyone has the same
key (like a key to your house or a single password). This raises issues
(like how do you *store* the key without other people reading it) but we
can deal with that below.

#### `openssl`

To generate a key with `openssl`, you can use:

``` r

k <- openssl::aes_keygen()
```

which generates a raw vector

``` r

k
```

    ## aes 89:fc:e8:c3:25:8a:ed:a8:2a:73:6c:89:72:e6:55:b8

(this prints nicely but it really is stored as a 16 byte raw vector).

The encryption functions that this key supports are
[`openssl::aes_cbc_encrypt`](https://rdrr.io/pkg/openssl/man/aes_cbc.html),
[`openssl::aes_ctr_encrypt`](https://rdrr.io/pkg/openssl/man/aes_cbc.html)
and
[`openssl::aes_gcm_encrypt`](https://rdrr.io/pkg/openssl/man/aes_cbc.html)
(along with the corresponding decryption functions). The `cyphr` package
tries to abstract this away by using a wrapper \`cyphr::key_openssl

``` r

key <- cyphr::key_openssl(k)
key
```

    ## <cyphr_key: openssl>

With this key, one can encrypt a string with
[`cyphr::encrypt_string`](https://docs.ropensci.org/cyphr/reference/encrypt_data.md):

``` r

secret <- cyphr::encrypt_string("my secret string", key)
```

and decrypt it again with
[`cyphr::decrypt_string`](https://docs.ropensci.org/cyphr/reference/encrypt_data.md):

``` r

cyphr::decrypt_string(secret, key)
```

    ## [1] "my secret string"

See below for more functions that use these key objects.

#### `sodium`

The interface is almost identical using sodium symmetric keys. To
generate a symmetric key with libsodium you would use
[`sodium::keygen`](https://docs.ropensci.org/sodium/reference/keygen.html)

``` r

k <- sodium::keygen()
```

This is really just a raw vector of length 32, without even any class
attribute!

The encryption functions that this key supports are
[`sodium::data_encrypt`](https://docs.ropensci.org/sodium/reference/symmetric.html)
and
[`sodium::data_decrypt`](https://docs.ropensci.org/sodium/reference/symmetric.html).
To create a key for use with `cyphr` that knows this, use:

``` r

key <- cyphr::key_sodium(k)
key
```

    ## <cyphr_key: sodium>

This key can then be used with the high-level cyphr encryption functions
described below.

### Asymmetric encryption (“key pairs”)

![Illustration of Asymmetric Encryption](asymmetric.png)

Illustration of Asymmetric Encryption

With asymmetric encryption everybody has two keys that differ from
everyone else’s key. One key is public and can be shared freely with
anyone you would like to communicate with and the other is private and
must never be disclosed.

In the `sodium` package there is a vignette (`vignette("crypto101")`)
that gives a gentle introduction to how this all works. In practice, you
end up creating a pair of keys for yourself. Then to encrypt or decrypt
something you encrypt messages with the recipient’s *public key* and
they (and only they) can decrypt it with their *private key*.

One use for asymmetric encryption is to encrypt a shared secret (such as
a symmetric key) - with this you can then safely store or communicate a
symmetric key without disclosing it.

#### `openssl`

Let’s suppose that we have two parties “Alice” and “Bob” who want to
talk with one another. For demonstration purposes we need to generate
SSH keys (with no password) in temporary directories (to comply with
CRAN policies). In a real situation these would be on different machines
(Alice has no access to Bob’s key!) and these keys would be password
protected.

``` r

path_key_alice <- cyphr::ssh_keygen(password = FALSE)
path_key_bob <- cyphr::ssh_keygen(password = FALSE)
```

Note that each directory contains a public key (`id_rsa.pub`) and a
private key (`id_rsa`).

``` r

dir(path_key_alice)
```

    ## [1] "id_rsa"     "id_rsa.pub"

``` r

dir(path_key_bob)
```

    ## [1] "id_rsa"     "id_rsa.pub"

Below, the full path to the key (e.g., `.../id_rsa`) could be used in
place of the directory name if you prefer.

If Alice wants to send a message to Bob she needs to use her private key
and his public key

``` r

pair_a <- cyphr::keypair_openssl(path_key_bob, path_key_alice)
pair_a
```

    ## <cyphr_keypair: openssl>

with this pair she can write a message to “bob”:

``` r

secret <- cyphr::encrypt_string("secret message", pair_a)
```

The secret is now just a big pile of bytes

``` r

secret
```

    ##   [1] 58 0a 00 00 00 03 00 04 06 00 00 03 05 00 00 00 00 05 55 54 46 2d 38 00 00
    ##  [26] 02 13 00 00 00 04 00 00 00 18 00 00 00 10 e7 6e fd 46 24 0a f8 95 b5 61 0b
    ##  [51] 67 68 2a 5a ea 00 00 00 18 00 00 01 00 db 47 a4 67 0c 85 0c 6d 1d 9b f9 38
    ##  [76] cf 27 28 3e c6 69 73 a2 a1 40 50 96 97 c4 e4 f1 d5 f5 56 5b 8e 61 76 be 23
    ## [101] 05 a1 75 c1 d1 ed 55 aa 04 71 4e bc d0 97 3a f5 14 7c e1 74 48 f4 94 ea 6a
    ## [126] 82 3a c0 fb 01 51 7c 33 b1 16 5e 88 ec 3d b1 4d 89 9c 97 47 79 54 4d a0 62
    ## [151] 4d b0 b2 45 ad ea 72 8b 87 bc 2d 67 f2 89 d7 23 63 1d a8 87 7a c7 b6 bd 67
    ## [176] 15 42 72 47 af e8 73 7a 57 15 b2 07 19 69 8c c3 9f 2a 79 81 ae 62 5c b9 bd
    ## [201] bc 82 83 82 31 7a e8 eb ae f0 2b 53 3b f1 a0 85 c5 06 1b 9c d8 8e d2 8a 2e
    ## [226] e4 d7 fa 6e 2f cb 77 36 8e d0 32 64 4a ff 62 6f cc 6d 9c 00 f5 79 ed c2 3e
    ## [251] 36 5c 12 71 5c 9b 2a ae 73 0d 31 c8 60 ea 0f a1 bc df 23 f6 22 91 e7 59 94
    ## [276] 6f 6b 11 93 77 ea a5 62 ad e8 30 da af dc d8 b8 fa 69 5b 00 40 8e 82 86 af
    ## [301] fa 34 e1 fb 84 d5 8a d9 be e1 e1 46 98 36 7b f8 9d 0b 44 00 00 00 18 00 00
    ## [326] 00 10 eb a4 f6 22 3f 88 e5 34 f0 9c 94 04 3c 76 06 27 00 00 00 18 00 00 01
    ## [351] 00 8e 0e f8 49 2e 41 c2 45 ee ee ac e4 b5 b1 79 24 77 4b 6a 8c 45 35 6b bd
    ## [376] 2d b5 40 63 20 64 07 ac eb f2 cc 2d 2d a2 07 3f 4f d4 a4 fe 8b ee 86 cc c0
    ## [401] e2 e4 da 45 dc 6f e6 31 94 9a ee 5a 2f b1 b3 0c 04 4a 1c 1c ad 09 5e 00 0e
    ## [426] 4c 41 4f 77 17 61 e0 6e 62 7c e9 e2 db 6e 62 72 79 91 a1 6a 75 3f 24 31 90
    ## [451] c4 85 ab ad 8e 7c 5f 25 e1 0d 98 2a 2d d9 07 67 75 b9 c5 ba cf 12 6f 2c f8
    ## [476] eb ad 03 3e ad 50 6f 07 2b a9 cc f7 be fb 66 d9 18 90 e6 f7 3f 03 51 f3 10
    ## [501] f7 14 8b b1 0a 66 2d 75 32 5d 1d c9 9e 63 4b 6e ce 45 87 a4 f5 42 6b e9 5c
    ## [526] ec 2d 35 67 4d a7 00 5a 3b 39 ec 5f e2 72 ae df 5c 8b ee bc 08 cc 95 eb 81
    ## [551] 21 78 23 86 12 50 07 11 86 2f 37 72 4e 45 e8 14 b8 ed 78 ca 3d fe 03 e3 5d
    ## [576] eb 9c 6a 3c 3e 43 84 c3 29 04 b1 8f ce 7c b0 c2 a2 7d 43 b2 32 ff 0d 77 60
    ## [601] 13 4c 96 0e af 7d 6a 00 00 04 02 00 00 00 01 00 04 00 09 00 00 00 05 6e 61
    ## [626] 6d 65 73 00 00 00 10 00 00 00 04 00 04 00 09 00 00 00 02 69 76 00 04 00 09
    ## [651] 00 00 00 07 73 65 73 73 69 6f 6e 00 04 00 09 00 00 00 04 64 61 74 61 00 04
    ## [676] 00 09 00 00 00 09 73 69 67 6e 61 74 75 72 65 00 00 00 fe

Note that unlike symmetric encryption above, Alice cannot decrypt her
own message:

``` r

cyphr::decrypt_string(secret, pair_a)
```

    ## Error in `openssl::decrypt_envelope()`:
    ## ! OpenSSL error: 00D879F0DD770000:error:02000084:rsa routines:rsa_ossl_private_decrypt:data too large for modulus:../crypto/rsa/rsa_ossl.c:435:

For Bob to read the message, he uses his private key and Alice’s public
key (which she has transmitted to him previously).

``` r

pair_b <- cyphr::keypair_openssl(path_key_alice, path_key_bob)
```

With this keypair, Bob can decrypt Alice’s message

``` r

cyphr::decrypt_string(secret, pair_b)
```

    ## [1] "secret message"

And send one back of his own:

``` r

secret2 <- cyphr::encrypt_string("another message", pair_b)
secret2
```

    ##   [1] 58 0a 00 00 00 03 00 04 06 00 00 03 05 00 00 00 00 05 55 54 46 2d 38 00 00
    ##  [26] 02 13 00 00 00 04 00 00 00 18 00 00 00 10 90 95 b6 0b 17 8e ae c3 44 b4 b4
    ##  [51] 4d c8 de d9 b3 00 00 00 18 00 00 01 00 44 eb 8a 5a 8c 41 27 2b eb a6 d8 91
    ##  [76] 2f 73 58 49 53 9b 19 45 75 3e 8a 7d c1 5c 28 ed af f4 37 f6 ae 30 77 53 e2
    ## [101] 69 a2 44 54 53 2b dd 1e 66 92 5a dd 9b a2 7f e4 8b 76 47 bc cd 04 7e 18 89
    ## [126] bb 51 c5 6d 18 2a 92 36 c0 b0 02 a4 f7 c7 95 b3 7f 9e 8d 76 3e a8 9a 9a 51
    ## [151] e2 ee 26 a2 e9 d2 a2 c2 a5 e8 d1 2c 5e 0e 85 ad 0c 12 38 36 b7 bf 86 0f 6e
    ## [176] 6f 84 e3 88 12 28 6b 3b 37 43 32 29 61 38 89 4f 8a 7a 59 34 85 37 fb eb 84
    ## [201] b6 b8 60 f5 37 16 64 c8 ba b3 9c f2 9d 75 8b db 68 d0 c0 4b cd 92 ed 99 3b
    ## [226] 5c 92 0a aa e4 8e f2 99 37 25 bf 73 38 b3 f4 9f cc 4b b2 3c 0c 75 c8 fd 13
    ## [251] 4a 07 86 57 a7 8e 43 72 a9 b3 77 16 dd e6 a3 1a c3 bd b5 8d 8d ad dc 12 a9
    ## [276] c5 69 24 cd d8 9e 91 29 44 78 bb a8 e9 73 58 c4 b8 8d ec 51 dd 97 cb 47 e5
    ## [301] f8 fd 1b 90 27 6c 94 19 4e d9 1e 53 83 8c fb 75 f3 3f 71 00 00 00 18 00 00
    ## [326] 00 10 42 d1 56 2e bc 95 d5 c9 44 fc 22 82 4e 72 aa 01 00 00 00 18 00 00 01
    ## [351] 00 2c 3c 33 fe ab 25 ef 02 f8 ed ba 4c 6f 21 b0 e9 12 30 67 37 22 cd ea fb
    ## [376] 72 1c 61 6d 2a a6 2d cf b1 5f 60 04 b4 29 dd 3e 4c cf 45 34 61 10 ba b5 63
    ## [401] bc 1c 2e 84 e4 78 bf e1 52 cf d0 07 5f ad ef b1 bb 85 ee 41 5e f5 06 cd c9
    ## [426] 8f d0 b6 bf 2e df 67 e4 06 97 46 a0 76 3d 5b 38 4e 9b 12 8f 73 b7 8c dd 0f
    ## [451] ae e9 bf 10 1a 6c 1b b0 fe 97 8a 58 fb 4c 66 00 1a bf 40 b0 78 50 6b 5b f5
    ## [476] 0d a7 1c ed b5 c0 01 fa 80 fa 1b db 80 49 02 cb 94 e6 c4 67 11 b6 5b 8b 38
    ## [501] 21 bc 1f c6 57 e6 35 66 31 ab 3e 02 29 48 0d ab ea d2 43 37 72 b5 7c ef 60
    ## [526] 6a 58 7e 6f 2d 75 53 86 d1 f1 bd 39 dc 7f 50 a2 44 8f ca 88 1d cc 20 b1 4f
    ## [551] 45 0f 8b 96 39 ae 84 10 5f 81 16 47 d4 ac 61 fc 58 05 42 b9 75 ec 30 74 0d
    ## [576] 8a 3a 62 1b ab 60 d5 60 de f9 7a 98 fe b4 41 0e cb d3 58 48 52 b3 5d 6c c1
    ## [601] 45 a2 5b ec 95 6e b6 00 00 04 02 00 00 00 01 00 04 00 09 00 00 00 05 6e 61
    ## [626] 6d 65 73 00 00 00 10 00 00 00 04 00 04 00 09 00 00 00 02 69 76 00 04 00 09
    ## [651] 00 00 00 07 73 65 73 73 69 6f 6e 00 04 00 09 00 00 00 04 64 61 74 61 00 04
    ## [676] 00 09 00 00 00 09 73 69 67 6e 61 74 75 72 65 00 00 00 fe

which she can decrypt

``` r

cyphr::decrypt_string(secret2, pair_a)
```

    ## [1] "another message"

Chances are, you have an openssl keypair in your `.ssh/` directory. If
so, you would pass `NULL` as the path for the private (or less usefully,
the public) key pair part. So to send a message to Bob, we’d include the
path to Bob’s public key.

``` r

pair_us <- cyphr::keypair_openssl(path_key_bob, NULL)
```

This all skips over how Alice and Bob will exchange this secret
information. Because the secret is bytes, it’s a bit odd to work with.
Alice could save the secret to disk with

``` r

secret <- cyphr::encrypt_string("secret message", pair_a)
path_for_bob <- file.path(tempdir(), "for_bob_only")
writeBin(secret, path_for_bob)
```

And then send Bob the file `for_bob_only` (over email or any other
insecure medium).

and bob could read the secret in with:

``` r

secret <- readBin(path_for_bob, raw(), file.size(path_for_bob))
cyphr::decrypt_string(secret, pair_b)
```

    ## [1] "secret message"

As an alternative, you can “base64 encode” the bytes into something that
you can just email around:

``` r

secret_base64 <- openssl::base64_encode(secret)
secret_base64
```

    ## [1] "WAoAAAADAAQGAAADBQAAAAAFVVRGLTgAAAITAAAABAAAABgAAAAQoDcIMkhao71OGSNP6Xpg8AAAABgAAAEAtUX6/IRAKkZB6ktS8ihI9sOK73Rz+O90TMVxfRPjWM93Hav1p1EatJPYuuRVAdaZDVTZw6azCzyPYkuO41f/gGoDodjkq6AKAXy/IouIDUjlgWmry9cZXZHFOmcGpjQcNIBH4ye2btQZSxVd40WqL+LKDG9e+zuejMp+cJv0neaIE58cjsCOu2hc9jOTmU52MYSVzv7X3ZyK7PUJKzLOvRlm/ocir8q3/laNEHW58umCUl1t0Z7jZCRVz0TUq3PPNSu5H2G/oXLTfL6kxkuufnNJ2kdQr6IqQY4yErGb9a6+wm/JGdhGraj7Gt/rj7RPDgx+FPKX2MKcHA6titNJ0gAAABgAAAAQbTYNs+4tU3KGzzhCtB4NAwAAABgAAAEAjg74SS5BwkXu7qzktbF5JHdLaoxFNWu9LbVAYyBkB6zr8swtLaIHP0/UpP6L7obMwOLk2kXcb+YxlJruWi+xswwEShwcrQleAA5MQU93F2HgbmJ86eLbbmJyeZGhanU/JDGQxIWrrY58XyXhDZgqLdkHZ3W5xbrPEm8s+OutAz6tUG8HK6nM9777ZtkYkOb3PwNR8xD3FIuxCmYtdTJdHcmeY0tuzkWHpPVCa+lc7C01Z02nAFo7Oexf4nKu31yL7rwIzJXrgSF4I4YSUAcRhi83ck5F6BS47XjKPf4D413rnGo8PkOEwykEsY/OfLDCon1DsjL/DXdgE0yWDq99agAABAIAAAABAAQACQAAAAVuYW1lcwAAABAAAAAEAAQACQAAAAJpdgAEAAkAAAAHc2Vzc2lvbgAEAAkAAAAEZGF0YQAEAAkAAAAJc2lnbmF0dXJlAAAA/g=="

This can be converted back with
[`openssl::base64_decode`](https://rdrr.io/pkg/openssl/man/base64_encode.html):

``` r

identical(openssl::base64_decode(secret_base64), secret)
```

    ## [1] TRUE

Or, less compactly but also suitable for email, you might just convert
the bytes into their hex representation:

``` r

secret_hex <- sodium::bin2hex(secret)
secret_hex
```

    ## [1] "580a000000030004060000030500000000055554462d3800000213000000040000001800000010a0370832485aa3bd4e19234fe97a60f00000001800000100b545fafc84402a4641ea4b52f22848f6c38aef7473f8ef744cc5717d13e358cf771dabf5a7511ab493d8bae45501d6990d54d9c3a6b30b3c8f624b8ee357ff806a03a1d8e4aba00a017cbf228b880d48e58169abcbd7195d91c53a6706a6341c348047e327b66ed4194b155de345aa2fe2ca0c6f5efb3b9e8cca7e709bf49de688139f1c8ec08ebb685cf63393994e76318495cefed7dd9c8aecf5092b32cebd1966fe8722afcab7fe568d1075b9f2e982525d6dd19ee3642455cf44d4ab73cf352bb91f61bfa172d37cbea4c64bae7e7349da4750afa22a418e3212b19bf5aebec26fc919d846ada8fb1adfeb8fb44f0e0c7e14f297d8c29c1c0ead8ad349d200000018000000106d360db3ee2d537286cf3842b41e0d0300000018000001008e0ef8492e41c245eeeeace4b5b17924774b6a8c45356bbd2db54063206407acebf2cc2d2da2073f4fd4a4fe8bee86ccc0e2e4da45dc6fe631949aee5a2fb1b30c044a1c1cad095e000e4c414f771761e06e627ce9e2db6e62727991a16a753f243190c485abad8e7c5f25e10d982a2dd9076775b9c5bacf126f2cf8ebad033ead506f072ba9ccf7befb66d91890e6f73f0351f310f7148bb10a662d75325d1dc99e634b6ece4587a4f5426be95cec2d35674da7005a3b39ec5fe272aedf5c8beebc08cc95eb812178238612500711862f37724e45e814b8ed78ca3dfe03e35deb9c6a3c3e4384c32904b18fce7cb0c2a27d43b232ff0d7760134c960eaf7d6a000004020000000100040009000000056e616d6573000000100000000400040009000000026976000400090000000773657373696f6e00040009000000046461746100040009000000097369676e6174757265000000fe"

and the reverse with
[`sodium::hex2bin`](https://docs.ropensci.org/sodium/reference/helpers.html):

``` r

identical(sodium::hex2bin(secret_hex), secret)
```

    ## [1] TRUE

(this is somewhat less space efficient than base64 encoding.

As a final option, you can just save the secret with `saveRDS` and read
it in with `readRDS` like any other option. This will be the best route
if the secret is saved into a more complicated R object (e.g., a list or
`data.frame`).

See the other cyphr vignette
([`vignette("data", package = "cyphr")`](https://docs.ropensci.org/cyphr/articles/data.md))
for a suggested workflow for exchanging secrets within a team, and the
wrapper functions below for more convenient ways of working with
encrypted data.

**Do you already have an ssh keypair?** To find out, run

``` r

cyphr::keypair_openssl(NULL, NULL)
```

One of three things will happen:

1.  you will be prompted for your password to decrypt your private key,
    and then after entering it an object `<cyphr_keypair: openssl>` will
    be returned - you’re good to go!

2.  you were *not* prompted for your password, but got a
    `<cyphr_keypair: openssl>` object. You should consider whether this
    is appropriate and consider generating a new keypair with the
    private key encrypted. If you don’t then anyone who can read your
    private key can decrypt any message intended for you.

3.  you get an error like
    `Did not find default ssh public key at ~/.ssh/id_rsa.pub`. You need
    to create a keypair.

To create a keypair, you can use the
[`cyphr::ssh_keygen()`](https://docs.ropensci.org/cyphr/reference/ssh_keygen.md)
function as

``` r

cyphr::ssh_keygen("~/.ssh")
```

This will create the keypair as `~/.ssh/id_rsa` and `~/.ssh/id_rsa.pub`,
which is where `cyphr` will look for your keys by default. See
[`?ssh_keygen`](https://docs.ropensci.org/cyphr/reference/ssh_keygen.md)
for more information. (On Linux and macOS you might use the `ssh-keygen`
command line utility. On windows, PuTTY\` has a utility for creating
keys.)

#### `sodium`

With `sodium`, things are largely the same with the exception that there
is no standard format for saving sodium keys. The bits below use an
in-memory key (which is just a collection of bytes) but these can also
be filenames, each of which contains the contents of the key written out
with `writeBin`.

First, generate keys for Alice:

``` r

key_a <- sodium::keygen()
pub_a <- sodium::pubkey(key_a)
```

the public key is derived from the private key, and Alice can share that
with Bob. We next generate Bob’s keys

``` r

key_b <- sodium::keygen()
pub_b <- sodium::pubkey(key_b)
```

Bob would now share is public key with Alice.

If Alice wants to send a message to Bob she again uses her private key
and Bob’s public key:

``` r

pair_a <- cyphr::keypair_sodium(pub_b, key_a)
```

As above, she can now send a message:

``` r

secret <- cyphr::encrypt_string("secret message", pair_a)
secret
```

    ##  [1] 5c 36 ec 98 c1 14 d9 77 34 ea 3a 1f 84 d4 b0 21 27 a5 05 db 01 2f b3 06 2a
    ## [26] b0 75 ef 3d ed 3a 23 b9 b2 58 c0 92 14 f9 2a 38 ce bd 79 14 08 f6 aa 91 d4
    ## [51] c5 c9 02 03

Note how this line is identical to the one in the `openssl` section.

To decrypt this message, Bob would use Alice’s public key and his
private key:

``` r

pair_b <- cyphr::keypair_sodium(pub_a, key_b)
cyphr::decrypt_string(secret, pair_b)
```

    ## [1] "secret message"

## Encrypting things

Above, we used
[`cyphr::encrypt_string`](https://docs.ropensci.org/cyphr/reference/encrypt_data.md)
and
[`cyphr::decrypt_string`](https://docs.ropensci.org/cyphr/reference/encrypt_data.md)
to encrypt and decrypt a string. There are several such functions in the
package that encrypt and decrypt

- R objects `encrypt_object` / `decrypt_object` (using serialization and
  deserialization)
- strings: `encrypt_string` / `decrypt_string`
- raw vectors: `encrypt_data` / `decrypt_data`
- files: `encrypt_file` / `decrypt_file`

For this section we will just use a sodium symmetric encryption key

``` r

key <- cyphr::key_sodium(sodium::keygen())
```

For the examples below, in the case of asymmetric encryption (using
either
[`cyphr::keypair_openssl`](https://docs.ropensci.org/cyphr/reference/keypair_openssl.md)
or
[`cyphr::keypair_sodium`](https://docs.ropensci.org/cyphr/reference/keypair_sodium.md))
the sender would use their private key and the recipient’s public key
and the recipient would use the complementary key pair.

### Objects

Here’s an object to encrypt:

``` r

obj <- list(x = 1:10, y = "secret")
```

This creates a bunch of raw bytes corresponding to the data (it’s not
really possible to print this as anything nicer than bytes).

``` r

secret <- cyphr::encrypt_object(obj, key)
secret
```

    ##   [1] bb 13 41 ac b1 7c 0f 3d d9 a1 61 42 e0 c9 70 2b d2 a4 14 6d 01 eb 3f 67 be
    ##  [26] 0d 3d c0 c2 f7 d4 e3 d3 31 49 65 2b 38 28 f7 9a 41 68 e5 7c f6 af 99 de 74
    ##  [51] 02 8e 14 35 c9 e8 c9 aa b5 04 56 21 0b b7 e1 e2 02 71 6e 93 7f aa bc f0 e3
    ##  [76] 6d cf 8b 75 bf 45 ae fa ad 34 cc b8 e4 6b 9e 00 24 9f ca d7 34 e2 29 88 f7
    ## [101] 00 81 da 9c 7e 8f ac 20 da 63 63 0b fa 5c 89 c7 fa 96 22 e1 d3 45 13 06 7f
    ## [126] a5 0b 97 03 8b cc 4a 03 47 8e 86 40 37 23 b4 a1 17 ea 0b cd 55 76 e4 21 b5
    ## [151] f6 7e c8 97 a7 85 a0 58 14 6e 83 5b c2 44 3a ae c2 a7 e4 4b 70 06 43 02 1f
    ## [176] c0 f0 53 a5 ba 14 93 42 f7 ea 81 6c 7e dc b3 c1 5f 8b e6 02 78 51 11 c8 fb
    ## [201] 94 4e 9e 97 df b4 95 d0 13 f2 77 a4 68 f6 7d a9 16 d6 c3 b4 cd 61 7e 61 fa
    ## [226] ec 8d bb a2 63 ee 0e 32 45 4b 24 a5 81 a2 23 ee d5 ed 71 b2 83 14 4c f7 8d
    ## [251] 78 7f 7a 84

The data can be decrypted with the `decrypt_object` function:

``` r

cyphr::decrypt_object(secret, key)
```

    ## $x
    ##  [1]  1  2  3  4  5  6  7  8  9 10
    ## 
    ## $y
    ## [1] "secret"

Optionally, this process can go via a file, using a third argument to
the functions (note that temporary files are used here for compliance
with CRAN policies - any path may be used in practice).

``` r

path_secret <- file.path(tempdir(), "secret.rds")
cyphr::encrypt_object(obj, key, path_secret)
```

There is now a file called `secret.rds` in the temporary directory:

``` r

file.exists(path_secret)
```

    ## [1] TRUE

though it is not actually an rds file:

``` r

readRDS(path_secret)
```

    ## Error in `readRDS()`:
    ## ! unknown input format

When passed a filename (as opposed to a raw vector),
[`cyphr::decrypt_object`](https://docs.ropensci.org/cyphr/reference/encrypt_data.md)
will read the object in before decrypting it

``` r

cyphr::decrypt_object(path_secret, key)
```

    ## $x
    ##  [1]  1  2  3  4  5  6  7  8  9 10
    ## 
    ## $y
    ## [1] "secret"

### Strings

For the case of strings we can do this in a slightly more lightweight
way (the above function routes through `serialize` / `deserialize` which
can be slow and will create larger objects than using `charToRaw` /
`rawToChar`)

``` r

secret <- cyphr::encrypt_string("secret", key)
secret
```

    ##  [1] 79 1c 25 b8 33 c4 db 5e 1b 5c 03 72 cd 7f a7 f7 bb 9e 81 9a 86 ba 66 81 dd
    ## [26] dd 1b c1 69 b9 13 c0 7d b2 f2 af 58 f8 64 4e d7 d1 01 22 4b a5

and decrypt:

``` r

cyphr::decrypt_string(secret, key)
```

    ## [1] "secret"

### Plain raw data

If these are not enough for you, you can work directly with raw objects
(bunches of bytes) by using `encrypt_data`:

``` r

dat <- sodium::random(100)
dat # some random bytes
```

    ##   [1] e2 37 52 5f f7 f7 59 3b 5d 4a c8 3c dd 44 05 f2 d5 71 31 df 36 13 ba d1 f9
    ##  [26] e1 8c 7d cb e3 cb 5f 2a ee 81 08 c2 3a 93 e5 8c a0 71 7f 53 f1 21 d5 f0 d4
    ##  [51] 4d 32 a6 05 50 f3 9a e8 17 d3 32 1b 52 a8 66 f4 bd bf ef 57 3b 99 c3 39 70
    ##  [76] 4d ad 04 c6 b1 85 76 57 00 7e e2 e2 6a c5 e5 55 8a 27 4a ef 8d fe 8f 2c 7b

``` r

secret <- cyphr::encrypt_data(dat, key)
secret
```

    ##   [1] 46 78 1f be 6d 5f 8b 51 5a a9 5b d1 d2 d0 24 ee b2 42 24 70 d4 1a 16 77 c2
    ##  [26] 6d b6 11 26 a9 a4 da ea 59 b7 86 5d 04 bc 4b 34 8f d5 84 d4 8a a5 24 bc a1
    ##  [51] 15 88 8e 77 a7 83 02 16 50 52 ca b7 9d a0 bb 6a 62 5f d6 d8 81 cd a5 91 b5
    ##  [76] 96 a6 11 37 31 2d 02 cf 33 83 95 59 e2 4c c2 52 df df 1c f8 cd 68 3d ec f4
    ## [101] 34 4f c1 11 be 42 67 65 1b 6a 22 b7 d8 a3 df ec 9a 92 46 a7 01 24 c5 b5 cf
    ## [126] ae 90 38 aa 45 4b 90 0b 2b cf dc cd 03 7f eb

Decrypted data is the same as a the original data

``` r

identical(cyphr::decrypt_data(secret, key), dat)
```

    ## [1] TRUE

### Files

Suppose we have written a file that we want to encrypt to send to
someone (in a temporary directory for compliance with CRAN policies)

``` r

path_data_csv <- file.path(tempdir(), "iris.csv")
write.csv(iris, path_data_csv, row.names = FALSE)
```

You can encrypt that file with

``` r

path_data_enc <- file.path(tempdir(), "iris.csv.enc")
cyphr::encrypt_file(path_data_csv, key, path_data_enc)
```

This encrypted file can then be decrypted with

``` r

path_data_decrypted <- file.path(tempdir(), "idis2.csv")
cyphr::decrypt_file(path_data_enc, key, path_data_decrypted)
```

Which is identical to the original:

``` r

tools::md5sum(c(path_data_csv, path_data_decrypted))
```

    ##           /tmp/RtmpDAAT5a/iris.csv          /tmp/RtmpDAAT5a/idis2.csv 
    ## "5fe92fe6a2c1928ef5a67b8939fdaf8d" "5fe92fe6a2c1928ef5a67b8939fdaf8d"

## An even higher level interface for files

This is the most user-friendly way of using the package when the aim is
to encrypt and decrypt files. The package provides a pair of functions
[`cyphr::encrypt`](https://docs.ropensci.org/cyphr/reference/encrypt.md)
and
[`cyphr::decrypt`](https://docs.ropensci.org/cyphr/reference/encrypt.md)
that wrap file writing and file reading functions. In general you would
use `encrypt` when writing a file and `decrypt` when reading one.
They’re designed to be used like so:

Suppose you have a super-secret object that you want to share privately

``` r

key <- cyphr::key_sodium(sodium::keygen())
x <- list(a = 1:10, b = "don't tell anyone else")
```

If you save `x` to disk with `saveRDS` it will be readable by everyone
until it is deleted. But if you encrypted the file that `saveRDS`
produced it would be protected and only people with the key can read it:

``` r

path_object <- file.path(tempdir(), "secret.rds")
cyphr::encrypt(saveRDS(x, path_object), key)
```

(see below for some more details on how this works).

This file cannot be read with `readRDS`:

``` r

readRDS(path_object)
```

    ## Error in `readRDS()`:
    ## ! unknown input format

but if we wrap the call with `decrypt` and pass in the config object it
can be decrypted and read:

``` r

cyphr::decrypt(readRDS(path_object), key)
```

    ## $a
    ##  [1]  1  2  3  4  5  6  7  8  9 10
    ## 
    ## $b
    ## [1] "don't tell anyone else"

What happens in the call above is `cyphr` uses “non standard evaluation”
to rewrite the call above so that it becomes (approximately)

1.  use
    [`cyphr::decrypt_file`](https://docs.ropensci.org/cyphr/reference/encrypt_data.md)
    to decrypt “secret.rds” as a temporary file
2.  call `readRDS` on that temporary file
3.  delete the temporary file (even if there is an error in the above
    calls)

This non-standard evaluation breaks referential integrity (so may not be
suitable for programming). You can always do this manually with
`encrypt_file` / `decrypt_file` so long as you make sure to clean up
after yourself.

The `encrypt` function inspects the call in the first argument passed to
it and works out for the function provided (`saveRDS`) which argument
corresponds to the filename (here `"secret.rds"`). It then rewrites the
call to write out to a temporary file (using
[`tempfile()`](https://rdrr.io/r/base/tempfile.html)). Then it calls
`encrypt_file` (see below) on this temporary file to create the file
asked for (`"secret.rds"`). Then it deletes the temporary file, though
this will also happen in case of an error in any of the above.

The `decrypt` function works similarly. It inspects the call and detects
that the first argument represents the filename. It decrypts that file
to create a temporary file, and then runs `readRDS` on that file. Again
it will delete the temporary file on exit.

The functions supported via this interface are:

- `readLines` / `writeLines`
- `readRDS` / `writeRDS`
- `read` / `save`
- `read.table` / `write.table`
- `read.csv` / `read.csv2` / `write.csv`
- `read.delim` / `read.delim2`

But new functions can be added with the `rewrite_register` function. For
example, to support the excellent
[rio](https://cran.r-project.org/package=rio) package, whose `import`
and `export` functions take the filename `file` you could use:

``` r

cyphr::rewrite_register("rio", "import", "file")
cyphr::rewrite_register("rio", "export", "file")
```

now you can read and write tabular data into and out of a great many
different file formats with encryption with calls like

``` r

cyphr::encrypt(rio::export(mtcars, "file.json"), key)
cyphr::decrypt(rio::import("file.json"), key)
```

The functions above use [non standard
evaluation](http://adv-r.had.co.nz/Computing-on-the-language.md) and so
may not be suitable for programming or use in packages. An “escape
hatch” is provided via `encrypt_` and `decrypt_` where the first
argument is a quoted expression.

``` r

cyphr::encrypt_(quote(saveRDS(x, path_object)), key)
cyphr::decrypt_(quote(readRDS(path_object)), key)
```

    ## $a
    ##  [1]  1  2  3  4  5  6  7  8  9 10
    ## 
    ## $b
    ## [1] "don't tell anyone else"

## Session keys

When using `key_openssl`, `keypair_openssl`, `key_sodium`, or
`keypair_sodium` we generate something that can decrypt data. The
objects that are returned by these functions can encrypt and decrypt
data and so it is reasonable to be concerned that if these objects were
themselves saved to disk your data would be compromised.

To avoid this, `cyphr` does not store private or symmetric keys directly
in these objects but instead encrypts the sensitive keys with a
`cyphr`-specific session key that is regenerated each time the package
is loaded. This means that the objects are practically only useful
within one session, and if saved with `save.image` (perhaps
automatically at the end of a session) the keys cannot be used to
decrypt data.

To manually invalidate all keys you can use the
[`cyphr::session_key_refresh`](https://docs.ropensci.org/cyphr/reference/session_key_refresh.md)
function. For example, here is a symmetric key:

``` r

key <- cyphr::key_sodium(sodium::keygen())
```

which we can use to encrypt a secret string

``` r

secret <- cyphr::encrypt_string("my secret", key)
```

and decrypt it:

``` r

cyphr::decrypt_string(secret, key)
```

    ## [1] "my secret"

If we refresh the session key we invalidate the `key` object

``` r

cyphr::session_key_refresh()
```

and after this point the key cannot be used any further

``` r

cyphr::decrypt_string(secret, key)
```

    ## Error:
    ## ! Failed to decrypt key as session key has changed

This approach works because the package holds the session key within its
environment (in `cyphr:::session$key`) which R will not serialize. As
noted above - this approach does not prevent an attacker with the
ability to snoop on your R session from discovering your private keys or
sensitive data but it does prevent accidentally saving keys in a way
that would be useful for an attacker to use in a subsequent session.

## Further reading

- The wikipedia page on Public Key cryptography has some nice diagrams
  that explain how key and data interact
  <https://en.wikipedia.org/wiki/Public-key_cryptography>
- The vignettes in the `openssl` (`vignette(package = "openssl")`) and
  `sodium` (`vignette(package = "openssl")`) packages have explanations
  of how the tools used in `cyphr` work and interface with R.

Confused? Need help? Found a bug?

- Post an issue on the [`cyphr` issue
  tracker](https://github.com/ropensci/cyphr/issues)
- Start a discussion on the [rOpenSci discussion
  forum](https://discuss.ropensci.org/)

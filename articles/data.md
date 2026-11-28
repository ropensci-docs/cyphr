# Data Encryption

**The scenario:**

A group of people are working on a sensitive data set that for practical
reasons needs to be stored in a place that we’re not 100% happy with the
security (e.g., Dropbox), or we’re concerned that files stored in plain
text on users computers (e.g. laptops) may lead to the data being
compromised.

If the data can be stored encrypted but everyone in the group can still
read and write the data then we’ve improved the situation somewhat. But
organising for everyone to get a copy of the key to decrypt the data
files is non-trivial. The workflow described here aims to simplify this
procedure using lower-level functions in the `cyphr` package.

The general procedure is this:

1.  A person will set up a set of personal keys and a key for the data.
    The data key will be encrypted with their personal key so they have
    access to the data but nobody else does. At this point the data can
    be encrypted.

2.  Additional users set up personal keys and request access to the
    data. Anyone with access to the data can grant access to anyone
    else.

Before doing any of this, everyone needs to have ssh keys set up. By
default the package will use your ssh keys found at “~/.ssh”; see the
main package vignette for how to use this.

For clarity here we will generate two sets of key pairs for two actors
Alice and Bob:

``` r

path_key_alice <- cyphr::ssh_keygen(password = FALSE)
path_key_bob <- cyphr::ssh_keygen(password = FALSE)
```

These would ordinarily be on different machines (nobody has access to
anyone else’s private key) and they would be password protected. In the
function calls below, all the `path_user` arguments would be omitted.

We’ll store data in the directory `data`; at present there is nothing
there (this is in a temporary directory for compliance with CRAN
policies but would ordinarily be somewhere persistent and under version
control ideally).

``` r

data_dir <- file.path(tempdir(), "data")
dir.create(data_dir)
dir(data_dir)
```

    ## character(0)

**First**, create a personal set of keys. These will be shared across
all projects and stored away from the data. Ideally one would do this
with `ssh-keygen` at the command line, following one of the many guides
available. A utility function `ssh_keygen` (which simply calls
`ssh-keygen` for you) is available in this package though. You will need
to generate a key on each computer you want access from. Don’t copy the
key around. If you lose your user key you will lose access to the data!

**Second**, create a key for the data and encrypt that key with your
personal key. Note that the data key is never stored directly - it is
always stored encrypted by a personal key.

``` r

cyphr::data_admin_init(data_dir, path_user = path_key_alice)
```

    ## Generating data key

    ## Authorising ourselves

    ## Adding key 9a:74:95:a1:a2:03:21:52:d6:ac:46:25:ef:c5:7c:08:39:89:9a:e7:8a:85:c3:ba:7b:34:ec:46:bf:ad:0a:8a
    ##   user: root
    ##   host: b958d73563e0
    ##   date: 2026-11-28 09:40:34.578191

    ## Verifying

The data key is very important. If it is deleted, then the data cannot
be decrypted. So do not delete the directory `data_dir/.cyphr`! Ideally
add it to your version control system so that it cannot be lost. Of
course, if you’re working in a group, there are multiple copies of the
data key (each encrypted with a different person’s personal key) which
reduces the chance of total loss.

This command can be run multiple times safely; if it detects it has been
rerun and the data key will not be regenerated.

``` r

cyphr::data_admin_init(data_dir, path_user = path_key_alice)
```

    ## Already set up at /tmp/Rtmp4VBqqH/data

    ## Verifying

**Third**, you can add encrypted data to the directory (or to anywhere
really). When run, `cyphr::config_data` will verify that it can actually
decrypt things.

``` r

key <- cyphr::data_key(data_dir, path_user = path_key_alice)
```

This object can be used with all the `cyphr` functions (see the “cyphr”
vignette;
[`vignette("cyphr")`](https://docs.ropensci.org/cyphr/articles/cyphr.md))

``` r

filename <- file.path(data_dir, "iris.rds")
cyphr::encrypt(saveRDS(iris, filename), key)
dir(data_dir)
```

    ## [1] "iris.rds"

The file is encrypted and so cannot be read with `readRDS`:

``` r

readRDS(filename)
```

    ## Error in `readRDS()`:
    ## ! unknown input format

But we can decrypt and read it:

``` r

head(cyphr::decrypt(readRDS(filename), key))
```

    ##   Sepal.Length Sepal.Width Petal.Length Petal.Width Species
    ## 1          5.1         3.5          1.4         0.2  setosa
    ## 2          4.9         3.0          1.4         0.2  setosa
    ## 3          4.7         3.2          1.3         0.2  setosa
    ## 4          4.6         3.1          1.5         0.2  setosa
    ## 5          5.0         3.6          1.4         0.2  setosa
    ## 6          5.4         3.9          1.7         0.4  setosa

**Fourth**, have someone else join in. Recall that to simulate another
person here, I’m going to pass an argument `path_user = path_key_bob`
though to the functions. This contains the path to “Bob”’s ssh keypair.
If run on an actually different computer this would not be needed; this
is just to simulate two users in a single session for this vignette (see
minimal example below where this is simulated). Again, typically this
user would also not use the
[`cyphr::ssh_keygen`](https://docs.ropensci.org/cyphr/reference/ssh_keygen.md)
function but use the `ssh-keygen` command from their shell.

We’re going to assume that the user can read and write to the data. This
is the case for my use case where the data are stored on dropbox and
will be the case with GitHub based distribution, though there would be a
pull request step in here.

This user cannot read the data, though trying to will print a message
explaining how you might request access:

``` r

key_bob <- cyphr::data_key(data_dir, path_user = path_key_bob)
```

But `bob` is your collaborator and needs access! What they need to do is
run:

``` r

cyphr::data_request_access(data_dir, path_user = path_key_bob)
```

    ## A request has been added

    ## Email someone with access to add you
    ## 
    ##     hash: 11:48:9c:f1:cc:11:96:13:d2:eb:4b:53:ac:f1:9f:d2:32:11:f2:43:32:94:9a:c0:f6:8d:13:86:12:e9:1e:ad
    ## 
    ## If you are using git, you will need to commit and push first:
    ## 
    ##     git add .cyphr
    ##     git commit -m "Please add me to the dataset"
    ##     git push

(again, ordinarily you would not need the `bob` bit here)

The user should the send an email to someone with access and quote the
hash in the message above.

**Fifth**, back on the first computer we can authorise the second user.
First, see who has requested access:

``` r

req <- cyphr::data_admin_list_requests(data_dir)
req
```

    ## 1 key:
    ##   11:48:9c:f1:cc:11:96:13:d2:eb:4b:53:ac:f1:9f:d2:32:11:f2:43:32:94:9a:c0:f6:8d:13:86:12:e9:1e:ad
    ##     user: root
    ##     host: b958d73563e0
    ##     date: 2026-11-28 09:40:34.920204

We can see the same hash here as above
(`11489cf1cc119613d2eb4b53acf19fd23211f24332949ac0f68d138612e91ead`)

…and then grant access to them with the
[`cyphr::data_admin_authorise`](https://docs.ropensci.org/cyphr/reference/data_admin.md)
function.

``` r

cyphr::data_admin_authorise(data_dir, yes = TRUE, path_user = path_key_alice)
```

    ## There is 1 request for access

    ## Adding key 11:48:9c:f1:cc:11:96:13:d2:eb:4b:53:ac:f1:9f:d2:32:11:f2:43:32:94:9a:c0:f6:8d:13:86:12:e9:1e:ad
    ##   user: root
    ##   host: b958d73563e0
    ##   date: 2026-11-28 09:40:34.920204

    ## Added 1 key

    ## If you are using git, you will need to commit and push:
    ## 
    ##     git add .cyphr
    ##     git commit -m "Authorised root"
    ##     git push

If you do not specify `yes = TRUE` will prompt for confirmation at each
key added.

This has cleared the request queue:

``` r

cyphr::data_admin_list_requests(data_dir)
```

    ## (empty)

and added it to our set of keys:

``` r

cyphr::data_admin_list_keys(data_dir)
```

    ## 2 keys:
    ##   11:48:9c:f1:cc:11:96:13:d2:eb:4b:53:ac:f1:9f:d2:32:11:f2:43:32:94:9a:c0:f6:8d:13:86:12:e9:1e:ad
    ##     user: root
    ##     host: b958d73563e0
    ##     date: 2026-11-28 09:40:34.920204
    ##   9a:74:95:a1:a2:03:21:52:d6:ac:46:25:ef:c5:7c:08:39:89:9a:e7:8a:85:c3:ba:7b:34:ec:46:bf:ad:0a:8a
    ##     user: root
    ##     host: b958d73563e0
    ##     date: 2026-11-28 09:40:34.578191

**Finally**, as soon as the authorisation has happened, the user can
encrypt and decrypt files:

``` r

key_bob <- cyphr::data_key(data_dir, path_user = path_key_bob)
head(cyphr::decrypt(readRDS(filename), key_bob))
```

    ##   Sepal.Length Sepal.Width Petal.Length Petal.Width Species
    ## 1          5.1         3.5          1.4         0.2  setosa
    ## 2          4.9         3.0          1.4         0.2  setosa
    ## 3          4.7         3.2          1.3         0.2  setosa
    ## 4          4.6         3.1          1.5         0.2  setosa
    ## 5          5.0         3.6          1.4         0.2  setosa
    ## 6          5.4         3.9          1.7         0.4  setosa

## Minimal example

As above, but with less discussion:

Setup, on Alice’s computer:

``` r

cyphr::data_admin_init(data_dir, path_user = path_key_alice)
```

    ## Generating data key

    ## Authorising ourselves

    ## Adding key 9a:74:95:a1:a2:03:21:52:d6:ac:46:25:ef:c5:7c:08:39:89:9a:e7:8a:85:c3:ba:7b:34:ec:46:bf:ad:0a:8a
    ##   user: root
    ##   host: b958d73563e0
    ##   date: 2026-11-28 09:40:35.164505

    ## Verifying

Get the data key key:

``` r

key <- cyphr::data_key(data_dir, path_user = path_key_alice)
```

Encrypt a file:

``` r

cyphr::encrypt(saveRDS(iris, filename), key)
```

Request access, on Bob’s computer:

``` r

hash <- cyphr::data_request_access(data_dir, path_user = path_key_bob)
```

    ## A request has been added

    ## Email someone with access to add you
    ## 
    ##     hash: 11:48:9c:f1:cc:11:96:13:d2:eb:4b:53:ac:f1:9f:d2:32:11:f2:43:32:94:9a:c0:f6:8d:13:86:12:e9:1e:ad
    ## 
    ## If you are using git, you will need to commit and push first:
    ## 
    ##     git add .cyphr
    ##     git commit -m "Please add me to the dataset"
    ##     git push

Alice authorises this request::

``` r

cyphr::data_admin_authorise(data_dir, yes = TRUE, path_user = path_key_alice)
```

    ## There is 1 request for access

    ## Adding key 11:48:9c:f1:cc:11:96:13:d2:eb:4b:53:ac:f1:9f:d2:32:11:f2:43:32:94:9a:c0:f6:8d:13:86:12:e9:1e:ad
    ##   user: root
    ##   host: b958d73563e0
    ##   date: 2026-11-28 09:40:35.272359

    ## Added 1 key

    ## If you are using git, you will need to commit and push:
    ## 
    ##     git add .cyphr
    ##     git commit -m "Authorised root"
    ##     git push

Bob can get the data key:

``` r

key <- cyphr::data_key(data_dir, path_user = path_key_bob)
```

Bob can read the secret data:

``` r

head(cyphr::decrypt(readRDS(filename), key))
```

    ##   Sepal.Length Sepal.Width Petal.Length Petal.Width Species
    ## 1          5.1         3.5          1.4         0.2  setosa
    ## 2          4.9         3.0          1.4         0.2  setosa
    ## 3          4.7         3.2          1.3         0.2  setosa
    ## 4          4.6         3.1          1.5         0.2  setosa
    ## 5          5.0         3.6          1.4         0.2  setosa
    ## 6          5.4         3.9          1.7         0.4  setosa

## Details & disclosure

Encryption does not work through security through obscurity; it works
because we can rely on the underlying maths enough to be open about how
things are stored and where.

Most encryption libraries require some degree of security in the
underlying software. Because of the way R works this is very difficult
to guarantee; it is trivial to rewrite code in running packages to skip
past verification checks. So this package is *not* designed to (or able
to) avoid exploits in your running code; an attacker could intercept
your private keys, the private key to the data, or skip the verification
checks that are used to make sure that the keys you load are what they
say they are. However, the *data* are safe; only people who have keys to
the data will be able to read it.

`cyphr` uses two different encryption algorithms; it uses RSA encryption
via the `openssl` package for user keys, because there is a common file
format for these keys so it makes user configuration easier. It uses the
modern sodium package (and through that the libsodium library) for data
encryption because it is very fast and simple to work with. This does
leave two possible points of weakness as a vulnerability in either of
these libraries could lead to an exploit that could allow decryption of
your data.

Each user has a public/private key pair. Typically this is in
`~/.ssh/id_rsa.pub` and `~/.ssh/id_rsa`, and if found these will be
used. Alternatively the location of the keypair can be stored elsewhere
and pointed at with the `USER_KEY` or `USER_PUBKEY` environment
variables. The key may be password protected (and this is recommended!)
and the password will be requested without ever echoing it to the
terminal.

The data directory has a hidden directory `.cyphr` in it.

``` r

dir(data_dir, all.files = TRUE, no.. = TRUE)
```

    ## [1] ".cyphr"   "iris.rds"

This does not actually need to be stored with the data but it makes
sense to (there are workflows where data is stored remotely where
storing this directory might make sense). The “keys” directory contains
a number of files; one for each person who has access to the data.

``` r

dir(file.path(data_dir, ".cyphr", "keys"))
```

    ## [1] "11489cf1cc119613d2eb4b53acf19fd23211f24332949ac0f68d138612e91ead"
    ## [2] "9a7495a1a2032152d6ac4625efc57c0839899ae78a85c3ba7b34ec46bfad0a8a"

``` r

names(cyphr::data_admin_list_keys(data_dir))
```

    ## [1] "11489cf1cc119613d2eb4b53acf19fd23211f24332949ac0f68d138612e91ead"
    ## [2] "9a7495a1a2032152d6ac4625efc57c0839899ae78a85c3ba7b34ec46bfad0a8a"

(the file `test` is a small file encrypted with the data key used to
verify everything is working OK).

Each file is stored in RDS format and is a list with elements:

- user: the reported user name of the person who created request for
  data
- host: the reported computer name
- date: the time the request was generated
- pub: the RSA public key of the user
- key: the data key, encrypted with the user key. Without the private
  key, this cannot be used. With the user’s private key this can be used
  to generate the symmetric key to the data.

``` r

h <- names(cyphr::data_admin_list_keys(data_dir))[[1]]
readRDS(file.path(data_dir, ".cyphr", "keys", h))
```

    ## $user
    ## [1] "root"
    ## 
    ## $host
    ## [1] "b958d73563e0"
    ## 
    ## $date
    ## [1] "2026-11-28 09:40:35 UTC"
    ## 
    ## $pub
    ## [2048-bit rsa public key]
    ## md5: 9e637294ba4cdf0f86eb4f37d34e113a
    ## sha256: 11489cf1cc119613d2eb4b53acf19fd23211f24332949ac0f68d138612e91ead
    ## 
    ## $key
    ##   [1] 99 5b 5f 14 dd 8d 83 db 88 34 52 cd 2f 03 4a d0 59 ae 20 24 c6 93 58 27 12
    ##  [26] f7 fa 14 b8 8e 88 a1 26 ee 75 f6 55 dd ef 29 8f 98 de 0f 0f e4 d6 72 6e fc
    ##  [51] 34 e3 74 28 25 d0 ba 38 04 5e 67 21 b8 41 87 f9 bb e8 37 c2 94 b2 89 05 c7
    ##  [76] 47 ba 8e 4d 37 62 94 6b 18 01 fb 21 67 0b 10 46 a8 7e 4c 49 30 63 78 bb 3b
    ## [101] e7 0e 25 45 13 f1 0e 68 6d e9 7b 91 30 93 01 3c c6 51 9a 62 ef 4a 2b d6 e5
    ## [126] eb b3 13 dc e1 b3 88 2a f1 ab f9 d1 1c f3 86 2d 68 f7 f6 94 d7 e0 2e a4 77
    ## [151] 4a e5 35 0a 92 84 a5 b6 43 f8 88 1f 37 df 8b 0f a3 d3 0c cc 3b a0 a4 7b de
    ## [176] 59 ae 2d ba 6c 37 cc 0a 6c 0d 7a 51 6b eb 71 7b e3 c9 82 28 28 3b 1f 57 83
    ## [201] 49 13 d9 d1 51 68 81 a1 d8 78 87 db 9c 47 1e 8c 2d 11 dc 5c 64 72 95 09 69
    ## [226] fd d7 b0 6f 00 50 17 be 92 a8 f8 73 c6 af 92 34 b1 16 ed 58 dc 40 6e 1e 7c
    ## [251] 2c ae 85 a8 06 b9

You can see that the hash of the public key is the same as name of the
stored file here (which is used to prevent collisions when multiple
people request access at the same time).

``` r

h
```

    ## [1] "11489cf1cc119613d2eb4b53acf19fd23211f24332949ac0f68d138612e91ead"

When a request is posted it is an RDS file with all of the above except
for the `key` element, which is added during authorisation.

(Note that the verification relies on the package code not being
attacked, and given R’s highly dynamic nature an attacker could easily
swap out the definition for the verification function with something
that always returns `TRUE`.)

When an authorised user creates the `data_key` object (which allows
decryption of the data) `secret` will:

- read their private user key (probably from `~/.ssh/id_rsa`)
- read the encrypted data key from the data directory (the `$key`
  element from the list above).
- decrypt this data key using their user key to yield the the data
  symmetric key.

## Limitations

In the Dropbox scenario, non-password protected keys will afford only
limited protection. This is because even though the keys and data are
stored separately on Dropbox, they will be in the same place on a local
computer; if that computer is lost then the only thing preventing an
attacker recovering the data is security through obscurity (the data
would appear to be random junk but they will be able to run your
analysis scripts as easily as you can). Password protected keys will
improve this situation considerably as without a password the data
cannot be recovered.

The data is not encrypted during a running R session. R allows arbitrary
modification of code at runtime so this package provides no security
from the point where the data can be decrypted. If your computer was
compromised then stealing the data while you are running R should be
assumed to be straightforward.

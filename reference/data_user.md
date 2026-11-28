# User commands

User commands

## Usage

``` r
data_request_access(path_data = NULL, path_user = NULL, quiet = FALSE)

data_key(
  path_data = NULL,
  path_user = NULL,
  test = TRUE,
  quiet = FALSE,
  cache = TRUE
)
```

## Arguments

- path_data:

  Path to the data. If not given, then we look recursively down below
  the working directory for a ".cyphr" directory, and use that as the
  data directory.

- path_user:

  Path to the directory with your user key. Usually this can be omitted.
  This argument is passed in as both `pub` and `key` to
  [`keypair_openssl()`](https://docs.ropensci.org/cyphr/reference/keypair_openssl.md).
  Briefly, if this argument is not given we look at the environment
  variables `USER_PUBKEY` and `USER_KEY` - if set then these must refer
  to path of your public and private keys. If these environment
  variables are not set then we fall back on `~/.ssh/id_rsa.pub` and
  `~/.ssh/id_rsa`, which should work in most environments.
  Alternatively, provide a path to a directory where the file
  `id_rsa.pub` and `id_rsa` can be found.

- quiet:

  Suppress printing of informative messages.

- test:

  Test that the encryption is working? (Recommended)

- cache:

  Cache the key within the session. This will be useful if you are using
  ssh keys that have passwords, as if the key is found within the cache,
  then you will not have to re-enter your password. Using
  `cache = FALSE` neither looks for the key in the cache, nor saves it.

## Examples

``` r

# The workflow here does not really lend itself to an example,
# please see the vignette.

# Suppose that Alice has created a data directory:
path_alice <- tempfile()
cyphr::ssh_keygen(path_alice, password = FALSE)
path_data <- tempfile()
dir.create(path_data, FALSE, TRUE)
cyphr::data_admin_init(path_data, path_user = path_alice)
#> Generating data key
#> Authorising ourselves
#> Adding key d5:b3:2f:bc:bc:9e:08:08:9f:4f:70:ad:30:6a:05:38:3d:78:f0:3e:f7:78:41:4d:f7:3d:47:c4:5c:54:6d:b4
#>   user: root
#>   host: b958d73563e0
#>   date: 2026-11-28 09:40:27.105458
#> Verifying

# If Bob can also write to the data directory (e.g., it is a
# shared git repo, on a shared drive, etc), then he can request
# access
path_bob <- tempfile()
cyphr::ssh_keygen(path_bob, password = FALSE)
hash <- cyphr::data_request_access(path_data, path_user = path_bob)
#> A request has been added
#> Email someone with access to add you
#> 
#>     hash: 19:df:4e:f1:c4:45:c5:60:c9:b5:4d:e4:5d:f1:b1:b1:e3:d3:42:04:ff:c4:d9:2d:54:9f:66:4a:98:0d:78:af
#> 
#> If you are using git, you will need to commit and push first:
#> 
#>     git add .cyphr
#>     git commit -m "Please add me to the dataset"
#>     git push

# Alice can authorise Bob
cyphr::data_admin_authorise(path_data, path_user = path_alice, yes = TRUE)
#> There is 1 request for access
#> Adding key 19:df:4e:f1:c4:45:c5:60:c9:b5:4d:e4:5d:f1:b1:b1:e3:d3:42:04:ff:c4:d9:2d:54:9f:66:4a:98:0d:78:af
#>   user: root
#>   host: b958d73563e0
#>   date: 2026-11-28 09:40:27.183286
#> Added 1 key
#> If you are using git, you will need to commit and push:
#> 
#>     git add .cyphr
#>     git commit -m "Authorised root"
#>     git push

# After which Bob can get the data key
cyphr::data_key(path_data, path_user = path_bob)
#> <cyphr_key: sodium>

# See the vignette for more details.  This is not the best medium
# to explore this.

# Cleanup
unlink(path_alice, recursive = TRUE)
unlink(path_bob, recursive = TRUE)
unlink(path_data, recursive = TRUE)
```

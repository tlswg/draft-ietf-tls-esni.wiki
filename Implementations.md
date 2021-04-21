# Implementations

## [Cloudflare Go](https://github.com/cloudflare/go)

- Language: Go
- Version: draft-10
- Roles: client, server, library
- Public server:
  - [crypto.cloudflare.com](https://crypto.cloudflare.com/cdn-cgi/trace): This returns a field series of key-value pairs, one of them being "sni={plaintext|off|encrypted}". The value for this field is "encrypted" if ECH was used, and "plaintext" or "off" otherwise. 

## [BoringSSL](https://boringssl.googlesource.com/boringssl/)

- Language: C/C++
- Version: draft-09
- Roles: server
- Public server: N/A

# Old implementation pointers

- https://github.com/cloudflare/go/pull/30
- https://boringssl-review.googlesource.com/c/boringssl/+/40204 and https://boringssl-review.googlesource.com/c/boringssl/+/42984
- https://github.com/ctz/rustls/pull/318
- https://github.com/sftcd/openssl/tree/master/esnistuff
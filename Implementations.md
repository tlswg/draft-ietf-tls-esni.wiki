Known implementations:

- https://github.com/cloudflare/go/pull/30
- https://boringssl-review.googlesource.com/c/boringssl/+/40204 and https://boringssl-review.googlesource.com/c/boringssl/+/42984
- https://github.com/ctz/rustls/pull/318
- https://github.com/sftcd/openssl/tree/master/esnistuff

Test servers:

- [crypto.cloudflare.com](https://crypto.cloudflare.com/cdn-cgi/trace): This returns a field series of key-value pairs, one of them being "sni={plaintext|off|encrypted}". The value for this field is "encrypted" if ECH was used, and "plaintext" or "off" otherwise. 
# Implementations 

## [Cloudflare Go](https://github.com/cloudflare/go) 

- Language: Go 
- Version: draft-10 
- Roles: client, server, library 
- Public server: 
  - [crypto.cloudflare.com/cdn-cgi/trace](https://crypto.cloudflare.com/cdn-cgi/trace): This returns a field series of key-value pairs, one of them being "sni={plaintext|off|encrypted}". The value for this field is "encrypted" if ECH was used, and "plaintext" or "off" otherwise. 

## [BoringSSL](https://boringssl.googlesource.com/boringssl/) 

- Language: C/C++ 
- Version: draft-13 
- Roles: client, server 
- Public server: N/A 

## [Conscrypt client using boringssl](https://gitlab.com/eighthave/conscrypt)

- Language: Java, C/C++ (JNI "glue")
- Version: draft-13
- Roles: client
- Public server: N/A 
- This is a [defo.ie](https://defo.ie/) project production, as is the OpenSSL fork below.

## [OpenSSL fork](https://github.com/sftcd/openssl) 

- Language: C, some ancient 
- Version: draft-13 (draft-10 still supported in this branch)
- Roles: client, server, library 
- Clients 
   - OpenSSL ``s_client`` - "built-in" openssl test client 
   - curl: 
      - [code](https://github.com/niallor/curl/tree/draft-13a)
      - [HOWTO](https://github.com/sftcd/openssl/blob/ECH-draft-13a/esnistuff/building-curl-openssl-with-ech.md)
- Public servers - all deployed on different ports of 
[defo.ie](https://defo.ie), 
   none with a particular claim to stability:-) 
   - [OpenSSL ``s_server``](https://github.com/sftcd/openssl/blob/ECH-draft-13a/esnistuff/)
     - [deployment](https://draft-10.esni.defo.ie:8413/stats) 
     - [deployment that forces HRR by only supporting p384](https://draft-10.esni.defo.ie:8414/stats) 
     - [code](https://github.com/sftcd/openssl/blob/ECH-draft-13a/)
   - [lighttpd](https://github.com/sftcd/openssl/blob/ECH-draft-13a/esnistuff/lighttpd.md) 
     - [deployment](https://draft-10.esni.defo.ie:9413/) 
     - [code](https://github.com/gstrauss/lighttpd1.4/tree/ECH-experimental) 
   - [nginx](https://github.com/sftcd/openssl/blob/ECH-draft-13a/esnistuff/nginx.md) 
     - [deployment](https://draft-10.esni.defo.ie:10413/) 
     - [code](https://github.com/sftcd/nginx) 
   - [apache2](https://github.com/sftcd/openssl/blob/ECH-draft-13a/esnistuff/apache2.md) 
     - [deployment](https://draft-10.esni.defo.ie:11413) 
     - [code](https://github.com/sftcd/httpd) 
   - [haproxy](https://github.com/sftcd/openssl/blob/ECH-draft-13a/esnistuff/haproxy.md) 
     - [shared-mode deployment](https://draft-13.esni.defo.ie:12413/)
     - [split-mode deployment](https://draft-13.esni.defo.ie:12414/)
     - [code](https://github.com/sftcd/haproxy/tree/ECH-experimental) 

# Old implementation pointers 

- https://github.com/cloudflare/go/pull/30 
- https://boringssl-review.googlesource.com/c/boringssl/+/40204 and https://boringssl-review.googlesource.com/c/boringssl/+/42984 
- https://github.com/ctz/rustls/pull/318 
- https://github.com/sftcd/openssl/tree/ESNI-and-ECH/esnistuff
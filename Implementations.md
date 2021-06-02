# Implementations 

## [Cloudflare Go](https://github.com/cloudflare/go) 

- Language: Go 
- Version: draft-10 
- Roles: client, server, library 
- Public server: 
  - [crypto.cloudflare.com/cdn-cgi/trace](https://crypto.cloudflare.com/cdn-cgi/trace): This returns a field series of key-value pairs, one of them being "sni={plaintext|off|encrypted}". The value for this field is "encrypted" if ECH was used, and "plaintext" or "off" otherwise. 

## [BoringSSL](https://boringssl.googlesource.com/boringssl/) 

- Language: C/C++ 
- Version: draft-09 
- Roles: server 
- Public server: N/A 


## [OpenSSL fork](https://github.com/sftcd/openssl) 

- Language: C, some ancient 
- Version: draft-10 
- Roles: client, server, library 
- Clients 
   - OpenSSL ``s_client`` - "built-in" openssl test client 
   - [curl](https://github.com/niallor/curl/) 
- Public servers - all deployed on different ports of 
[defo.ie](https://defo.ie), 
   none with a particular claim to stability:-) 
   - [OpenSSL ``s_server``](https://github.com/sftcd/openssl/blob/ECH_UPFRONT_DEC/esnistuff/)
     - [deployment](https://draft-10.esni.defo.ie:8410/stats) 
     - code, "built-in", as above 
   - [lighttpd](https://github.com/sftcd/openssl/blob/ECH_UPFRONT_DEC/esnistuff/lighttpd.md) 
     - [deployment](https://draft-10.esni.defo.ie:9410/) 
     - [code](https://github.com/gstrauss/lighttpd1.4/tree/ECH-experimental) 
   - [nginx](https://github.com/sftcd/openssl/blob/ECH_UPFRONT_DEC/esnistuff/nginx.md) 
     - [deployment](https://draft-10.esni.defo.ie:10410/) 
     - [code](https://github.com/sftcd/nginx) 
   - [apache2](https://github.com/sftcd/openssl/blob/ECH_UPFRONT_DEC/esnistuff/apache2.md) 
     - [deployment](https://draft-10.esni.defo.ie:11410) 
     - [code](https://github.com/sftcd/httpd) 
   - [haproxy](https://github.com/sftcd/openssl/blob/ECH_UPFRONT_DEC/esnistuff/haproxy.md) 
     - deployment: TBD 
     - [code](https://github.com/sftcd/haproxy/tree/ECH-experimental) 

# Old implementation pointers 

- https://github.com/cloudflare/go/pull/30 
- https://boringssl-review.googlesource.com/c/boringssl/+/40204 and https://boringssl-review.googlesource.com/c/boringssl/+/42984 
- https://github.com/ctz/rustls/pull/318 
- https://github.com/sftcd/openssl/tree/ESNI-and-ECH/esnistuff
# Welcome to the Security wiki! 

Let's explore on the following security topics:
## Protocols/Standards:
* Kerberos
* LTPA
* SAML
* HSM, Network HSM
* LDAP
* Kerberos - KDC, keytab 
* SSH protocol
* ICAP - anti virus scanner
* WSSec standards
* OAuth
* OpenID Connect
* Basic auth 

Concepts:
* HTML Form login 
* CORS
* HTTP headers
* Cache headers
* Cookie (set cookie)
* security-policy header
* content type
* Nonce
* caching policies
* Password alias
* Crypto bin
* Cookie attributes:
    * Domain, path, secure, HTTPOnly, Max-age, Expires, 

## Encryption (JSON)
* Serialization: compact, Flattedned JSON, General JSON
* Algorithm: A128-CBC-HS256, A128GCM, A192CBC-HS384, A192GCM, A256CBS-HS512, A256GCM
* JWE Header  
    * protected/unprotected
    * JWE Recipient
    * Algorithms: A128KW, A192KW, A256KW, dir, RSA-OAEP-256, RSA-OAEP, RSA1_5, 
    * unprotected header
JOSE header:
## Encryption (XML)
* Encryption Key type: Ephemeral key transported by asymmetric algorithm, Ephemeral key wrapped in a symmetric key, use symmetric key directly
* Symmetric encryption algorithm: 3DES-CBC, AES128-CBC, AES192-CBC, A256-CBS
* Key Transport algorithm : rsa-pkcs1, rsa-oaep

## Signature (JSON)
* Serialization: compact, Flattedned JSON, General JSON
* JWS algorithms: (Signing algorithms) - HS*, ES*, PS*, RS*
* Protected header/unprotected header
## Signtature (XML)
* RSA signing algorithms: dsa, rsa, rsa-md5, rsa-ripemd160-2010, rsa-ripemd160, rsa-sha256, rsa-sha384, rsa-sha512, rsa
* X509 token type: PKCS7, PKIPath, X.509
* Canonicalization algorithm : Exclusive XML cananicalization and with comments
* Message digest algorithms: md5, ripemd160, sha1, sha224, sha256, sha384, sha512
* Token reference mechanism - key identifier, ThumbprintSHA!, x509IssuerSerial
* HMAC signing algorithm: hmac-md5, hmac-ripemd160, hmac-sha1, hmac-sha224, hmac-sha256, hmac-sha384, hmac-sha512
(symmetric key type - encryptedKeySha1)


## Decryption (XML)
* permitted bulk encryption algorithm:  3DES-CBC, AES128-CBC, AES192-CBC, A256-CBS
* permitted symmetric key encryption algorithm:  kw-tripledes, kw-aes128, kw-aes192, kw-aes-256
* permitted Asymmetric key encryption algorithm: rsa-pkcs1, rsa-oaep
JWT: 
Encryption algorithm: A128-CBC-HS256, A128GCM, A192CBC-HS384, A192GCM, A256CBS-HS512, A256GCM
 key management aglorithms : A128KW, A192KW, A256KW, dir, RSA-OAEP-256, RSA-OAEP, RSA1_5, 

## TLS/SSL:
protocols - sslv3, tls 1.0. tls 1.1, tls 1.2. (tls 1.3 - future)
ciphers:  various ciphers
Elliptic curves
Session caching  (enable) -timeout and size 
Renegotiation (session resumption)
Compression

## SSH:
* ciphers
* Key exchange algorithms
* Message authentication codes

## Certificates:
* X509 certs,
* CRL
* PKIX
* Immediate issuer
* SNI
* SSL/TLS transport protocol  - versions and limitations with each version
* PEM vs, CER vs JWK, key set
* Certificate extensions
* Intermediate CA certificates, certificate Authority
* RSA key lengths = 1024, 2048, 4096 - pros and cons of different key lengths
* OpenSSH public key format used in authorized_keys files
Encoding:
DER encoding

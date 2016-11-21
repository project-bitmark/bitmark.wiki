# Bitmark Passport


![Bitmark Passport](http://www.bitmark.io/wp-content/uploads/2015/10/blockchain_passport-1200x675.png "Bitmark Passport")


## Introduction

Bitmark passport is a decentralized Web 3.0 Identity that is controlled by the user.  It is based on the [WebID specification](https://www.w3.org/2005/Incubator/webid/spec/identity/) but can extend beyond HTTP URIs to include, phone, email. irc, public keys, certificates and many other identity systems.  All eco systems are linked together via the Profile document.

## Authentication

Many different types of authentication are supported as listed below.

### 1. WebID TLS

[WebID TLS](https://www.w3.org/2005/Incubator/webid/spec/tls/) is a strong authentication protocol based on X.509.  It has the advantage of strong private keys controlled by the user, and is compatible with all modern browsers.  It is the first auth method supported by bitmark passport, but there will be many more.

#### Generating a key pair

Key pairs are typically based on 2048 bit RSA keys that live inside an X.509 certificate.  Most identity providers allow generation of a key pair or it can be done manually.

openssl can also be used to create a key pair

http://stackoverflow.com/questions/21488845/how-can-i-generate-a-self-signed-certificate-with-subjectaltname-using-openssl

Commands:

openssl genrsa -out private.key 2048

openssl req -new -x509 -key private.key -sha256 -out certificate.pem -days 36500

openssl pkcs12 -export -out certificate.p12 -inkey private.key -in certificate.pem -certfile certificate.pem

Add to public key to homepage as per webid spec

## Additional fields

* Name (recommended)
* email (optional)
* Social network accounts (optional)
* Public key (recommended)
* Crypto addresses (optional)
* QR Code (generated)

### Ideas

What we can do is take a hash of the canonical form of certain fields (ie public key) and put it in the block chain.  If the user wants.  This gives a proof of longevity.  The older the ID is a vector for reputation.

Could even do a proof of burn, to protect against sock puppets.

## Identity Providers

Currently recommended Identity Providers:
* https://databox.me/ (MIT) ([source code](https://github.com/solid/node-solid-server))
* https://github.com/project-bitmark/node-solid-server

## Related Links
* https://www.linkedin.com/pulse/verifiable-identity-controlled-you-web-scale-kingsley-uyi-idehen
* https://github.com/WebOfTrustInfo/rebooting-the-web-of-trust-fall2016/#topics--advance-readings
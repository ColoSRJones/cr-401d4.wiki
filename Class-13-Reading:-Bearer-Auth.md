# Bearer Authorization

# [INTRO to JWT](https://jwt.io/introduction/)

## What is JSON Web Token?

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.


# [ARE JWTS SECURE?](https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure)

JWTs can be either signed, encrypted or both. If a token is signed, but not encrypted, everyone can read the contents of the token, but when you don't know the private key, you can't change it. Otherwise, the receiver will notice that the signature won't match anymore.

 npm install jsonwebtoken
# Android Auto projection identities

- [Android Auto](android-auto/) · [latest](android-auto/latest/)
- [Desktop Head Unit](dhu/) · [latest](dhu/latest/)

Each version contains `certificate.pem`, its matching `private-key.pem`, and `metadata.json`.

If your client requires a single PKCS#12 (`.p12`) file rather than separate PEM files, combine them using OpenSSL:

```bash
openssl pkcs12 -export -out carservice.p12 -inkey private-key.pem -in certificate.pem
```

*When prompted, enter a simple export password (e.g., `1234`), as some Android keystores reject passwordless `.p12` files.*

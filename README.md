# Android Auto projection identities

- [Android Auto](android-auto/) · [latest](android-auto/latest/)
- [Desktop Head Unit](dhu/) · [latest](dhu/latest/)

Each version contains `certificate.pem`, its matching `private-key.pem`, and `metadata.json`.

If your client requires a single PKCS#12 (`.p12`) file rather than separate PEM files, combine them using OpenSSL.

> **Note:** Compiling in legacy mode and leaving the `-passout pass:` option empty may be required for import into [Gearslip](https://github.com/twinksoftware/Gearslip/) and similar projects.

```bash
openssl pkcs12 -export -legacy -out carservice_legacy_nopass.p12 -inkey private-key.pem -in certificate.pem -name "CarService" -passout pass:
```

> *(If you are running an older version of OpenSSL and get an `unknown option -legacy` error, simply omit the `-legacy` flag from the command.)*

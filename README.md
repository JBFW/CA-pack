**Simple CA scripts using USB-token**

### Overview

Yet another tool for creating a CA: initializing the certificate list, creating new certificates, 
writing them to a USB token, for signing and revoking certificates.

The program uses the standard Linux utilities.

### Installation
To install just copy script to PATH, and run it first tim to create some symlinks
```sh
cp ca_pack /somewhere/
cd /somewhere/
ca_pack
```

Edit ca_pack, set correct "PKCS11_MODULE_PATH" .so-library for you USB-token, 
and DIR for CA directory


### Usage

Initialize CA directory:
```sh
ca_init
```

Create new certificate files:
```sh
ca_createCert
```

Create new certificate and write it to USB-token:
```sh
ca_createUSBCert
```

Just sign certificate file
```sh
ca_sign <cert.file.name>
```

Revoke certificate and renew CRL
```sh
ca_revoke <cert.file.name>
```

Just renew CRL
```sh
ca_revoke
```


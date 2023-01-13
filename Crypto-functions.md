Set of cryptographic utility functions, built on top of Crypto module of [Poco](https://github.com/pocoproject/poco)


## Loading the library
```
local evl_crypto = (package.loadlib('libevlcrypto.so','luaopen_libevlcrypto'))();
```

## Hashing and MAC functions

### evl_crypto.s_sha1_hash()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.s_sha256_hash()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.s_sha256_hash()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.s_sha512_hash()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.hmac_digest()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## Symmetric key management

### evl_crypto.generate_symmetric_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.generate_aes_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## RSA Key management

### evl_crypto.generate_rsa_key_pair()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.get_rsa_public_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.get_rsa_private_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.load_rsa_public_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.load_rsa_private_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## RSA Encryption

### evl_crypto.rsa_encrypt_symm_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## RSA Decryption
### evl_crypto.rsa_decrypt_enc_symm_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.rsa_decrypt_udata_enc_symm_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.rsa_decrypt_b64_enc_symm_key()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## Symmetric encryption
### evl_crypto.encrypt_text()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## Symmetric Decryption

### evl_crypto.decrypt_cipher_text()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.decrypt_udata_cipher_text()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### evl_crypto.decrypt_b64_cipher_text()
```

Paraters:
    none
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```


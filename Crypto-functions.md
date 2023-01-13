Set of cryptographic utility functions, built on top of Crypto module of [Poco](https://github.com/pocoproject/poco)


## Loading the library
```
local evl_crypto = (package.loadlib('libevlcrypto.so','luaopen_libevlcrypto'))();
```

## Hashing and MAC functions

### evl_crypto.s_sha1_hash()
```

```

### evl_crypto.s_sha256_hash()
```

```

### evl_crypto.s_sha256_hash()
```

```

### evl_crypto.s_sha512_hash()
```

```

### evl_crypto.hmac_digest()
```

```

## Symmetric key management

### evl_crypto.generate_symmetric_key()
```

```

### evl_crypto.generate_aes_key()
```

```

## RSA Key management

### evl_crypto.generate_rsa_key_pair()
```

```

### evl_crypto.get_rsa_public_key()
```

```

### evl_crypto.get_rsa_private_key()
```

```

### evl_crypto.load_rsa_public_key()
```

```

### evl_crypto.load_rsa_private_key()
```

```

## RSA Encryption

### evl_crypto.rsa_encrypt_symm_key()
```

```

## RSA Decryption
### evl_crypto.rsa_decrypt_enc_symm_key()
```

```

### evl_crypto.rsa_decrypt_udata_enc_symm_key()
```

```

### evl_crypto.rsa_decrypt_b64_enc_symm_key()
```

```

## Symmetric encryption
### evl_crypto.encrypt_text()
```

```

## Symmetric Decryption

### evl_crypto.decrypt_cipher_text()
```

```

### evl_crypto.decrypt_udata_cipher_text()
```

```

### evl_crypto.decrypt_b64_cipher_text()
```

```


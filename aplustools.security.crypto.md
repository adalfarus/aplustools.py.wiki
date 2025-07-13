# aplustools.security.crypto package

## Subpackages

* [aplustools.security.crypto.algos package](aplustools.security.crypto.algos.md)
  * [Module contents](aplustools.security.crypto.algos.md#module-aplustools.security.crypto.algos)

## Submodules

## aplustools.security.crypto.exceptions module

TBA

### *exception* aplustools.security.crypto.exceptions.NotSupportedError(message: str = '')

Bases: `Exception`

#### \_\_init_\_(message: str = '')

## Module contents

TBA

### *class* aplustools.security.crypto.Backend(\*values)

Bases: `Enum`

One of the cryptography backends

#### argon2_cffi *= ('aplustools.security.crypto._argon2_cffi', 'Argon2 via argon2_cffi')*

#### bcrypt *= ('aplustools.security.crypto._bcrypt', 'Bcrypt backend')*

#### cryptography_alpha *= ('aplustools.security.crypto._crypto_alpha', 'Cryptography backend alpha')*

#### pycryptodomex_alpha *= ('aplustools.security.crypto._pycrypto_alpha', 'PyCryptodomeX backend alpha')*

#### quantcrypt *= ('aplustools.security.crypto._quantcrypt', 'Post-quantum via QuantCrypt')*

#### std_lib *= ('aplustools.security.crypto._std_lib', 'Standard library fallbacks')*

### aplustools.security.crypto.set_backend(backends: list[[Backend](#aplustools.security.crypto.Backend)] | None = None) → None

Sets a new backend for the crypt submodule

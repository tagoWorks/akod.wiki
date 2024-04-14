AKoD utilizes Initialization Vector, salt, and identifier variables to ensure security and integrity of encrypted key data. This page provides an overview of these variables, their importance, functions, and why they should not be changed unless you know what you are doing.

![](https://cdn.discordapp.com/attachments/1092315227057561630/1228938010108887090/Group_1.png?ex=662ddcb6&is=661b67b6&hm=7ff6dd3ae1f3c2b0da3884f256280365d9c10ecc969eb96f917d3d7fd8f7add1&)

# Initialization Vector
The IV in the AKoD code is a static defined string that is used in AES (Advanced Encryption Standard) encryption to add randomness to the encryption process. It is crucial for ensuring that the same plaintext does not encrypt to the same ciphertext.

**Importance**: The static IV adds a level of security by ensuring that even if the same plaintext is encrypted multiple times, the resulting ciphertext will be different.

**Function**: The static IV is used in conjunction with the encryption key to encrypt the data. It is passed along with the ciphertext so that the decryption process can use the same IV to decrypt the data back to its original form.

**Changing the IV**: Changing the IV without understanding the implications can lead to decryption issues and data unreadability. It is recommended to keep the IV static unless you fully understand the consequences.

# Salt
The salt in the AKoD code is a static defined string that is added to the input of a hash function during password hashing. It helps defend against dictionary and rainbow table attacks by making each hashed password unique.

**Importance**: The static salt adds randomness to the hashing process, making it more difficult for attackers to crack passwords using precomputed hash tables.

**Function**: When hashing a password, the static salt is appended to the password before hashing, ensuring that each password has a unique hash value.

**Changing the Salt**: Changing the salt without understanding the implications can lead to password verification failures. It is recommended to keep the salt static unless necessary.

# Identifier
The identifier in the AKoD code is a static defined string that is used to identify and validate encrypted license data. It is used in conjunction with the public key to encrypt and decrypt license data, ensuring that only authorized parties can access and manage license information.

**Importance**: The static identifier is important for ensuring the integrity and security of encrypted license data.

**Function**: The static identifier is used as part of the encryption process to generate a unique encryption key. This key is used to encrypt and decrypt license data, ensuring that only authorized parties can access the data.

**Changing the Identifier**: Changing the identifier can lead to key reading errors and make it impossible to validate licenses with AKoD. It is recommended to keep the identifier static unless you fully understand the implications.

## Default Values
If you've changed some of these values and found that AKoD is no longer working, no need to worry! Simply revert the encryption-byte values back to their original bytes.
```py
iv = b'JMWUGHTG78TH78G1'
salt = b'352384758902754328957328905734895278954789'
identifier = b'3iDdjV4wARLuGZaPN9_E-hqHT0O8Ibiju293QLmCsgo='
```
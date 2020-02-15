When a Vault server is started, it starts in sealed mode - it doesn't know  how to decrypt the data.

Unsealing is the process of constructing the master key necessary to read the decryption key to decrypt the data.

Why?

- The data stored by Vault is encrypted with the encryption key.
- The encryption key is encrypted with the master key.
- The master key is NOT stored anywhere

The master key is created by entering the unseal keys which were securely distributed to trusted operators.
A threshold of keys is entered to unseal Vault. After unsealing one can login.
When a Vault server is started, it starts in sealed mode - it doesn't know  how to decrypt the data.

Unsealing is the process of constructing the master key necessary to read the decryption key to decrypt the data.

Why?

- The data stored by Vault is encrypted with the encryption key.
- The encryption key is encrypted with the master key.
- The master key is NOT stored anywhere

The master key is created by entering the unseal keys which were securely distributed to trusted operators.
A threshold of keys is entered to unseal Vault. After unsealing one can login.

```mermaid
flowchart TD

OperatorA([Operator A — Lead])
OperatorB([Operator B — Security Officer])

subgraph Shamir_Init["Shamir Recovery Shares Init Ceremony"]
    S1[Voorbereiding [Lijst van custodians - GPG public keys verzameld en geverifieerd - Policy voor threshold bevestigd]
    S2[BootBao init uitvoeren[- bao operator init[- recovery-shares=5[- recovery-threshold=3[- key-shares=0]
    S3[Shares verzamelen[- Alle 5 shares veilig opslaan in RAM[- Nooit op disk in plaintext]
    S4[GPG-encrypt per custodian[- Elke share encrypten met GPG key van custodian[- Output naar individuele files]
    S5[Distributie[- Encrypted shares op afzonderlijke media[- Fysieke overdracht aan custodians[- Chain-of-custody log]
    S6[Verificatie[- Custodians bevestigen ontvangst[- Optioneel: test decrypt op air-gapped machine]
    S7[Documentatie[- Custodian mapping[- GPG fingerprints[- Locatie van fysieke opslag]
    S8[Opruimen[- RAM-wipe[- Tijdelijke files verwijderen[- Sessielog afsluiten]
end

OperatorA --> S1
OperatorB --> S1
S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
```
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

subgraph Shamir_Init["Shamir Recovery Shares Init Ceremony (BAO-015)"]
    S1[1. Voorbereiding\n- Lijst van custodians\n- GPG public keys verzameld en geverifieerd\n- Policy voor threshold bevestigd]
    S2[2. BootBao init uitvoeren\n- bao operator init\n- recovery-shares=5\n- recovery-threshold=3\n- key-shares=0]
    S3[3. Shares verzamelen\n- Alle 5 shares veilig opslaan in RAM\n- Nooit op disk in plaintext]
    S4[4. GPG-encrypt per custodian\n- Elke share encrypten met GPG key van custodian\n- Output naar individuele files]
    S5[5. Distributie\n- Encrypted shares op afzonderlijke media\n- Fysieke overdracht aan custodians\n- Chain-of-custody log]
    S6[6. Verificatie\n- Custodians bevestigen ontvangst\n- Optioneel: test decrypt op air-gapped machine]
    S7[7. Documentatie\n- Custodian mapping\n- GPG fingerprints\n- Locatie van fysieke opslag]
    S8[8. Opruimen\n- RAM-wipe\n- Tijdelijke files verwijderen\n- Sessielog afsluiten]
end

OperatorA --> S1
OperatorB --> S1
S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

```
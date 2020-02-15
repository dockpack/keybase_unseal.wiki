`ansible-vault` is a utility to create AES encrypted test files. The mechanism is also used by `ansible` and `ansible-playbook` for running configuration management tasks such as software deployment and infrastructure provisioning.

### Encrypt

```
ansible-vault encrypt /keybase/team/$KEYBASE_TEAM/vault.json
```

### View

```
ansible-vault view /keybase/team/$KEYBASE_TEAM/vault.json
```

### Edit with $EDITOR

```
ansible-vault edit <filename>
```
-----
**Note:** Keybase has a safe place for the ansible-vault password file:
```
export ANSIBLE_VAULT_PASSWORD_FILE=/keybase/team/$KEYBASE_TEAM/vault.pass
```

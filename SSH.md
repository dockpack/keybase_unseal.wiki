# Secure SSH keys

### Protect your ssh key-pairs from brute-forcing with the new key type and file format, use a strong passphrase!

```
ssh-keygen -a 100 -t ed25519 -C "$USER@$(hostname)"
```

### Install your public key on a remote machine.

```
ssh-copy-id remote_user@ssh_host
```

### Enter your passphrase once per session, using the ssh-agent.
```
eval $(ssh-agent -s)
ssh-add
```

### .bash_logout
```
ssh-add -D
ssh-agent -k
```
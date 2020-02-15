# Secure SSH keys

Protect your ssh key-pairs from brute-forcing with the new key type and file format:

```
ssh-keygen -a 100 -t ed25519 -C "$USER@$(hostname)"
```
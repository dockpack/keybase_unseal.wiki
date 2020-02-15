# Pretty Good Privacy

### Install GPG (on RedHat)

```
# yum install -y gnupg2
```

### Generate a key-pair

```
$ gpg --gen-key
Please select what kind of key you want:
   (1) RSA and RSA (default)
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
Your selection? 2 ...
```

### Get your key ID
```
$ gpg --list-secret-keys --keyid-format LONG
```

###  ~/.gnupg/gpg.conf
```
default-key YOURID
use-agent
no-tty
```

### Export public pgp key

```
$gpg --armor --export
```

## Bash config on RedHat

### ~/.bash_profile:

export GPG_TTY=$(tty)
gpg-agent --daemon --write-env-file "${HOME}/.gpg-agent-info"

### ~/.bashrc

if [ -f "${HOME}/.gpg-agent-info" ]; then
           . "${HOME}/.gpg-agent-info"
fi
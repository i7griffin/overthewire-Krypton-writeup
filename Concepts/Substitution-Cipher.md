# Substitution Cipher

## What it is
A substitution cipher replaces each plaintext letter with another letter. In a **monoalphabetic** substitution, the same letter is always replaced the same way.

The key is a shuffled alphabet:

    Plain:  ABCDEFGHIJKLMNOPQRSTUVWXYZ
    Cipher: QWERTYUIOPASDFGHJKLZXCVBNM

## Example
`HELLO` encrypts to `ITSSG`. To decrypt, map the cipher alphabet back to the plain one.

```bash
# encrypt
echo "HELLO" | tr 'A-Z' 'QWERTYUIOPASDFGHJKLZXCVBNM'
# decrypt
echo "ITSSG" | tr 'QWERTYUIOPASDFGHJKLZXCVBNM' 'A-Z'
```

## Strength
There are 26! (about 4 x 10^26) possible keys, too many to try one by one. It is still weak, because letter patterns survive encryption: common letters stay common, and double letters stay double. [Frequency analysis](Frequency-Analysis.md) exploits this.

## Related
Caesar and ROT13 are special cases where the alphabet is only shifted, leaving very few keys.

# Vigenère Cipher

## What it is
A polyalphabetic cipher that uses a keyword. Each key letter gives a Caesar shift (A=0 ... Z=25), and the key repeats along the message.

    Encrypt: C = (P + K) mod 26
    Decrypt: P = (C - K) mod 26

## Example
    Plaintext:  ATTACKATDAWN
    Key:        LEMONLEMONLE
    Ciphertext: LXFOPVEFRNHR

The same plaintext letter can encrypt differently: the three A's in ATTACK AT become L, O and E.

## Python
```python
def vigenere(text, key, decrypt=False):
    sign = -1 if decrypt else 1
    out = []
    for i, ch in enumerate(text):  # text and key: A-Z only
        shift = ord(key[i % len(key)]) - 65
        out.append(chr((ord(ch) - 65 + sign * shift) % 26 + 65))
    return "".join(out)

print(vigenere("ATTACKATDAWN", "LEMON"))        # LXFOPVEFRNHR
print(vigenere("LXFOPVEFRNHR", "LEMON", True))  # ATTACKATDAWN
```

## Breaking it
1. **Find the key length.** Split the ciphertext into every Nth letter for N = 1, 2, 3 and so on. When the average [index of coincidence](Frequency-Analysis.md) of the groups rises to about 0.066, N is likely the key length (or a multiple of it). The Kasiski test, which measures gaps between repeated sequences, also works.
2. **Solve each group** as a Caesar cipher using frequency analysis.
3. **Join the shifts** to recover the key.

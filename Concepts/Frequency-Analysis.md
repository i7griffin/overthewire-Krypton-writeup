# Frequency Analysis

## What it is
A way to break ciphers by counting how often letters appear in the ciphertext and comparing that with normal language.

## English letter frequencies (approximate)
| Letter | E | T | A | O | I | N | S | H | R |
|---|---|---|---|---|---|---|---|---|---|
| % | 12.7 | 9.1 | 8.2 | 7.5 | 7.0 | 6.7 | 6.3 | 6.1 | 6.0 |

Common pairs: TH, HE, IN, ER, AN. Common triples: THE, AND, ING.

## Method
1. Count the letters in the ciphertext.
2. Guess that the most common ones stand for E, T or A.
3. Use pairs and triples (a frequent triple is often THE).
4. Fill in the rest from partly readable words, and backtrack when a guess fails.

It needs a reasonably long ciphertext. Short samples can be misleading.

## Count letters in a file
```bash
grep -o '[A-Z]' cipher.txt | sort | uniq -c | sort -rn
```

## Index of coincidence (IoC)
The chance that two letters picked at random from a text are the same:

    IoC = sum of n(n-1) for each letter / N(N-1)

`n` is the count of one letter and `N` is the total number of letters. English is about 0.066; random letters are about 0.038. It helps tell a single-alphabet cipher from a polyalphabetic one, and helps find a Vigenère key length.

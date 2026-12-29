Since this level uses a stream cipher (encrypt6) with an insecure PRNG that generates a repeating keystream,
it effectively behaves like a Vigenère cipher with a long repeating key.
I solved this level by using a chosen-plaintext attack.
First, I created a temporary working directory in /tmp and symlinked keyfile.dat so the encrypt6 binary could access it.
Then, I generated a plaintext file filled with repeated As and passed it through encrypt6.
Because A has a shift value of 0, the resulting ciphertext directly exposed the repeating keystream pattern (which repeats every 30 characters).
once i had the keystream , i subtracted each letter with the letter to find the direct plaintext 

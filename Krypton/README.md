# Krypton

Write-up for the [OverTheWire Krypton](https://overthewire.org/wargames/krypton/) wargame.

## Index

- [Level 0 → 1](#level-0--1)
- [Level 1 → 2](#level-1--2)
- [Level 2 → 3](#level-2--3)
- [Level 3 → 4](#level-3--4)
- [Level 4 → 5](#level-4--5)
- [Level 5 → 6](#level-5--6)
- [Level 6 → 7](#level-6--7)
- [Conclusion](#conclusion)

---

## Level 0 → 1

> Welcome to Krypton! The first level is easy. The following string encodes the password using Base64:
>
> `S1JZUFRPTklTR1JFQVQ=`
>
> Use this password to log in to `krypton.labs.overthewire.org` with username `krypton1` using SSH on port `2231`.

<img width="702" height="48" alt="Base64 decoding of the string" src="https://github.com/user-attachments/assets/99e1f7a0-3b84-4ba0-8c55-afcd41feee94" />

The provided string is encoded using Base64. We can decode it using the `base64` command:

```bash
echo "S1JZUFRPTklTR1JFQVQ=" | base64 -d
```

**Password:** `KRYPTONISGREAT`

Let's connect via SSH:

```bash
ssh krypton1@krypton.labs.overthewire.org -p 2231
```

[⬆ Back to Index](#index)

---

## Level 1 → 2

> The password for level 2 is in the file `krypton2`. It is encrypted using a simple rotation called ROT13. The ciphertext also preserves the original word boundaries instead of grouping letters into standard five-letter clusters.

Let's display the contents of `krypton2`:

<img width="459" height="66" alt="Encrypted contents of krypton2" src="https://github.com/user-attachments/assets/8b4fd61c-70a7-4624-8b5e-a2bc12176e43" />

As we can see, the contents are encrypted. From the level's instructions, we know that the encryption method is **ROT13**.

ROT13 is a substitution cipher that replaces each letter with the letter 13 positions ahead of it in the alphabet. Since the alphabet contains 26 letters, applying ROT13 twice returns the original text.

We can decrypt the contents using the following command:

```bash
cat krypton2 | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

- `A-Za-z` represents all uppercase and lowercase letters.
- `N-ZA-Mn-za-m` represents the same alphabet shifted by 13 positions.

<img width="712" height="63" alt="Decrypted message" src="https://github.com/user-attachments/assets/71ada46f-fd49-4d6f-9181-90dbfda0607c" />

The decrypted message reveals the password for the next level.

**Password:** `ROTTEN`

[⬆ Back to Index](#index)

---

## Level 2 → 3

The password is stored in `/krypton/krypton2/krypton3` and is encrypted using a Caesar cipher.

The `encrypt` binary uses the key stored in `keyfile.dat`. We can't read the key directly, but we can use the encryption program to discover the shift value.

To do so, we create a text file containing `AAA` and encrypt it using the provided binary.

<img width="705" height="219" alt="Encrypting AAA with the provided binary" src="https://github.com/user-attachments/assets/0e78d830-a245-49b2-8722-64d28232a8c3" />

As we can see, `AAA` becomes `MMM`. This tells us that the alphabet has been shifted by 12 positions.

Now that we know the shift, we can reverse it with `tr`:

```bash
cat /krypton/krypton2/krypton3 | tr 'M-ZA-Lm-za-l' 'A-Za-z'
```

Here, `M-ZA-L` represents the alphabet shifted by 12 positions, while `A-Z` represents the original alphabet.

<img width="897" height="63" alt="Decrypted password" src="https://github.com/user-attachments/assets/49f840a3-9f29-4b99-8ef3-bc0f4b76fbbc" />

**Password:** `CAESARISEASY`

[⬆ Back to Index](#index)

---

## Level 3 → 4

This level introduces **frequency analysis**, a cryptanalysis technique used to break monoalphabetic substitution ciphers by studying the frequency of letters and recurring patterns in ciphertext.

The challenge gives us two important advantages:

- All messages are written in American English.
- All four ciphertext files use the same substitution key.

This means we can use the three longer intercepted messages to analyse the substitution and decrypt the much shorter password ciphertext.

### Letter frequency analysis

In English, some letters appear much more frequently than others. `E` is generally the most common, followed by letters such as `T`, `A`, `O`, `I` and `N`.

An approximate frequency order of English letters is:

```text
ETAOINSRHDLUCMFYWGPBVKXQJZ
```

<img width="122" height="547" alt="English letter frequency table" src="https://github.com/user-attachments/assets/8d17281a-32d0-4475-8ab8-db8a9d299045" />

Let's combine the three intercepted messages and count how often each ciphertext letter appears:

```bash
cat found1 found2 found3 | tr -cd 'A-Z' | fold -w1 | sort | uniq -c | sort -nr
```

<img width="1044" height="540" alt="Ciphertext letter counts" src="https://github.com/user-attachments/assets/b6ba1173-5336-4329-8fd7-bba7fc0457b1" />

Arranging the ciphertext letters from most to least frequent gives:

```text
SQJUBNGCDZVWMYTXKELAFIORHP
```

This gives us an initial approximation of the substitution alphabet.

### Attempting a manual substitution

Now we map the ciphertext letters to the corresponding letters in the English frequency order:

```bash
cat krypton4 | tr "SQJUBNGCDZVWMYTXKELAFIORHP" "ETAOINSRHDLUCMFYWGPBVKXQJZ"
```

<img width="1028" height="47" alt="First substitution attempt" src="https://github.com/user-attachments/assets/41a49f89-27d2-4933-bd0b-3c2d9c21ad90" />

As expected, the result is not fully readable. Letter frequency alone isn't enough to recover the substitution, since several letters have similar frequencies. We also need to consider common letter pairs, trigrams and word structures.

### Using quipqiup

Instead of guessing each substitution manually, we can use [quipqiup](https://quipqiup.com/), an online substitution cipher solver that relies on English language patterns.

Since all four messages use the same key, we combine `found1`, `found2`, `found3` and `krypton4` and provide them to the solver.

<img width="795" height="448" alt="Ciphertexts submitted to quipqiup" src="https://github.com/user-attachments/assets/fced6758-83b6-4b25-9ffe-0d24b91d67a7" />

The solver identifies the substitution and reveals the original plaintext.

<img width="757" height="175" alt="Recovered plaintext" src="https://github.com/user-attachments/assets/0a9e619a-43bd-4488-baa4-0caf29090642" />

**Password:** `BRUTE`

[⬆ Back to Index](#index)

---

## Level 4 → 5

This level uses a **Vigenère cipher**, and we are told that the key length is 6.

We give a ciphertext sample from `found1` to an online [Vigenère Solver](https://www.guballa.de/vigenere-solver) to recover the key.

<img width="835" height="780" alt="Vigenère Solver result" src="https://github.com/user-attachments/assets/571fd017-d439-4263-abf7-1a5b7092c050" />

The recovered key is `FREKEY`.

Now that we have the key, we can decrypt the target file `krypton5`.

<img width="793" height="366" alt="Decrypting krypton5" src="https://github.com/user-attachments/assets/35e1b8cd-6595-4b22-bdf3-3839dc34455c" />

**Password:** `CLEARTEXT`

[⬆ Back to Index](#index)

---

## Level 5 → 6

> FA can break a known key length as well. Let's try one last polyalphabetic cipher, but this time the key length is unknown. Note: the text is written in American English.
> Enjoy.

We use the [Vigenère Solver](https://www.guballa.de/vigenere-solver) again, this time letting it determine the key length.

<img width="550" height="491" alt="Recovering the key with an unknown length" src="https://github.com/user-attachments/assets/48a8f92d-b438-4bc6-94ff-984cba5feed4" />

The recovered key is `KEYLENGTH`.

Now that we have the key, let's decrypt the target file to reveal the password.

<img width="782" height="363" alt="Decrypting the password file" src="https://github.com/user-attachments/assets/ad05c248-8481-484c-98b1-8a5e4fe00963" />

**Password:** `RANDOM`

[⬆ Back to Index](#index)

---

## Level 6 → 7

Upon listing our files, we find an executable called `encrypt6`, which was used to encrypt the password stored in `krypton7`.

<img width="576" height="63" alt="Files for level 6" src="https://github.com/user-attachments/assets/2b20b0fc-165f-430f-a3c9-1f11bcc93480" />

Let's create a temporary folder and start solving this challenge:

<img width="676" height="118" alt="Setting up a temporary folder" src="https://github.com/user-attachments/assets/1387bf7e-d2c4-4ae4-a54c-91db3b90d0a8" />

To recover the keystream, we use a **chosen-plaintext attack**: we encrypt text that we choose (`AAAAAAAA...`) and study the resulting ciphertext.

Since `A` corresponds to `0` (`A = 0`, `B = 1`, etc.), encrypting a sequence of `A` characters outputs the keystream itself.

<img width="1471" height="80" alt="Encrypting a sequence of A characters" src="https://github.com/user-attachments/assets/399c0d19-c5bd-42a2-8e2b-edc5af655b22" />

The resulting keystream is:

```text
EICTDGYIYZKTHNSIRFXYCPFUEOCKRN
```

### Decrypting the password

Now let's retrieve the encrypted password:

```bash
cat /krypton/krypton6/krypton7
```

We get:

```text
PNUKLYLWRQKGKBE
```

The same keystream is produced on every run, so we can subtract each keystream character from the corresponding ciphertext character, modulo 26.

The following Python script automates the decryption:

```python
ciphertext = "PNUKLYLWRQKGKBE"
keystream = "EICTDGYIYZKTHNS"

plaintext = ""

for c, k in zip(ciphertext, keystream):
    p = (ord(c) - ord('A') - (ord(k) - ord('A'))) % 26
    plaintext += chr(p + ord('A'))

print("Password:", plaintext)
```

<img width="509" height="246" alt="Script output" src="https://github.com/user-attachments/assets/8467c062-3769-4266-b418-a972b2c35386" />

**Password:** `LFSRISNOTRANDOM`

[⬆ Back to Index](#index)

---

## Conclusion

Krypton shows why classical ciphers are no longer secure. Base64 is only an encoding, Caesar and ROT13 use a fixed shift, substitution ciphers leak letter frequencies, Vigenère repeats its key, and a predictable keystream can be recovered with chosen plaintext. Strong encryption needs proven algorithms, secret keys and unpredictable keystreams.

[⬆ Back to Index](#index)

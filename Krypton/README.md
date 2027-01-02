# Krypton

## Krypton Level 0 → Level 1

> Welcome to Krypton! The first level is easy. The following string encodes the password using Base64:
>
> `S1JZUFRPTklTR1JFQVQ=`
>
> Use this password to log in to `krypton.labs.overthewire.org` with username `krypton1` using SSH on port `2231`.

<img width="702" height="48" alt="image" src="https://github.com/user-attachments/assets/99e1f7a0-3b84-4ba0-8c55-afcd41feee94" />

The provided string is encoded using Base64. We can decode it using the `base64` command:

```bash
echo "S1JZUFRPTklTR1JFQVQ=" | base64 -d
```

**Password:** `KRYPTONISGREAT`

Let's connect via SSH:

```bash
ssh krypton1@krypton.labs.overthewire.org -p 2231
```

## Krypton Level 1 → Level 2

> The password for level 2 is in the file `krypton2`. It is encrypted using a simple rotation called ROT13. The ciphertext also preserves the original word boundaries instead of grouping letters into standard five-letter clusters.

Let's display the contents of `krypton2`:

<img width="459" height="66" alt="image" src="https://github.com/user-attachments/assets/8b4fd61c-70a7-4624-8b5e-a2bc12176e43" />

As we can see, the contents are encrypted. However, by reading the level's instructions, we learn that the encryption method used is **ROT13**.

ROT13 is a substitution cipher that replaces each letter with the letter 13 positions ahead of it in the alphabet. Since the alphabet contains 26 letters, applying ROT13 twice returns the original text.

We can decrypt the contents using the following command:

```bash
cat krypton2 | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

- `A-Za-z` represents all uppercase and lowercase letters.
- `N-ZA-Mn-za-m` represents the same alphabet shifted by 13 positions.

<img width="712" height="63" alt="image" src="https://github.com/user-attachments/assets/71ada46f-fd49-4d6f-9181-90dbfda0607c" />

The decrypted message reveals the password for the next level.

**Password:** `ROTTEN`




## Krypton Level 2 → Level 3

The password is stored in `/krypton/krypton2/krypton3` and is encrypted using a Caesar Cipher.

We know that the `encrypt` binary uses the key stored in `keyfile.dat`. However, instead of trying to access the key directly, we can use the encryption program to discover the shift value.

To do so, we'll create a text file containing `AAA` and encrypt it using the provided binary.

<img width="705" height="219" alt="image" src="https://github.com/user-attachments/assets/0e78d830-a245-49b2-8722-64d28232a8c3" />

As we can see, `AAA` becomes `MMM`. This tells us that the alphabet has been shifted by 12 positions.

Now that we know the encryption key, we can reverse the substitution to decrypt the password.

We can use the `tr` command with the following mapping:

```bash
cat /krypton/krypton2/krypton3 | tr 'M-ZA-Lm-za-l' 'A-Za-z'
```

Here, `M-ZA-L` represents the alphabet shifted by 12 positions, while `A-Za-z` represents the original alphabet.

<img width="897" height="63" alt="image" src="https://github.com/user-attachments/assets/49f840a3-9f29-4b99-8ef3-bc0f4b76fbbc" />

**Password:** `CAESARISEASY`

## Krypton Level 3 → Level 4

This level introduces **frequency analysis**, a cryptanalysis technique used to break monoalphabetic substitution ciphers by studying the frequency of letters and recurring patterns in ciphertext.

The challenge gives us two important advantages:

- All messages are written in American English.
- All four ciphertext files use the same substitution key.

This means we can use the three longer intercepted messages to analyse the substitution and decrypt the much shorter password ciphertext.

### Letter frequency analysis

In English, some letters appear much more frequently than others. For example, `E` is generally the most common letter, followed by letters such as `T`, `A`, `O`, `I`, and `N`.

The approximate frequency order of English letters is:

```text
ETAOINSHRDLCUMWFGYPBVKXJQZ
```

<img width="122" height="547" alt="image" src="https://github.com/user-attachments/assets/8d17281a-32d0-4475-8ab8-db8a9d299045" />

Let's combine the three intercepted messages and count how often each ciphertext letter appears.

```bash
cat found1 found2 found3 | tr -cd 'A-Z' | fold -w1 | sort | uniq -c | sort -nr
```

<img width="1044" height="540" alt="image" src="https://github.com/user-attachments/assets/b6ba1173-5336-4329-8fd7-bba7fc0457b1" />

Based on the frequency results, we can arrange the ciphertext letters from most frequent to least frequent:

```text
SQJUBNGCDZVWMYTXKELAFIORHP
```

This gives us an initial approximation of the substitution alphabet.

### Attempting a manual substitution

Now we can map the ciphertext letters to the corresponding letters in our estimated English frequency order.

We can use the `tr` command to perform the substitution:

```bash
tr "SQJUBNGCDZVWMYTXKELAFIORHP" "ETAOINSRHDLUCMFYWGPBVKXQJZ"
```

<img width="1028" height="47" alt="image" src="https://github.com/user-attachments/assets/41a49f89-27d2-4933-bd0b-3c2d9c21ad90" />

As expected, the result is not fully readable. This is because letter frequency alone isn't sufficient to recover the substitution accurately. Several letters can have similar frequencies, and their actual distribution depends on the plaintext.

We therefore need to consider additional patterns, such as common letter combinations, trigrams, and word structures.

### Using Quipqiup

Instead of continuing to guess each substitution manually, we can use [Quipqiup](https://quipqiup.com/), an online monoalphabetic substitution cipher solver.

It analyses the ciphertext using English language patterns and attempts to recover the original plaintext.

Since all four messages were encrypted using the same key, we can combine `found1`, `found2`, `found3`, and `krypton4` and provide them to the solver.

<img width="795" height="448" alt="image" src="https://github.com/user-attachments/assets/fced6758-83b6-4b25-9ffe-0d24b91d67a7" />

The solver successfully identifies the substitution and reveals the original plaintext.

<img width="757" height="175" alt="image" src="https://github.com/user-attachments/assets/0a9e619a-43bd-4488-baa4-0caf29090642" />

**Password:** `BRUTE`

## Krypton Level 4 → Level 5

First, let's give the Vigenère solver a sample of the ciphertext from `found1`.

Using the online tool [Vigenère Solver](https://www.guballa.de/vigenere-solver), we can analyse the ciphertext and recover the encryption key.


<img width="835" height="780" alt="image" src="https://github.com/user-attachments/assets/571fd017-d439-4263-abf7-1a5b7092c050" />

The recovered key is `frekey`.

Now that we have the key, we can decrypt the target file `krypton5`.

<img width="793" height="366" alt="image" src="https://github.com/user-attachments/assets/35e1b8cd-6595-4b22-bdf3-3839dc34455c" />

**Password:** `CLEARTEXT`

## Krypton Level 5 → Level 6

> FA can break a known key length as well. Lets try one last polyalphabetic cipher, but this time the key length is unknown. Note: the text is writen in American English
> Enjoy.

Using [quipqiup](https://quipqiup.com/) again, we can analyse the ciphertext and recover the Vigenère key.

<img width="550" height="491" alt="image" src="https://github.com/user-attachments/assets/48a8f92d-b438-4bc6-94ff-984cba5feed4" />

The recovered key is `KEYLENGTH`.

Now that we have the key, let's decrypt the target file to reveal the password.

<img width="782" height="363" alt="image" src="https://github.com/user-attachments/assets/ad05c248-8481-484c-98b1-8a5e4fe00963" />

**Password:** `RANDOM`

## Krypton Level 6 → Level 7

Upon listing our files, we find an executable called `encrypt6`, which is used to encrypt the password stored in `krypton7`.

<img width="576" height="63" alt="image" src="https://github.com/user-attachments/assets/2b20b0fc-165f-430f-a3c9-1f11bcc93480" />

Let's create a temporary folder and start solving this challenge:

<img width="676" height="118" alt="image" src="https://github.com/user-attachments/assets/1387bf7e-d2c4-4ae4-a54c-91db3b90d0a8" />

Now, to recover the keystream, we'll use a **known-plaintext attack**. The idea is to encrypt text that we already know (`AAAAAAAA...`) and compare it with the resulting ciphertext.

We can do this because `A` corresponds to `0` in the alphabet representation (`A = 0`, `B = 1`, etc.). Therefore, encrypting a sequence of `A` characters allows us to identify the keystream.

<img width="1471" height="80" alt="image" src="https://github.com/user-attachments/assets/399c0d19-c5bd-42a2-8e2b-edc5af655b22" />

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

Since encryption uses the keystream, we can reverse the process by subtracting each keystream character from its corresponding ciphertext character. We use modulo 26 to keep the result within the alphabet.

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

<img width="509" height="246" alt="image" src="https://github.com/user-attachments/assets/8467c062-3769-4266-b418-a972b2c35386" />

**Password:** `LFSRISNOTRANDOM`
































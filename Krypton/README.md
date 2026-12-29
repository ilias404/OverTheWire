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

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
























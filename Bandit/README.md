# OverTheWire: Bandit

A practical walkthrough of [OverTheWire Bandit](https://overthewire.org/wargames/bandit/), documenting Linux challenges through command-line investigations and solutions.

## Progress

| Levels | Topics |
|---|---|
| 0 | SSH connection |
| 0 → 1 | Reading files |
| 1 → 2 | Special filenames |
| 2 → 3 | Spaces in filenames |
| 3 → 4 | Hidden files |
| 4 → 5 | File identification |
| 5 → 6 | Searching by file attributes |
| 6 → 7 | File ownership and groups |
| 7 → 8 | Text searching |
| 8 → 9 | Finding unique lines |
| 9 → 10 | Extracting printable strings |

---

## Level 0 — SSH Access

**Objective:** Connect to the Bandit server using SSH.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

<img width="823" height="779" alt="Level 0 SSH connection" src="https://github.com/user-attachments/assets/f7744525-6354-4721-a1e3-193cceed9db3" />

## Level 0 → 1 — Reading Files

**Objective:** Find the password in `readme`, located in the home directory.

```bash
cat readme
```

<img width="933" height="286" alt="Level 0 to 1 solution" src="https://github.com/user-attachments/assets/9fa75ce7-85a2-4811-b97c-08e61e9c235c" />

**Password:** `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

## Level 1 → 2 — Special Filenames

**Objective:** Read a file named `-` in the home directory.

```bash
cat ./-
```

The `./` prefix ensures `-` is interpreted as a filename rather than an option.

<img width="394" height="165" alt="image" src="https://github.com/user-attachments/assets/94f1a4b3-3872-4703-99d2-07f0371fe90a" />

**Password:** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

## Level 2 → 3 — Spaces in Filenames

**Objective:** Read a file named `--spaces in this filename--`.

```bash
cat ./--spaces\ in\ this\ filename--
```

The backslash escapes spaces so the shell treats the entire filename as one argument.

<img width="710" height="250" alt="image" src="https://github.com/user-attachments/assets/a9050c21-5f40-4c6e-bbbe-b57da9808806" />

**Password:** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

## Level 3 → 4 — Hidden Files

**Objective:** Find the password in a hidden file inside `inhere`.

```bash
cd inhere
ls -la
```

The `-a` option displays hidden files, including filenames beginning with `.`.

<img width="636" height="296" alt="Level 3 to 4 solution" src="https://github.com/user-attachments/assets/d7d50fe2-3e22-4b98-99fa-b60ceade9d19" />

**Password:** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

## Level 4 → 5 — File Identification

**Objective:** Find the only human-readable file inside `inhere`.

```bash
file ./*
```

The `file` utility identifies the type of each file, allowing the readable text file to be distinguished from the others.

<img width="820" height="401" alt="Level 4 to 5 solution" src="https://github.com/user-attachments/assets/98ca3ede-633b-4238-9d68-b73625a7121d" />

**Password:** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

## Level 5 → 6 — Searching by File Attributes

**Objective:** Find a human-readable, non-executable file of exactly 1033 bytes somewhere under `inhere`.

```bash
find . -type f -size 1033c
```

- `-type f`: Regular files only.
- `-size 1033c`: Exactly 1033 bytes.

Use `file` to verify that the matching file is human-readable, and inspect its permissions to confirm it is not executable.

<img width="1179" height="414" alt="Level 5 to 6 solution" src="https://github.com/user-attachments/assets/8bf78f74-8d23-45e3-95eb-14fecca1d95e" />

**Password:** `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

## Level 6 → 7 — File Ownership

**Objective:** Find a 33-byte file owned by user `bandit7` and group `bandit6`.

```bash
find / -type f -size 33c -user bandit7 -group bandit6 2>/dev/null
```

The search starts at the filesystem root and filters files by size, owner, and group. `2>/dev/null` suppresses permission errors.

<img width="772" height="108" alt="Level 6 to 7 solution" src="https://github.com/user-attachments/assets/f0b230f3-8f24-4d0d-b72a-06a4b1c74e3b" />

**Password:** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

## Level 7 → 8 — Searching Text

**Objective:** Find the password in `data.txt`, next to the word `millionth`.

```bash
grep "millionth" data.txt
```

`grep` searches the file for lines containing the specified keyword.

<img width="485" height="63" alt="Level 7 to 8 solution" src="https://github.com/user-attachments/assets/b1cb7bc5-7ba8-4a35-8b6e-819e87de95bc" />

**Password:** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

## Level 8 → 9 — Finding Unique Lines

**Objective:** Find the only line in `data.txt` that occurs once.

```bash
sort data.txt | uniq -u
```

`sort` groups identical lines together, allowing `uniq -u` to display only lines occurring once.

<img width="416" height="77" alt="Level 8 to 9 solution" src="https://github.com/user-attachments/assets/09b35ebb-35ba-47fd-93ae-593373b9ebe5" />

**Password:** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

## Level 9 → 10 — Extracting Printable Strings

**Objective:** Find a human-readable string in `data.txt`, preceded by several `=` characters.

```bash
strings data.txt | grep "="
```

`strings` extracts printable character sequences, while `grep` filters the results for the specified pattern.

<img width="453" height="369" alt="image" src="https://github.com/user-attachments/assets/d1862d53-b7d5-41db-910f-3f65eccf35e9" />

**Password:** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

## Level 10 → 11 — Base64 Decoding

**Objective:** Retrieve the password stored in `data.txt`, which contains Base64-encoded data.

```bash
base64 -d data.txt
```

The `base64` utility decodes the file using the `-d` option, converting the encoded content back into readable text.

<img width="472" height="143" alt="image" src="https://github.com/user-attachments/assets/91bd6fa0-e15d-4aa6-a879-ecb7b454c524" />

**Password:** `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

## Level 11 → 12 — ROT13

**Objective:** Retrieve the password stored in `data.txt`, where all lowercase and uppercase letters have been rotated by 13 positions.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

`cat` displays the file contents and pipes them to `tr`, which rotates each letter by 13 positions to reverse the ROT13 transformation.

<img width="606" height="194" alt="image" src="https://github.com/user-attachments/assets/7c9206fc-f453-43c2-bcca-f2562d0a911d" />

**Password:** `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`

## Level 12 → 13 — Hexdump & Recursive Decompression

**Objective:** Retrieve the password stored in `data.txt`, which contains a hexdump of a repeatedly compressed file.

**1. Prepare the working directory and restore the binary file:**

```bash
mktemp -d
cd /tmp/<generated-directory>
cp ~/data.txt .
xxd -r data.txt > data
file data
```

- `mktemp -d`: Creates a temporary working directory.
- `cp`: Copies the original file into the workspace.
- `xxd -r`: Converts the hexdump back into binary data.
- `file`: Identifies the file format.

**2. Identify and decompress each layer:**

Use `file` after every extraction to determine the next format.

| File format | Commands |
|---|---|
| Gzip | `mv data data.gz` then `gzip -d data.gz` |
| Bzip2 | `mv data data.bz2` then `bzip2 -d data.bz2` |
| Tar | `tar -xf data.tar` |

If the extracted file has a `.bin` extension, identify it with `file` before choosing the next command. Rename it when necessary to match the decompression tool's expected extension.

**Useful commands:**

```bash
ls -l                 # List files
file <filename>       # Identify file format
mv oldname newname    # Rename a file
gzip -d file.gz       # Decompress gzip
bzip2 -d file.bz2     # Decompress bzip2
tar -xf file.tar      # Extract tar archive
cat <filename>        # Display readable contents
```

Repeat the process until you reach a readable text file containing the password.

<img width="621" height="1031" alt="image" src="https://github.com/user-attachments/assets/8131e395-27f0-42a7-9019-d5bf44240ee4" />

**Password:** `qQYQiHOBPR8zR61qxYqX45quvihF2uzk`


## Level 13 → 14 — SSH Private Key Authentication

**Objective:** Access the `bandit14` account using the provided SSH private key and retrieve its password.

**1. Copy the private SSH key to the host machine.**

Create a new file using Nano:

```bash
nano sshkey.private
```

Paste the private key obtained from the Bandit server into the file and save it.

<img width="668" height="815" alt="Copying the SSH private key" src="https://github.com/user-attachments/assets/fec89c41-94db-42ee-bc77-69f7bded2643" />

<img width="680" height="756" alt="Creating the private key file with Nano" src="https://github.com/user-attachments/assets/73dfa70d-d58e-4eed-b748-f223b2b8732e" />

**2. Set the correct permissions.**

```bash
chmod 600 sshkey.private
```

This restricts access to the private key, allowing only its owner to read and write it.

**3. Connect to `bandit14` using the private key.**

```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

- `-i`: Specifies the private SSH key.
- `bandit14`: The target username.
- `-p 2220`: Specifies the SSH port.

<img width="860" height="640" alt="SSH connection using the private key" src="https://github.com/user-attachments/assets/cb140fb7-5458-47f3-94e6-b562f30708ae" />

**4. Retrieve the password.**

Once connected as `bandit14`, read the password file:

```bash
cat /etc/bandit_pass/bandit14
```

<img width="474" height="83" alt="Reading the bandit14 password" src="https://github.com/user-attachments/assets/1c548a06-c472-428e-915c-037d8bf49976" />

**Password:** `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`


## Level 14 → 15 — Nmap & Netcat

**Objective:** Retrieve the password for `bandit15` by submitting the current `bandit14` password to a service listening on localhost port `30000`.

**Scanning open ports:**

```bash
nmap localhost
```

Nmap scans localhost and identifies open TCP ports and their associated services. Port `30000` was found open and identified as `ndmps`.

<img width="611" height="273" alt="image" src="https://github.com/user-attachments/assets/a0723e5d-fe0e-4e54-b09c-991498cc2497" />

**Connecting to the service:**

```bash
nc localhost 30000
```

Submit the current `bandit14` password:

```text
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
```

- `nc`: Establishes a TCP connection.
- `localhost`: Targets the local machine.
- `30000`: Specifies the destination port.

The service validates the submitted password and returns the next level's password if it is correct.

<img width="358" height="95" alt="image" src="https://github.com/user-attachments/assets/fcb10ec3-2149-45f0-821b-e2665d807d07" />

**Password:** `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`

## Level 15 → 16 — SSL/TLS with OpenSSL

**Objective:** Retrieve the password for `bandit16` by submitting the current `bandit15` password to localhost port `30001` over an SSL/TLS connection.

**Connecting to the SSL/TLS service:**

```bash
openssl s_client -connect localhost:30001
```

`openssl s_client` establishes an encrypted SSL/TLS connection to the specified host and port.

Once connected, submit the current `bandit15` password. The service validates it and returns the next password if correct.

- `openssl`: OpenSSL toolkit.
- `s_client`: SSL/TLS client mode.
- `-connect`: Specifies the destination.
- `localhost:30001`: Target host and port.

<img width="716" height="448" alt="image" src="https://github.com/user-attachments/assets/d99ce30a-7228-456c-926f-974af1a37548" />

<img width="323" height="141" alt="image" src="https://github.com/user-attachments/assets/ca2f322a-6185-4fb9-b3dd-5b50dc9fd095" />

**Password:** `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`

## Level 16 → 17 — Nmap & SSL/TLS

**Objective:** Find the SSL/TLS service listening on localhost and retrieve the SSH private key for `bandit17`.

**Scanning ports:**

```bash
nmap -p 31000-32000 localhost -sCV
```

- `-p 31000-32000`: Scans ports in the specified range.
- `-sC`: Runs default NSE scripts.
- `-sV`: Detects service versions.

The scan identifies the available services. Port `31790` is one of the SSL/TLS services.

<img width="956" height="1004" alt="Nmap scan results" src="https://github.com/user-attachments/assets/d20f95d2-5ccf-40f6-afb7-a24ceebe9c7d" />

**Connecting to the SSL/TLS service:**

```bash
ncat --ssl localhost 31790
```

- `ncat`: Establishes a network connection.
- `--ssl`: Enables SSL/TLS encryption.
- `localhost 31790`: Connects to port `31790` on the local machine.

Submit the current `bandit16` password. The service responds with an SSH private key for the next level.

<img width="663" height="831" alt="SSH private key returned by the service" src="https://github.com/user-attachments/assets/56c8fd29-623d-42d2-a887-115e4922626a" />

**Next step:** Save the private key to a file and set its permissions to `600` before using it to connect as `bandit17`.

## Level 17 → 18 — Comparing Files

**Objective:** Find the password for `bandit18` by identifying the only line that differs between `passwords.old` and `passwords.new`.

**Comparing the files:**

```bash
diff passwords.old passwords.new
```
<img width="487" height="135" alt="image" src="https://github.com/user-attachments/assets/0423bbde-7892-45ff-ad0f-6cb0ffc6fe4e" />

**Password:** `OQxXZjELndr90zuhOTDYBEomI0SZITXI`

## Level 18 → 19 — Bypassing the Login Shell

**Objective:** Retrieve the password for `bandit19` from the `readme` file despite the modified `.bashrc` automatically logging you out.

**Reading the file directly through SSH:**

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

Instead of opening an interactive shell, SSH executes `cat readme` directly on the remote machine and displays its contents.

<img width="799" height="322" alt="image" src="https://github.com/user-attachments/assets/6824d06f-7ac1-4920-a741-514e51314d7f" />

**Password:** `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`

## Level 19 → 20 — Setuid Binary

**Objective:** Use the provided setuid binary to access the password for `bandit20`.

**Executing the binary:**

```bash
./bandit20-do
```

Running the binary without arguments displays its usage instructions. It allows commands to be executed with the privileges of its owner (`bandit20`).

**Reading the next level's password:**

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```

The binary executes `cat` with `bandit20` privileges, allowing access to the otherwise restricted password file.

<img width="618" height="302" alt="image" src="https://github.com/user-attachments/assets/1e56f4ab-cbb3-420d-8450-05b743a4a9ab" />

**Password:** `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`


## Level 20 → 21 — Setuid & Netcat

**Objective:** Retrieve the password for `bandit21` by connecting to a local listening port and submitting the current `bandit20` password.

**Starting a local listener:**

```bash
nc -lvnp 7272
```

This starts a Netcat listener on port `7272`, waiting for an incoming connection.

**Connecting with the setuid binary:**

Open another SSH session as `bandit20` and run:

```bash
./suconnect 7272
```

The binary connects to `localhost:7272` and waits for a line of text. Submit the current `bandit20` password in the Netcat listener.

If the password is correct, the binary sends the password for `bandit21` through the connection.

<img width="428" height="167" alt="image" src="https://github.com/user-attachments/assets/dfe9fb39-dc53-497f-b56e-85164f6ea4e1" />

<img width="380" height="105" alt="image" src="https://github.com/user-attachments/assets/262af1cd-7183-43f2-b39f-0d50c9e41ffe" />

**Password:** `bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY`



## Level 21 → 22 — Cron Jobs

**Objective:** Retrieve the password for `bandit22` by investigating a program that runs automatically through cron.

**Inspecting cron configuration:**

```bash
cd /etc/cron.d/
ls
```

The `/etc/cron.d/` directory contains system-wide cron job configurations.

**Reading the Bandit cron job:**

```bash
cat cronjob_bandit22
```

The configuration reveals that `/usr/bin/cronjob_bandit22.sh` runs as `bandit22` every minute.

**Inspecting the scheduled script:**

```bash
cat /usr/bin/cronjob_bandit22.sh
```

The script contains the logic executed by cron. Investigating it reveals how the next level's password is made accessible.

<img width="664" height="337" alt="image" src="https://github.com/user-attachments/assets/663b5060-d4fc-4057-9d21-f04c588a76e0" />

**Password:** `RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz`


## Level 22 → 23 — Cron Jobs & MD5 Hashing

**Objective:** Retrieve the password for `bandit23` by investigating the scheduled cron job and understanding the script it executes.

**Inspecting cron configuration:**

```bash
cd /etc/cron.d/
ls
cat cronjob_bandit23
```

The configuration identifies the script executed periodically by cron.

**Inspecting the scheduled script:**

```bash
cat /usr/bin/cronjob_bandit23.sh
```

The script contains the logic used to generate a temporary filename and copy the password into it.

**Calculating the temporary filename:**

```bash
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
```

- `echo`: Outputs the specified text.
- `md5sum`: Calculates its MD5 hash.
- `cut -d ' ' -f 1`: Extracts the hash from the output.

**Reading the password:**

```bash
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
```

The temporary file contains the password for the next level.

<img width="634" height="452" alt="image" src="https://github.com/user-attachments/assets/5c4ee63c-7582-436c-96ff-8080fde0da36" />

**Password:** `gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw`

## Level 23 → 24 — Cron Jobs & Script Execution

**Objective:** Retrieve the password for `bandit24` by exploiting a cron job that executes scripts owned by `bandit23`.

**Inspecting cron configuration:**

```bash
cd /etc/cron.d/
cat cronjob_bandit24
```

**Inspecting the scheduled script:**

```bash
cat /usr/bin/cronjob_bandit24.sh
```

The script runs as `bandit24` every minute. It checks the ownership of files in `/var/spool/bandit24/foo`, executes regular files owned by `bandit23`, and deletes them afterward.

**Creating a custom script:**

```bash
#!/bin/bash

echo "$(cat /etc/bandit_pass/bandit24)" > /tmp/password.txt
```

The script reads the `bandit24` password and writes it to `/tmp/password.txt`.

After placing the script in `/var/spool/bandit24/foo/`, make it executable and wait for cron to run it.

**Retrieving the password:**

```bash
cat /tmp/password.txt
```

<img width="817" height="802" alt="image" src="https://github.com/user-attachments/assets/05caec70-0170-453c-9635-21f042ea8499" />


**Password:** `hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv`


## Level 24 → 25 — Brute-Force Attack

**Objective:** Retrieve the password for `bandit25` by brute-forcing a secret 4-digit PIN required by a service listening on port `30002`.

**Connecting to the service:**

```bash
nc localhost 30002
```

The service requires the current `bandit24` password and a 4-digit PIN, separated by a space.

**Creating the Python brute-forcer:**

```python
import socket

HOST = "localhost"
PORT = 30002
PASSWORD = "hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv"

with socket.create_connection((HOST, PORT)) as s:
    print(s.recv(4096).decode())

    for pin in range(10000):
        attempt = f"{PASSWORD} {pin:04d}\n"
        s.sendall(attempt.encode())

        response = s.recv(4096).decode()

        if "Wrong" not in response:
            print(f"[+] PIN found: {pin:04d}")
            print(response)
            break
```

The script tests all 10,000 possible PINs (`0000`–`9999`) over a single TCP connection.

**Executing the script:**

```bash
python3 bruteforcer.py
```

The correct PIN was `1141`, and the service returned the next level's password.

<img width="1407" height="822" alt="image" src="https://github.com/user-attachments/assets/0a32f670-4333-4ce4-bca8-1cf73c1fafcc" />

**Password:** `SoHfqMOEqIX2IYKVciZxvgpR9a2Djx4P`















## Level 25 → 26 — SSH & Shell Escape

**Objective:** Break out of the restricted login shell used by `bandit26` and retrieve the next level's password.

**Identifying the login shell:**

```bash
cat /etc/passwd | grep "bandit26"
```

<img width="697" height="78" alt="image" src="https://github.com/user-attachments/assets/099ae6ae-8e6e-443c-8dbb-2761957fc1f7" />


The output reveals that `bandit26` uses `/usr/bin/showtext` instead of `/bin/bash`.

**Inspecting the shell script:**

```bash
cat /usr/bin/showtext
```

<img width="381" height="170" alt="image" src="https://github.com/user-attachments/assets/baf1598a-9b66-4229-9004-cef349757355" />


The script sets the terminal type and executes `more` to display `~/text.txt`.

```bash
#!/bin/sh

export TERM=linux

exec more ~/text.txt
exit 0
```

**Connecting using the SSH private key:**

```bash
ssh -i ./bandit26.sshkey bandit26@localhost -p 2220
```

Before connecting, resize the terminal window so that the displayed text does not fit on the screen. This keeps `more` open in interactive mode.

<img width="865" height="156" alt="image" src="https://github.com/user-attachments/assets/ab31616b-78c7-42c8-a2a7-d487ca9f5b2d" />
<img width="603" height="160" alt="image" src="https://github.com/user-attachments/assets/673802a4-ff44-45af-af22-e354401647f4" />


**Escaping the restricted shell:**

Press `v` inside `more` to open the text in `vi`.

In `vi`, execute:

```vim
:set shell=/bin/bash
:shell
```

This launches Bash and provides an interactive shell as `bandit26`.


<img width="514" height="130" alt="image" src="https://github.com/user-attachments/assets/330fe185-6f0b-446c-a99b-516512002d53" />

**Password:** `jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ`

## Level 26 → 27 — Setuid Binary

**Objective:** Retrieve the password for `bandit27` using a Setuid executable owned by `bandit27`.

**Inspecting available files:**

```bash
ls
```

The directory contains the `bandit27-do` executable.

**Running the executable:**

```bash
./bandit27-do
```

Running it without arguments displays its usage information.

**Reading the password:**

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

- `./bandit27-do`: Executes the Setuid binary.
- `cat`: Reads the specified file.
- `/etc/bandit_pass/bandit27`: Contains the next level's password.

The binary executes the supplied command with `bandit27` privileges, allowing access to the password file.

<img width="575" height="184" alt="image" src="https://github.com/user-attachments/assets/07cd08fa-0bdd-4a82-ad54-c8c9a3632f2c" />

**Password:** `STJLJBRRphMxKB392CT4iOr5CbzPU9ER`

## Level 27 → 28 — Git Repository

**Objective:** Clone a remote Git repository and retrieve the password for `bandit28`.

**Cloning the repository:**

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

The command clones the remote repository to the local machine. Authenticate using the `bandit27` password when prompted.

<img width="1017" height="375" alt="image" src="https://github.com/user-attachments/assets/4bc1ecb7-ef09-41c1-af3d-c3e7dccaebd4" />

**Inspecting the repository:**

```bash
cd repo
ls
```

**Reading the README:**

```bash
cat README
```

The README file contains the password for the next level.

<img width="642" height="159" alt="image" src="https://github.com/user-attachments/assets/445ac8c0-2261-4f78-849b-5f6fa74f1d3e" />

**Password:** `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`





# Bandit Level 28 → Level 29

Let's clone the repository first.

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
```

<img width="1083" height="388" alt="Repository cloning" src="https://github.com/user-attachments/assets/8bb6b225-737d-4bc6-a8f6-3f8842c97da0" />

After cloning the repository, we navigate into it and read the `README.md` file.

```bash
cd repo
cat README.md
```

However, the password appears to be hidden:

<img width="469" height="171" alt="Hidden password in README" src="https://github.com/user-attachments/assets/a0e4d044-a44e-423a-a3d4-3da065219fbe" />

To investigate, we use `git log` to view the commit history. One commit catches our attention: `add missing data`.

```bash
git log
```

<img width="843" height="349" alt="Git commit history" src="https://github.com/user-attachments/assets/3b4b38b8-09bf-46c1-8d39-439b4d98951a" />

We can inspect the README as it existed in that earlier commit using `git checkout` followed by the commit ID.

```bash
git checkout df10da19c2625f7c59e071e16030bd587d8c409d
cat README.md
```

This allows us to view the previous version of the file, where the password is still visible.

<img width="838" height="542" alt="Previous README version" src="https://github.com/user-attachments/assets/6b2156b3-b718-4372-a7ee-d0c82b980579" />

**Password:** `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`



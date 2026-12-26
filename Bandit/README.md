# OverTheWire: Bandit

My walkthrough of [OverTheWire Bandit](https://overthewire.org/wargames/bandit/), documenting the commands I use and how I solve each Linux challenge.


## Level Index

| Level | Summary |
|---|---|
| [0](#level-0--ssh-access) | Connect to the server over SSH |
| [0 → 1](#level-0--1--reading-files) | Read a file with `cat` |
| [1 → 2](#level-1--2--special-filenames) | Read a file named `-` |
| [2 → 3](#level-2--3--spaces-in-filenames) | Handle spaces and dashes in a filename |
| [3 → 4](#level-3--4--hidden-files) | List hidden files with `ls -la` |
| [4 → 5](#level-4--5--file-identification) | Identify readable files with `file` |
| [5 → 6](#level-5--6--searching-by-file-attributes) | Find a file by size and type |
| [6 → 7](#level-6--7--file-ownership) | Find a file by owner and group |
| [7 → 8](#level-7--8--searching-text) | Search text with `grep` |
| [8 → 9](#level-8--9--finding-unique-lines) | Isolate a unique line with `sort` and `uniq` |
| [9 → 10](#level-9--10--extracting-printable-strings) | Extract text from data with `strings` |
| [10 → 11](#level-10--11--base64-decoding) | Decode Base64 |
| [11 → 12](#level-11--12--rot13) | Reverse ROT13 with `tr` |
| [12 → 13](#level-12--13--hexdump--recursive-decompression) | Rebuild a hexdump and decompress its layers |
| [13 → 14](#level-13--14--ssh-private-key-authentication) | Log in with an SSH private key |
| [14 → 15](#level-14--15--nmap--netcat) | Send data to a local port with `nc` |
| [15 → 16](#level-15--16--ssltls-with-openssl) | Connect over SSL/TLS with `openssl` |
| [16 → 17](#level-16--17--nmap--ssltls) | Scan a port range for the right SSL service |
| [17 → 18](#level-17--18--comparing-files) | Compare two files with `diff` |
| [18 → 19](#level-18--19--bypassing-the-login-shell) | Run a command without an interactive shell |
| [19 → 20](#level-19--20--setuid-binary) | Read a file through a setuid binary |
| [20 → 21](#level-20--21--setuid--netcat) | Pair a Netcat listener with a setuid binary |
| [21 → 22](#level-21--22--cron-jobs) | Inspect a cron job and its script |
| [22 → 23](#level-22--23--cron-jobs--md5-hashing) | Predict an MD5-based filename |
| [23 → 24](#level-23--24--cron-jobs--script-execution) | Get cron to run your own script |
| [24 → 25](#level-24--25--brute-force-attack) | Brute-force a 4-digit PIN with Python |
| [25 → 26](#level-25--26--ssh--shell-escape) | Escape from `more` through `vi` |
| [26 → 27](#level-26--27--setuid-binary) | Use another setuid binary |
| [27 → 28](#level-27--28--git-repository) | Clone a Git repository |
| [28 → 29](#bandit-level-28--level-29) | Recover data from commit history |
| [29 → 30](#bandit-level-29--level-30) | Look in other branches |
| [30 → 31](#bandit-level-30--level-31) | Inspect Git tags |
| [31 → 32](#bandit-level-31--level-32) | Commit and push a file |
| [32 → 33](#bandit-level-32--level-33) | Escape an uppercase shell |

---

## Level 0 — SSH Access

**Objective:** Connect to the Bandit server using SSH.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

<img width="823" height="779" alt="Level 0 SSH connection" src="https://github.com/user-attachments/assets/f7744525-6354-4721-a1e3-193cceed9db3" />

[⬆ Back to index](#level-index)

## Level 0 → 1 — Reading Files

**Objective:** Find the password in `readme`, located in the home directory.

```bash
cat readme
```

<img width="933" height="286" alt="Level 0 to 1 solution" src="https://github.com/user-attachments/assets/9fa75ce7-85a2-4811-b97c-08e61e9c235c" />

**Password:** `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

[⬆ Back to index](#level-index)

## Level 1 → 2 — Special Filenames

**Objective:** Read a file named `-` in the home directory.

```bash
cat ./-
```

Since the filename is `-`, we add `./` so `cat` treats it as a filename instead of an option.

<img width="394" height="165" alt="image" src="https://github.com/user-attachments/assets/94f1a4b3-3872-4703-99d2-07f0371fe90a" />

**Password:** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

[⬆ Back to index](#level-index)

## Level 2 → 3 — Spaces in Filenames

**Objective:** Read a file named `--spaces in this filename--`.

```bash
cat ./--spaces\ in\ this\ filename--
```

The backslashes escape the spaces, allowing the shell to interpret the whole name as a single filename.

<img width="710" height="250" alt="image" src="https://github.com/user-attachments/assets/a9050c21-5f40-4c6e-bbbe-b57da9808806" />

**Password:** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

[⬆ Back to index](#level-index)

## Level 3 → 4 — Hidden Files

**Objective:** Find the password in a hidden file inside `inhere`.

```bash
cd inhere
ls -la
```

The `-a` option also displays hidden files, whose names start with a `.`.

<img width="636" height="296" alt="Level 3 to 4 solution" src="https://github.com/user-attachments/assets/d7d50fe2-3e22-4b98-99fa-b60ceade9d19" />

**Password:** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

[⬆ Back to index](#level-index)

## Level 4 → 5 — File Identification

**Objective:** Find the only human-readable file inside `inhere`.

```bash
file ./*
```

We use `file` to check the type of each file and identify the one that contains readable text.

<img width="820" height="401" alt="Level 4 to 5 solution" src="https://github.com/user-attachments/assets/98ca3ede-633b-4238-9d68-b73625a7121d" />

**Password:** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

[⬆ Back to index](#level-index)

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

[⬆ Back to index](#level-index)

## Level 6 → 7 — File Ownership

**Objective:** Find a 33-byte file owned by user `bandit7` and group `bandit6`.

```bash
find / -type f -size 33c -user bandit7 -group bandit6 2>/dev/null
```

We search from the filesystem root and filter by file size, owner and group. The `2>/dev/null` part hides permission errors.

<img width="772" height="108" alt="Level 6 to 7 solution" src="https://github.com/user-attachments/assets/f0b230f3-8f24-4d0d-b72a-06a4b1c74e3b" />

**Password:** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

[⬆ Back to index](#level-index)

## Level 7 → 8 — Searching Text

**Objective:** Find the password in `data.txt`, next to the word `millionth`.

```bash
grep "millionth" data.txt
```

`grep` searches `data.txt` and displays the line containing the word `millionth`.

<img width="485" height="63" alt="Level 7 to 8 solution" src="https://github.com/user-attachments/assets/b1cb7bc5-7ba8-4a35-8b6e-819e87de95bc" />

**Password:** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

[⬆ Back to index](#level-index)

## Level 8 → 9 — Finding Unique Lines

**Objective:** Find the only line in `data.txt` that occurs once.

```bash
sort data.txt | uniq -u
```

First, `sort` puts identical lines together. Then `uniq -u` displays only the lines that appear once.

<img width="416" height="77" alt="Level 8 to 9 solution" src="https://github.com/user-attachments/assets/09b35ebb-35ba-47fd-93ae-593373b9ebe5" />

**Password:** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

[⬆ Back to index](#level-index)

## Level 9 → 10 — Extracting Printable Strings

**Objective:** Find a human-readable string in `data.txt`, preceded by several `=` characters.

```bash
strings data.txt | grep "="
```

`strings` extracts readable text from the file, and `grep` filters the output for lines containing `=`.

<img width="453" height="369" alt="image" src="https://github.com/user-attachments/assets/d1862d53-b7d5-41db-910f-3f65eccf35e9" />

**Password:** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

[⬆ Back to index](#level-index)

## Level 10 → 11 — Base64 Decoding

**Objective:** Retrieve the password stored in `data.txt`, which contains Base64-encoded data.

```bash
base64 -d data.txt
```

We use `base64 -d` to decode the contents of `data.txt` and display the result as readable text.

<img width="472" height="143" alt="image" src="https://github.com/user-attachments/assets/91bd6fa0-e15d-4aa6-a879-ecb7b454c524" />

**Password:** `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

[⬆ Back to index](#level-index)

## Level 11 → 12 — ROT13

**Objective:** Retrieve the password stored in `data.txt`, where all lowercase and uppercase letters have been rotated by 13 positions.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

`cat` displays the file and pipes its contents to `tr`. The `tr` command rotates each letter by 13 positions, reversing the ROT13 transformation.

<img width="606" height="194" alt="image" src="https://github.com/user-attachments/assets/7c9206fc-f453-43c2-bcca-f2562d0a911d" />

**Password:** `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`

[⬆ Back to index](#level-index)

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

[⬆ Back to index](#level-index)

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

[⬆ Back to index](#level-index)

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

[⬆ Back to index](#level-index)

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

[⬆ Back to index](#level-index)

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

[⬆ Back to index](#level-index)

## Level 18 → 19 — Bypassing the Login Shell

**Objective:** Retrieve the password for `bandit19` from the `readme` file despite the modified `.bashrc` automatically logging you out.

**Reading the file directly through SSH:**

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

Instead of opening the restricted interactive shell, SSH runs `cat readme` directly on the remote machine and prints the file contents.

<img width="799" height="322" alt="image" src="https://github.com/user-attachments/assets/6824d06f-7ac1-4920-a741-514e51314d7f" />

**Password:** `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`

[⬆ Back to index](#level-index)

## Level 19 → 20 — Setuid Binary

**Objective:** Use the provided setuid binary to access the password for `bandit20`.

**Executing the binary:**

```bash
./bandit20-do
```

First, we run the binary without arguments to see how to use it. The binary lets us execute commands with its owner's (`bandit20`) privileges.

**Reading the next level's password:**

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```

Here, `bandit20-do` runs `cat` with `bandit20` privileges, so we can read the password file.

<img width="618" height="302" alt="image" src="https://github.com/user-attachments/assets/1e56f4ab-cbb3-420d-8450-05b743a4a9ab" />

**Password:** `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`

[⬆ Back to index](#level-index)


## Level 20 → 21 — Setuid & Netcat

**Objective:** Retrieve the password for `bandit21` by connecting to a local listening port and submitting the current `bandit20` password.

**Starting a local listener:**

```bash
nc -lvnp 7272
```

This starts a Netcat listener on port `7272` and waits for the other connection.

**Connecting with the setuid binary:**

Open another SSH session as `bandit20` and run:

```bash
./suconnect 7272
```

The binary connects to `localhost:7272` and waits for input. We submit the current `bandit20` password through the Netcat listener.

If the password is correct, the service sends us the password for `bandit21` through the same connection.

<img width="428" height="167" alt="image" src="https://github.com/user-attachments/assets/dfe9fb39-dc53-497f-b56e-85164f6ea4e1" />

<img width="380" height="105" alt="image" src="https://github.com/user-attachments/assets/262af1cd-7183-43f2-b39f-0d50c9e41ffe" />

**Password:** `bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY`

[⬆ Back to index](#level-index)

## Level 21 → 22 — Cron Jobs

**Objective:** Retrieve the password for `bandit22` by investigating a program that runs automatically through cron.

**Inspecting cron configuration:**

```bash
cd /etc/cron.d/
ls
```

The `/etc/cron.d/` directory contains the system-wide cron job configuration files.

**Reading the Bandit cron job:**

```bash
cat cronjob_bandit22
```

The configuration shows that `/usr/bin/cronjob_bandit22.sh` runs as `bandit22` every minute.

**Inspecting the scheduled script:**

```bash
cat /usr/bin/cronjob_bandit22.sh
```

Next, we inspect the script to understand what cron executes and where it makes the password available.

<img width="664" height="337" alt="image" src="https://github.com/user-attachments/assets/663b5060-d4fc-4057-9d21-f04c588a76e0" />

**Password:** `RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz`

[⬆ Back to index](#level-index)

## Level 22 → 23 — Cron Jobs & MD5 Hashing

**Objective:** Retrieve the password for `bandit23` by investigating the scheduled cron job and understanding the script it executes.

**Inspecting cron configuration:**

```bash
cd /etc/cron.d/
ls
cat cronjob_bandit23
```

The configuration tells us which script cron executes periodically.

**Inspecting the scheduled script:**

```bash
cat /usr/bin/cronjob_bandit23.sh
```

We inspect the script to understand how it generates a temporary filename and copies the password into that file.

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

The password is now stored in this temporary file, so we can read it with `cat`.

<img width="634" height="452" alt="image" src="https://github.com/user-attachments/assets/5c4ee63c-7582-436c-96ff-8080fde0da36" />

**Password:** `gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw`

[⬆ Back to index](#level-index)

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

The script runs as `bandit24` every minute. It checks the files in `/var/spool/bandit24/foo`, executes regular files owned by `bandit23`, and deletes them afterward.

**Creating a custom script:**

```bash
#!/bin/bash

echo "$(cat /etc/bandit_pass/bandit24)" > /tmp/password.txt
```

Our script reads the `bandit24` password and saves it to `/tmp/password.txt`.

We place the script in `/var/spool/bandit24/foo/`, make it executable, and wait for cron to run it.

**Retrieving the password:**

```bash
cat /tmp/password.txt
```

<img width="817" height="802" alt="image" src="https://github.com/user-attachments/assets/05caec70-0170-453c-9635-21f042ea8499" />


**Password:** `hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv`

[⬆ Back to index](#level-index)


## Level 24 → 25 — Brute-Force Attack

**Objective:** Retrieve the password for `bandit25` by brute-forcing a secret 4-digit PIN required by a service listening on port `30002`.

**Connecting to the service:**

```bash
nc localhost 30002
```

The service asks us to enter the current `bandit24` password followed by a 4-digit PIN, with a space between them.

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

The script tries all 10,000 possible PINs (`0000`–`9999`) using a single TCP connection.

**Executing the script:**

```bash
python3 bruteforcer.py
```

The correct PIN turned out to be `1141`, and the service returned the password for `bandit25`.

<img width="1407" height="822" alt="image" src="https://github.com/user-attachments/assets/0a32f670-4333-4ce4-bca8-1cf73c1fafcc" />

**Password:** `SoHfqMOEqIX2IYKVciZxvgpR9a2Djx4P`

[⬆ Back to index](#level-index)


## Level 25 → 26 — SSH & Shell Escape

**Objective:** Break out of the restricted login shell used by `bandit26` and retrieve the next level's password.

**Identifying the login shell:**

```bash
cat /etc/passwd | grep "bandit26"
```

<img width="697" height="78" alt="image" src="https://github.com/user-attachments/assets/099ae6ae-8e6e-443c-8dbb-2761957fc1f7" />


From the output, we can see that `bandit26` uses `/usr/bin/showtext` instead of the usual `/bin/bash`.

**Inspecting the shell script:**

```bash
cat /usr/bin/showtext
```

<img width="381" height="170" alt="image" src="https://github.com/user-attachments/assets/baf1598a-9b66-4229-9004-cef349757355" />


The script sets the terminal type, then runs `more` to display the contents of `~/text.txt`.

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

Before connecting, we make the terminal window small enough that the text does not fit on the screen. This keeps `more` open so we can interact with it.

<img width="865" height="156" alt="image" src="https://github.com/user-attachments/assets/ab31616b-78c7-42c8-a2a7-d487ca9f5b2d" />
<img width="603" height="160" alt="image" src="https://github.com/user-attachments/assets/673802a4-ff44-45af-af22-e354401647f4" />


**Escaping the restricted shell:**

Press `v` inside `more` to open the text in `vi`.

In `vi`, execute:

```vim
:set shell=/bin/bash
:shell
```

This launches Bash and gives us an interactive shell as `bandit26`.


<img width="514" height="130" alt="image" src="https://github.com/user-attachments/assets/330fe185-6f0b-446c-a99b-516512002d53" />

**Password:** `jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ`

[⬆ Back to index](#level-index)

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

Running it without arguments displays the usage information.

**Reading the password:**

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

- `./bandit27-do`: Executes the Setuid binary.
- `cat`: Reads the specified file.
- `/etc/bandit_pass/bandit27`: Contains the next level's password.

The binary runs the command we provide with `bandit27` privileges, which allows us to read the password file.

<img width="575" height="184" alt="image" src="https://github.com/user-attachments/assets/07cd08fa-0bdd-4a82-ad54-c8c9a3632f2c" />

**Password:** `STJLJBRRphMxKB392CT4iOr5CbzPU9ER`

[⬆ Back to index](#level-index)

## Level 27 → 28 — Git Repository

**Objective:** Clone a remote Git repository and retrieve the password for `bandit28`.

**Cloning the repository:**

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

This clones the remote repository to our local machine. When prompted, we enter the same password used for `bandit27`.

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

The README contains the password for the next level.

<img width="642" height="159" alt="image" src="https://github.com/user-attachments/assets/445ac8c0-2261-4f78-849b-5f6fa74f1d3e" />

**Password:** `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`

[⬆ Back to index](#level-index)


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

To investigate further, we use `git log` to view the commit history. One commit catches our attention: `add missing data`.

```bash
git log
```

<img width="843" height="349" alt="Git commit history" src="https://github.com/user-attachments/assets/3b4b38b8-09bf-46c1-8d39-439b4d98951a" />

We can go back to that version of the README by using `git checkout` followed by the commit ID.

```bash
git checkout df10da19c2625f7c59e071e16030bd587d8c409d
cat README.md
```

Now we can read the previous version of the file, where the password is still visible.

<img width="838" height="542" alt="Previous README version" src="https://github.com/user-attachments/assets/6b2156b3-b718-4372-a7ee-d0c82b980579" />

**Password:** `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`

[⬆ Back to index](#level-index)


# Bandit Level 29 → Level 30

After cloning the repository, we try to read the `README.md` file.

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
cd repo
cat README.md
```

<img width="485" height="169" alt="README says no passwords in production" src="https://github.com/user-attachments/assets/a715b26f-379e-4efc-8b16-984af0e0f576" />

It says there are no passwords in production. Luckily, we can use `git branch -a` to list all available branches, including remote ones.

```bash
git branch -a
```

<img width="489" height="132" alt="Available Git branches" src="https://github.com/user-attachments/assets/458a52a5-2e43-45ed-8da8-6655367dab89" />

We can see a `dev` branch, so let's switch to it and check the README again.

```bash
git switch dev
cat README.md
```

<img width="501" height="309" alt="image" src="https://github.com/user-attachments/assets/7cbde13c-09ad-4d4f-bc2c-68704bf004d0" />

**Password:** `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX`

[⬆ Back to index](#level-index)


# Bandit Level 30 → Level 31

After cloning the repo and trying to read the `README.md` file, we get the following:

<img width="487" height="122" alt="README output" src="https://github.com/user-attachments/assets/4541ed28-bbe5-4ccb-a399-5f42cded3ee7" />

Funny. Let's enumerate the `.git` directory and see if we can find anything interesting.

```bash
cd .git
ls
cat packed-refs
```

<img width="736" height="189" alt="Git directory and packed refs" src="https://github.com/user-attachments/assets/633b0ac9-73f3-450b-a636-976b427f3a92" />

We find an interesting Git tag called `secret` under `refs/tags/`. Let's try displaying it using `git show`.

```bash
git show secret
```

<img width="542" height="64" alt="Secret tag output" src="https://github.com/user-attachments/assets/7e68fcb7-cb4c-4347-be93-3373eb32460d" />

**Password:** `82NkymblpGBYmIXG6ZQ8YldBYstHpfUf`


[⬆ Back to index](#level-index)


# Bandit Level 31 → Level 32

After cloning the repo and trying to read the `README.md` file, we get the following:

<img width="607" height="165" alt="README output" src="https://github.com/user-attachments/assets/010d8188-eca2-462f-b4e5-f71b8bdb1fa1" />

Let's try creating a file named `key.txt` with the content `May I come in?`.

```bash
echo "May I come in?" > key.txt
git add key.txt
git commit -m "Add key.txt"
```

<img width="691" height="406" alt="Creating and committing key.txt" src="https://github.com/user-attachments/assets/8524fe6c-5851-45ee-b71f-d70257db7938" />

When pushing our commit, Git asks us to authenticate with credentials. We can use dummy credentials.

<img width="918" height="778" alt="Authentication and successful push" src="https://github.com/user-attachments/assets/17670bf1-7759-4ea9-971d-76028e73ad7b" />

**Password:** `pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT`


[⬆ Back to index](#level-index)

# Bandit Level 32 → Level 33

Upon connecting via SSH, we get the following:

<img width="304" height="204" alt="Uppercase shell" src="https://github.com/user-attachments/assets/a7f9ad28-6af8-4feb-a61d-4bef88e66ae3" />

To escape the uppercase shell, we can enter `$0` to spawn a new shell. Let's try it and see if it works.

```bash
$0
```

<img width="122" height="87" alt="New shell" src="https://github.com/user-attachments/assets/cc4459b3-372a-480f-96b4-b02b3f3880ba" />

Nice! We now have access to a normal shell. Let's retrieve the password for `bandit33`.

```bash
cat /etc/bandit_pass/bandit33
```

<img width="913" height="507" alt="Bandit33 password" src="https://github.com/user-attachments/assets/b1c53785-8c85-41f7-bbfb-3c8bdb25dc11" />

**Password:** `u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM`

[⬆ Back to index](#level-index)

And that's a wrap for the Bandit wargame on OverTheWire! Hope you enjoyed the walkthrough. See you in the next one! :)


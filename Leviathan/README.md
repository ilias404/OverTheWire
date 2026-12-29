# Leviathan

Write-up for the [OverTheWire Leviathan](https://overthewire.org/wargames/leviathan/) wargame.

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

We start by logging in to the machine:

```bash
ssh leviathan0@leviathan.labs.overthewire.org -p 2223
```

- **Username:** `leviathan0`
- **Password:** `leviathan0`

Once we're in, let's list the contents of the current directory:

```bash
ls -la
```

<img width="629" height="195" alt="Listing of the home directory" src="https://github.com/user-attachments/assets/d2e6856f-5ba3-489b-a07b-e40f3716bc88" />

`.backup` seems like an interesting directory, so let's check it out:

```bash
cd .backup
ls -la
```

<img width="669" height="156" alt="Contents of the .backup directory" src="https://github.com/user-attachments/assets/b052848c-eb6f-4ae5-bf68-440a60c83be9" />

We find an HTML document that seems a bit too large for what we'd expect. Let's take a look at its contents:

```bash
head -n 20 bookmarks.html
```

<img width="1616" height="445" alt="Sample of bookmarks.html" src="https://github.com/user-attachments/assets/e9851695-ca41-4eb1-ad6c-1f13ca1c982b" />

Looks like it's a collection of bookmarks. Let's search for something more specific using `grep`, such as `password` or `leviathan`:

```bash
grep -i "password" bookmarks.html
```

<img width="1309" height="94" alt="grep output revealing the password" src="https://github.com/user-attachments/assets/2cacdad7-ea53-4cdc-9e6e-a5f27171d7e4" />

Bingo.

**Password:** `PiXaSWQqHq`

[⬆ Back to Index](#index)

---

## Level 1 → 2

> `ltrace` is a Linux debugging and dynamic-analysis utility that intercepts and records calls a program makes to shared libraries, along with received signals and (optionally) system calls.

Let's start by listing the contents of the current directory.

<img width="637" height="178" alt="Listing showing the check binary" src="https://github.com/user-attachments/assets/4d12503c-b5cc-4230-b9a7-58d3c2a92fc6" />

Interesting, we see a binary file named `check`. Let's execute it and see what it does.

<img width="303" height="84" alt="check asking for a password" src="https://github.com/user-attachments/assets/b75d56c3-94be-4254-aa72-5d16dc4820a2" />

Looks like it checks for a password. If we provide the correct one, it might give us access to a shell with the privileges of `leviathan2`.

Let's use `ltrace` and see if we can find something interesting:

<img width="682" height="267" alt="ltrace output showing the string comparison" src="https://github.com/user-attachments/assets/b03e1fa6-d9aa-44f8-b877-007b57483d8a" />

Well, it looks like the program compares our input with the string `sex`. So, if we enter `sex` as our password...

<img width="306" height="66" alt="Shell obtained after entering the password" src="https://github.com/user-attachments/assets/e3fc6670-c602-45c6-be82-8d84361ca35b" />

Nice! Looks like we got a shell. Now let's get the password of `leviathan2` from `/etc/leviathan_pass`:

<img width="366" height="98" alt="Reading the leviathan2 password" src="https://github.com/user-attachments/assets/515ac21e-acd5-4cdb-b2bb-8f41d10e0c58" />

**Password:** `ERJ9jTYWXE`

[⬆ Back to Index](#index)

---

## Level 2 → 3

Let's start by listing the contents of the current directory:

```bash
ls -la
```

<img width="628" height="176" alt="Listing of the home directory" src="https://github.com/user-attachments/assets/e3c59210-e2b5-4e40-8aad-7a9bcdd2d568" />

Looks like we have another binary to work with. Let's see what this one does.

<img width="335" height="86" alt="Running the binary" src="https://github.com/user-attachments/assets/2417b9b3-a800-4551-b594-ba55ce367714" />

Looks like it's a file printer, which means...

<img width="626" height="63" alt="Attempt to print the password file" src="https://github.com/user-attachments/assets/f8e6f1d5-b874-4b36-af19-83b968ce0fe7" />

Should've guessed... Looks like we're going to need a different approach.

First, let's check whether the file printer can print files from our current directory:

<img width="583" height="175" alt="Printing a file we created" src="https://github.com/user-attachments/assets/9ab65d2d-3bb8-4c32-a10b-4d082b679510" />

It does. Let's use `ltrace` to investigate what happens behind the scenes:

<img width="848" height="346" alt="ltrace output of the file printer" src="https://github.com/user-attachments/assets/a611750a-611b-4118-b0ec-568485b700ee" />

The command being executed is `/bin/cat %s`, with `%s` replaced by the filename we provide.

Since the program uses `system()` to execute the command, we might be able to exploit **command injection** by supplying a filename containing shell metacharacters.

Let's try creating a file named `file;sh`. In the best-case scenario, we might be able to trigger a shell:

<img width="722" height="270" alt="Command injection through the filename" src="https://github.com/user-attachments/assets/b3f7ca29-a8ea-45bf-9d08-3e8a864e6afa" />

Bingo! We got a shell.

The program calls `access()` on the whole filename, which checks permissions as the real user (`leviathan2`), so our own file `file;sh` passes. `system()` then runs `/bin/cat file;sh`, where `;` splits it into two commands, and `sh` runs with `leviathan3` privileges.

Let's read the password for `leviathan3` from `/etc/leviathan_pass`:

<img width="364" height="129" alt="Reading the leviathan3 password" src="https://github.com/user-attachments/assets/2ea3e202-5b69-454b-9384-8211d876b48b" />

**Password:** `PiEpxxknZH`

[⬆ Back to Index](#index)

---

## Level 3 → 4

Upon listing the contents of the home directory, we find a SUID binary named `level3`. Let's see what it does:

<img width="318" height="94" alt="Running level3" src="https://github.com/user-attachments/assets/893fb9fa-6583-492c-aae8-ae90a2487d38" />

It asks us for a password. Let's use `ltrace` to investigate what's happening behind the scenes:

<img width="462" height="220" alt="ltrace output of level3" src="https://github.com/user-attachments/assets/629f0e81-6fdb-4b12-8bc4-95e43e80eb16" />

It compares our input against `snlprintf`. Let's use it as our password and see what happens:

<img width="452" height="256" alt="Shell obtained under ltrace" src="https://github.com/user-attachments/assets/53f301f8-6633-40ad-a6c1-52ca3d4bc16b" />

Nice! We got a shell. However, after running `whoami`, we're still running as `leviathan3`. This is because SUID privileges are dropped when a program is traced by `ltrace`.

Let's execute the `level3` binary again, this time without `ltrace`:

<img width="296" height="128" alt="Shell as leviathan4" src="https://github.com/user-attachments/assets/b71112a7-9026-4456-9065-eb92207ae85c" />

It worked, and we now have a shell as `leviathan4`!

Time to retrieve the password:

<img width="376" height="73" alt="Reading the leviathan4 password" src="https://github.com/user-attachments/assets/ce4b5dfe-a1e4-45e9-b223-9e805742ce78" />

**Password:** `XIyBbRwAPt`

[⬆ Back to Index](#index)

---

## Level 4 → 5

Upon listing the contents of the home directory, we find a particularly interesting directory called `.trash`. Let's see what it contains:

<img width="905" height="136" alt="Contents of the .trash directory" src="https://github.com/user-attachments/assets/2f9f5869-108c-4dce-b904-481164e393e8" />

We get a sequence of binary digits. Let's try converting it from binary to text and see what it says:

<img width="608" height="503" alt="Binary to text conversion" src="https://github.com/user-attachments/assets/b5c4574e-3959-403c-9bae-3836e08ec6f8" />

Well, looks like we've found our password for the next level!

**Password:** `Bub9gZ3BGU`

[⬆ Back to Index](#index)

---

## Level 5 → 6

Upon listing the contents of the home directory, we find a SUID binary named `leviathan5`. Let's see what it does:

<img width="532" height="164" alt="Running leviathan5" src="https://github.com/user-attachments/assets/12223b7f-aaa6-4687-b73b-b21677b7c097" />

It tries to open a file located at `/tmp/file.log`. Let's create this file to better understand what the binary does:

<img width="486" height="606" alt="Creating /tmp/file.log and running the binary" src="https://github.com/user-attachments/assets/f0df8a95-1928-4a97-950b-52dae4e7c109" />

It reads the contents of `/tmp/file.log` and deletes it afterwards.

Let's use a symbolic link to redirect the program to `/etc/leviathan_pass/leviathan6` instead:

```bash
ln -s /etc/leviathan_pass/leviathan6 /tmp/file.log
./leviathan5
```

<img width="692" height="85" alt="Symbolic link revealing the password" src="https://github.com/user-attachments/assets/4ce793e6-1cbe-46b7-84d1-f87b7c70c7fe" />

Because the binary is SUID and doesn't check for symlinks, it follows our link and prints a file that only `leviathan6` can read.

**Password:** `JRGj9iWNOb`

[⬆ Back to Index](#index)

---

## Level 6 → 7

Upon listing the contents of the home directory, we find a SUID binary named `leviathan6`. Let's see what it does using `ltrace`:

<img width="640" height="234" alt="ltrace output of leviathan6" src="https://github.com/user-attachments/assets/b532bb6d-b587-45ce-8f8d-9650c9546cd1" />

The program takes a number as an argument and converts it into an integer using `atoi()`. However, providing an arbitrary number gives us a `Wrong` message.

<img width="556" height="139" alt="Wrong message" src="https://github.com/user-attachments/assets/a791c29b-d213-41bb-b68c-76d9690ecbf6" />

Let's inspect the binary with GDB to understand how it checks our input:

> GDB (GNU Project Debugger) is a command-line debugger that lets you start, pause, inspect, and modify running or crashed programs natively, remotely, or on simulators across Unix-like systems, Windows, and macOS. It supports languages including C, C++, Rust, Go, Fortran, Ada, and Assembly.

```bash
gdb ./leviathan6
```

After setting a breakpoint at `main`, we can disassemble the function:

```gdb
break main
run 4444
disassemble main
```

<img width="528" height="1021" alt="Disassembly of main" src="https://github.com/user-attachments/assets/18f369a9-420c-4b54-8b83-7eba56ce9cda" />

Looking through the assembly instructions, we find this interesting line:

```asm
movl $0x1bd3, -0xc(%ebp)
```

This instruction stores the value `0x1bd3` in a local variable on the stack. Converting it from hexadecimal to decimal gives us `7123`.

A little further down, a `cmp` instruction compares our input (after being converted by `atoi()`) against this stored value.

So, let's try running the binary with `7123`:

```bash
./leviathan6 7123
```

Bingo! We get a shell with `leviathan7` privileges. Now we can retrieve the password:

<img width="357" height="58" alt="Reading the leviathan7 password" src="https://github.com/user-attachments/assets/47448afc-6c1d-4a31-b473-b6ee2e896c44" />

**Password:** `3zrlkaPTfH`

[⬆ Back to Index](#index)

---

## Conclusion

Leviathan shows how small mistakes can lead to privilege escalation: hardcoded passwords, unsafe `system()` calls, symlink following and secrets left in files. The main tools used were `ltrace`, `gdb` and `grep`.

[⬆ Back to Index](#index)

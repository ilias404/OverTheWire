# Leviathan

## Leviathan 0 → 1

We start by logging in to the machine:

```bash
ssh leviathan0@leviathan.labs.overthewire.org -p 2223
```

- Username: `leviathan0`
- Password: `leviathan0`

Once we're in, let's list the contents of the current directory:

```bash
ls -la
```

<img width="629" height="195" alt="image" src="https://github.com/user-attachments/assets/d2e6856f-5ba3-489b-a07b-e40f3716bc88" />

`.backup` seems like an interesting directory, so let's check it out:

```bash
cd .backup
ls -la
```

<img width="669" height="156" alt="image" src="https://github.com/user-attachments/assets/b052848c-eb6f-4ae5-bf68-440a60c83be9" />

We find an HTML document that seems a bit too large for what we'd expect. Let's take a look at its contents:

```bash
head -n 20 bookmarks.html
```

<img width="1616" height="445" alt="image" src="https://github.com/user-attachments/assets/e9851695-ca41-4eb1-ad6c-1f13ca1c982b" />

Looks like it's a collection of bookmarks. Let's try searching for something more specific using `grep`, such as `"password"` or `"leviathan"`.

cat bookmarks.html | grep -i "password"

<img width="1309" height="94" alt="image" src="https://github.com/user-attachments/assets/2cacdad7-ea53-4cdc-9e6e-a5f27171d7e4" />

Bingo.

**Password:** `PiXaSWQqHq`


## Leviathan 1 → 2

> `ltrace` is a Linux debugging and dynamic-analysis utility that intercepts and records calls a program makes to shared libraries, along with received signals and (optionally) system calls.

Let's start by listing the contents of the current directory.

<img width="637" height="178" alt="image" src="https://github.com/user-attachments/assets/4d12503c-b5cc-4230-b9a7-58d3c2a92fc6" />

Interesting, we see a binary file named `check`. Let's execute it and see what it does.

<img width="303" height="84" alt="image" src="https://github.com/user-attachments/assets/b75d56c3-94be-4254-aa72-5d16dc4820a2" />

Looks like it checks for a password. If we provide the correct one, it might give us access to a shell with the privileges of `leviathan2`.

Let's use `ltrace` and see if we can find something interesting:

<img width="682" height="267" alt="image" src="https://github.com/user-attachments/assets/b03e1fa6-d9aa-44f8-b877-007b57483d8a" />

Well, it looks like the program compares our input with the string `sex`. So, if we enter `sex` as our password...

<img width="306" height="66" alt="image" src="https://github.com/user-attachments/assets/e3fc6670-c602-45c6-be82-8d84361ca35b" />

Nice! Looks like we got a shell. Now let's search for the password of `leviathan2` inside `/etc/leviathan_pass`:

<img width="366" height="98" alt="image" src="https://github.com/user-attachments/assets/515ac21e-acd5-4cdb-b2bb-8f41d10e0c58" />

**Password:** `ERJ9jTYWXE`

## Leviathan 2 → 3


























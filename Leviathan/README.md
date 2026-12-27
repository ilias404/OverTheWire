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



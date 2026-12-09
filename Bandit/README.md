# OverTheWire: Bandit

## About
Bandit is a wargame designed to teach Linux fundamentals
and basic security concepts through progressively challenging levels.

**Platform:** OverTheWire
**Category:** Linux / Command Line / Security Fundamentals
**Difficulty:** Beginner

---

## Level 0

### Level Goal: The goal of this level is for you to log into the game using SSH. The host to which you need to connect is bandit.labs.overthewire.org, on port 2220. The username is bandit0 and the password is bandit0. 

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

<img width="823" height="779" alt="image" src="https://github.com/user-attachments/assets/f7744525-6354-4721-a1e3-193cceed9db3" />

## Level 0 → Level 1

### Level Goal: The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.

<img width="933" height="286" alt="image" src="https://github.com/user-attachments/assets/9fa75ce7-85a2-4811-b97c-08e61e9c235c" />

**Password**: `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR` 

## Level 1 → Level 2

### Level Goal: The password for the next level is stored in a file called - located in the home directory

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

<img width="651" height="652" alt="image" src="https://github.com/user-attachments/assets/2a0db8de-cca2-4019-b069-e6852e40b888" />

next we will use the cmd `cat ./-` to read the file

<img width="394" height="165" alt="image" src="https://github.com/user-attachments/assets/94f1a4b3-3872-4703-99d2-07f0371fe90a" />

**Password**: `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB` 

## Level 2 → Level 3
### Level Goal: The password for the next level is stored in a file called --spaces in this filename-- located in the home directory

```bash
cat ./--spaces\ in\ this\ filename--
```

<img width="710" height="250" alt="image" src="https://github.com/user-attachments/assets/a9050c21-5f40-4c6e-bbbe-b57da9808806" />

**Password**: `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

## Level 3 → Level 4
### Level Goal: The password for the next level is stored in a hidden file in the inhere directory.

<img width="636" height="296" alt="image" src="https://github.com/user-attachments/assets/d7d50fe2-3e22-4b98-99fa-b60ceade9d19" />

**Password**: `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

## Level 4 → Level 5
### Level Goal: The password for the next level is stored in the only human-readable file in the inhere directory. 

we will use the `file ./*`

<img width="820" height="401" alt="image" src="https://github.com/user-attachments/assets/98ca3ede-633b-4238-9d68-b73625a7121d" />

**Password**: `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

## Level 5 → Level 6
### Level Goal: The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties: human-readable, 1033 bytes in size, not executable

`find . -type f -size 1033c`

<img width="1179" height="414" alt="image" src="https://github.com/user-attachments/assets/8bf78f74-8d23-45e3-95eb-14fecca1d95e" />

**Password**: `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

## Level 6 → Level 7
### Level Goal: The password for the next level is stored somewhere on the server and has all of the following properties: owned by user bandit7, owned by group bandit6, 33 bytes in size

we will use `find / -type f -size 33c -user bandit7 -group bandit6 2>/dev/null`

<img width="772" height="108" alt="image" src="https://github.com/user-attachments/assets/f0b230f3-8f24-4d0d-b72a-06a4b1c74e3b" />

**Password**: `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

## Level 7 → Level 8
### Level Goal: The password for the next level is stored in the file data.txt next to the word millionth

`cat data.txt | grep "millionth"`

<img width="485" height="63" alt="image" src="https://github.com/user-attachments/assets/b1cb7bc5-7ba8-4a35-8b6e-819e87de95bc" />

**Password**: `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

## Level 8 → Level 9
### Level Goal: The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

<img width="416" height="77" alt="image" src="https://github.com/user-attachments/assets/09b35ebb-35ba-47fd-93ae-593373b9ebe5" />

`sort data.txt | uniq -u`

**Password**: `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

## Level 9 → Level 10
### Level Goal: The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

















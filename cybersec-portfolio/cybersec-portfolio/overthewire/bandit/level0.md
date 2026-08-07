# Bandit Level 0 → Level 1

## 🎯 Goal
Log into the Bandit game server using SSH with the given credentials, then find the password needed for the next level.

## 🧠 Approach
The level provides direct SSH credentials to start. The password for the next level is stored somewhere in the home directory — the challenge description says it's readable, so a simple directory listing and file read should reveal it.

## 💻 Commands
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
# enter the given password when prompted

ls -la
cat readme
```

## 🔑 Result
Password for `bandit1` found inside the `readme` file: `[REDACTED]`

## 📝 Lesson Learned
- Basic SSH connection syntax with a custom port (`-p`)
- `ls -la` to reveal hidden files in a directory
- `cat` to read file contents directly

---
[← Back to Bandit index](./README.md)

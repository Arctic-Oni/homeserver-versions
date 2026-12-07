# Tested app versions

Customer servers read `versions.json` from here when the customer presses **Update**.

- Only change it after the full install test has passed on GitHub.
- A server only updates when `release` is newer than its own.
- Keep the same image names. A server ignores new names and refuses a changed one.

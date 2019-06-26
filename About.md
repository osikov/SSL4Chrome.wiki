This chrome extension is designed to encrypt/decrypt text using openssl-friendly algorithm. It tries to detect selected text on page to process.

**You can decrypt text w/o extension using**:
<br>
**openssl enc -d -base64 -aes-256-cbc -k your_password**

E.g. sample sequence of actions under Linux:
- create file: text.txt
- paste encrypted text there
- run command: cat text.txt | openssl enc -d -base64 -aes-256-cbc -k your_password

**Supported hot-keys**:
<br>
**Ctrl+Enter**: encrypt or decrypt depending on content.

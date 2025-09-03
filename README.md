# 🔐 Decrypt an Encrypted Message

This project demonstrates the use of Linux commands and cryptographic techniques to decrypt files encrypted with a Caesar cipher. The activity simulates a real-world scenario where encrypted data must be recovered to reveal hidden messages.

---

## 📂 Activity Overview
As a security analyst, it is important to understand how encryption and decryption secure data online.  
In this activity:
- Explored an encrypted home directory  
- Discovered hidden files protected by a Caesar cipher  
- Applied Linux commands to decrypt and recover data  
- Revealed hidden messages to complete the decryption process  

---

## 🕵️ Scenario
All files in the `/home/analyst` directory were encrypted. Using Linux commands, the Caesar cipher needed to be broken in order to recover data and read the hidden message.

---

## ✅ Tasks Performed
### 1. Read the Contents of a File
- Used `ls` and `cat` to explore files and read instructions.  

### 2. Find a Hidden File
- Navigated to the `caesar` subdirectory.  
- Used `ls -a` to locate a hidden file `.leftShift3`.  
- Decrypted the Caesar cipher using:  
```cat .leftShift3 | tr "d-za-cD-ZA-C" "a-zA-Z"```
 
### 3. Decrypt the Encrypted File
- Applied the revealed decryption command:

```openssl aes-256-cbc -pbkdf2 -a -d -in Q1.encrypted -out Q1.recovered -k ettubrute```


- Successfully generated Q1.recovered and revealed the hidden message.

## 🛠️ Skills Practiced

- 🖥️ Linux command-line navigation (`ls`, `cd`, `cat`)  
- 🔍 Identifying and working with hidden files  
- 🔑 Cryptography basics: Caesar cipher decryption  
- ✍️ Character translation with `tr`  
- 🔐 File decryption with OpenSSL (AES-256-CBC)

---

## 📸 Screenshots

- Directory exploration and file listing  
- Hidden file discovery and Caesar cipher decryption  
- Final decrypted message from `Q1.recovered`  

<img width="945" height="473" alt="Screenshot 2025-09-02 165326" src="https://github.com/user-attachments/assets/6d3a2f90-bb07-445f-8d8b-d4e6521576dd" />

---

## ⚡ Conclusion

This lab provided hands-on experience in classical (Caesar cipher) and modern (AES-256-CBC) decryption methods. It demonstrated how Linux commands and cryptographic tools can be combined to secure and recover sensitive data, strengthening the analyst’s understanding of practical encryption techniques.

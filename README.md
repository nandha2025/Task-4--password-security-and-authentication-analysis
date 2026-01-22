# 🔐 Password Security & Authentication Analysis

## 📌 Task Overview
This project is part of the **Cyber Security Internship – Task 4**.  
The objective is to understand how passwords are stored, common password attacks, and modern authentication defense mechanisms.

---

## 🛠 Tools Used
- **Primary Tools**
  - Hashcat
  - John the Ripper
- **Alternative Tools**
  - Online Hash Identifier Tools

> ⚠️ Note: This project focuses on **educational analysis only**. No real user passwords were harmed.

---

## 📚 Concepts Covered

### 1. Password Hashing
Password hashing is a **one-way cryptographic process** used to store passwords securely.  
Unlike encryption, hashing **cannot be reversed**.

**Common Hash Algorithms:**
- MD5 (Weak – Not Recommended)
- SHA-1 (Weak)
- SHA-256 (Moderate)
- bcrypt (Strong – Recommended)

---

### 2. Hashing vs Encryption

| Feature | Hashing | Encryption |
|------|--------|-----------|
| Reversible | ❌ No | ✅ Yes |
| Key Required | ❌ No | ✅ Yes |
| Purpose | Password Storage | Data Protection |
| Example | bcrypt | AES |

---

### 3. Password Attacks

#### 🔹 Dictionary Attack
- Uses common password wordlists
- Fast and effective against weak passwords

#### 🔹 Brute Force Attack
- Tries all possible combinations
- Time-consuming but guaranteed if no protection exists

---

### 4. Weak Password Analysis
Weak passwords usually have:
- Short length
- Common words
- No symbols
- Password reuse

---

### 5. Multi-Factor Authentication (MFA)
MFA enhances security by combining:
1. Something you know (Password)
2. Something you have (OTP / Mobile)
3. Something you are (Biometrics)

Even if a password is compromised, MFA prevents unauthorized access.

---

## ✅ Recommendations for Strong Authentication
- Use **bcrypt or Argon2** for password hashing
- Enable **Multi-Factor Authentication**
- Enforce **minimum 12–14 character passwords**
- Implement **account lockout policies**
- Apply **rate limiting**
- Educate users about password hygiene

---

## 📦 Deliverables
- Password Security Analysis Report
- README Documentation

---

## 🎯 Learning Outcome
- Understanding of password storage techniques
- Knowledge of password attacks and defenses
- Importance of MFA in modern authentication systems

---

---

## 🏁 Conclusion
Strong password policies combined with secure hashing algorithms and MFA significantly improve system security and protect user accounts from cyber attacks.

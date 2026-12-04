# Week 3 - Authentication and Access Control

## 1. Password Strength Analysis

I created a password strength checker that looks at the password length, characters, common passwords, and approximate entropy. I tested different passwords to compare their strength scores and look at their weaknesses.

## 2. Password Hashing Methods

I implemented and compared three hashing algorithms: MD5, SHA-256 and bcrypt. I also tested password verification usign bcrypt with correct and incorrect passwords.

- MDS5: 0.0018 ms
- SHA-256: 0.009208 ms
- bcrypt: 290.292375 ms

bcrypt much more slower, making password guessing more expensive

## Salt and Pepper

I tried with different hashing methods:

- Without salt: Identical passwords produced identical hashes
- With salt: Identical passwords produced different hashes
- With salt and pepper: One extra secret was added without showing in the output

## 4. Two Factor Authentication

I implemented TOTP Authentication using PyOTP library and generated a QR code for authenticator application (I used Microsoft Authenticator), and successfully verified the generated authentication code.

TOTP makes it harder for the passwords to be cracked as it adds an extra layer of protection and its stronger than sim swapping that could happen with SMS authentication

## 5. Brute Force Attack Simulation

I simulated a dictionary attack using fictional passwords to show the weaknesses of fast hashing algorithms

- MD5, took 4 attempts, 0.013166 ms
- SHA-256, took 4 attempts, 0.011 ms
- bcrypt, 1 verification, 226.220166 ms

The results show that the extra computational cost of bcrypt even if it was for a single verification

## 6. Complete Authentication System

I combined the password strength analysis, bcrypt hashing and TOTP into a authentication system using a dictionary as a simulated database

Tests:

- Weak Password registration: Rejected
- Strong Password registration: Successful
- Correct credentials: Successfukl
- Incorrect Password: Rejected
- Incorrect TOTP: Rejected
- Unknown user: Rejectec


## Reflection

This weeks lab helped me understand why authentication needs more than checking if the password is correct or not.

The hashing experiments showed how quickly password can be guessed when a fast hashing algorithms is used and that Salt, pepper and bcrypt can be used to work together to improve the security.

A limitation of my checker is that it cant identify predictable patterns and the entropy calculation can overestimate the strength of the chosen password.

Although the completed authentication system has multiple layers of security, more improvements need to be done to it like rate limit and preventing the reuse of authentication codes.

The lab made me realise that the strength is in the depth, multiple mechanisms work together rather than just having a single password checker.

## References:

- Goldsmiths, University of London - Networks and Systems Security, Week 3- Authentication and Access Control
- https://pypi.org/project/bcrypt/
- https://pyauth.github.io/pyotp/


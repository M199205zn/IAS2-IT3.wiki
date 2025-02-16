To find the ciphertext using the Vigenère cipher, follow these steps:

1. **Repeat the key (Vigenère CipherText) to match the length of the plaintext.**  
2. **Convert both the plaintext and key into numerical values (A=0, B=1, ..., Z=25).**  
3. **Apply the Vigenère encryption formula:**  
   \[
   C_i = (P_i + K_i) \mod 26
   \]
   where \( C_i \) is the ciphertext letter, \( P_i \) is the plaintext letter, and \( K_i \) is the key letter.
4. **Convert back to letters.**

---

### **Level 1: Easy**  
- **Key (Vigenère CipherText):** BEAUTIFUL  
- **Plaintext:** WORLD  
- **Repeat the key:** BEAUT  
- **Numerical Values:**
  - **Plaintext:** W (22), O (14), R (17), L (11), D (3)
  - **Key:** B (1), E (4), A (0), U (20), T (19)

\[
C = (22+1, 14+4, 17+0, 11+20, 3+19) \mod 26
\]

\[
(23, 18, 17, 5, 22)
\]

- **Ciphertext:** **XSRFV**

---

### **Level 2: Medium**  
- **Key (Vigenère CipherText):** MAGANDANG  
- **Plaintext:** BUHAY  
- **Repeat the key:** MAGAN  
- **Numerical Values:**
  - **Plaintext:** B (1), U (20), H (7), A (0), Y (24)
  - **Key:** M (12), A (0), G (6), A (0), N (13)

\[
C = (1+12, 20+0, 7+6, 0+0, 24+13) \mod 26
\]

\[
(13, 20, 13, 0, 11)
\]

- **Ciphertext:** **NUNAL**

---

### **Level 3: Difficult**  
- **Key (Vigenère CipherText):** LONGINGFOR  
- **Plaintext:** YOURLOVE  
- **Repeat the key:** LONGINGF  
- **Numerical Values:**
  - **Plaintext:** Y (24), O (14), U (20), R (17), L (11), O (14), V (21), E (4)
  - **Key:** L (11), O (14), N (13), G (6), I (8), N (13), G (6), F (5)

\[
C = (24+11, 14+14, 20+13, 17+6, 11+8, 14+13, 21+6, 4+5) \mod 26
\]

\[
(9, 2, 7, 23, 19, 1, 1, 9)
\]

- **Ciphertext:** **JCHXTBHI**

---

### **Final Answers:**  
1. **XSRFV**  
2. **NUNAL**  
3. **JCHXTBHI**
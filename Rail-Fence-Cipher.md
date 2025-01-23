The **Rail Fence Cipher** is a type of transposition cipher, which is a technique for encryption where the positions of the characters in the plaintext are shifted according to a certain system or pattern. It is a form of **zigzag cipher** that works by writing the message in a zigzag pattern across multiple "rails" (rows) and then reading off the rows to get the ciphertext.

### Steps to Encrypt with the Rail Fence Cipher:

1. **Choose the number of rails (rows)**: You decide how many rows (rails) you want to use for encryption. Typically, the number of rails is kept small (like 2, 3, or 4), but it can be higher depending on the level of security desired.

2. **Write the plaintext in a zigzag pattern**: 
   - Write the message in a grid that resembles a zigzag pattern.
   - The number of rows is equal to the number of rails, and the plaintext is written down the rails in a zigzag fashion. If the plaintext is shorter than the number of rails, the remaining spaces are filled in as needed.

3. **Read off the rows**: After the message is arranged in the zigzag pattern, you read off the rows to form the ciphertext. The characters from the first rail are written first, followed by the characters from the second rail, and so on.

### Example:

Let's consider the plaintext: **"HELLO WORLD"** and use 3 rails (rows) for encryption.

1. Write the message in a zigzag pattern:
   ```
   H . . . O . . . R . .
   . E . L . W . L . D .
   . . L . . . O . . . .
   ```

2. Now, read off each rail row by row:
   - 1st rail: "HOR"
   - 2nd rail: "ELWLD"
   - 3rd rail: "LLO"

3. The ciphertext is: **"HOR ELWLD LLO"** (you can remove spaces for a more concise result: "HORELWLDLLO").

### Decryption:
To decrypt the message, you need to reverse the process:
1. Write the ciphertext back in rows according to the number of rails used.
2. Rebuild the zigzag pattern.
3. Read off the zigzag pattern to recover the plaintext.

### Example of Decryption:
If we are given the ciphertext **"HORELWLDLLO"** with 3 rails, we reverse the process by filling the grid according to the cipher's length and number of rails.

### Security:
The Rail Fence Cipher is not very secure by modern standards because it is a relatively simple cipher. It can be easily broken with methods such as frequency analysis or by brute force if the number of rails is small.

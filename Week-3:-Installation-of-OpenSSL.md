### **Step-by-Step Process for Activity 2: Hands-on Implementation of Security Mechanisms**  

---

## **Task 1: Encrypt and Decrypt a Message Using OpenSSL (Confidentiality)**  
### **Objective:**  
To understand how encryption protects data confidentiality using the AES-256 encryption algorithm.  

### **Step-by-Step Guide:**  
1. **Open Terminal (Linux/macOS) or Git Bash (Windows).**  
   - If using Windows, ensure OpenSSL is installed. If not, install OpenSSL via Git Bash (`sudo apt install openssl` for Linux).  

2. **Create a plain text file containing a secret message.**  
   ```bash
   echo "This is a secret message" > message.txt
   ```
   - Verify the file contents using:  
     ```bash
     cat message.txt
     ```

3. **Encrypt the message using AES-256 encryption.**  
   ```bash
   openssl enc -aes-256-cbc -salt -in message.txt -out encrypted.txt -k mypassword
   ```
   - `-aes-256-cbc`: Specifies the encryption algorithm (AES-256 in CBC mode).  
   - `-salt`: Adds a random salt to enhance security.  
   - `-in message.txt`: Specifies the input file.  
   - `-out encrypted.txt`: Specifies the output file.  
   - `-k mypassword`: Sets the encryption key (replace with a strong password).  

4. **Verify that the encrypted file is unreadable.**  
   ```bash
   cat encrypted.txt
   ```
   - You should see unreadable characters, confirming encryption.  

5. **Decrypt the message.**  
   ```bash
   openssl enc -aes-256-cbc -d -in encrypted.txt -out decrypted.txt -k mypassword
   ```
   - `-d`: Stands for decryption mode.  

6. **View the decrypted message.**  
   ```bash
   cat decrypted.txt
   ```
   - The output should match the original message.  

7. **Discussion Questions:**  
   - What happens if you try to decrypt using a wrong password?  
   - How does encryption provide confidentiality?  

---

## **Task 2: Generate a Hash to Ensure Integrity**  
### **Objective:**  
To demonstrate how hashing ensures data integrity using SHA-256.  

### **Step-by-Step Guide:**  
1. **Create a file with important data.**  
   ```bash
   echo "Important data" > data.txt
   ```

2. **Generate an SHA-256 hash of the file.**  
   ```bash
   sha256sum data.txt
   ```
   - Output: A unique hash value for the file.  

3. **Modify the file (simulate an unauthorized change).**  
   ```bash
   echo "New information added" >> data.txt
   ```

4. **Generate a new hash after modification.**  
   ```bash
   sha256sum data.txt
   ```
   - The new hash will be **different** from the original.  

5. **Discussion Questions:**  
   - Why did the hash change?  
   - How does hashing help detect unauthorized modifications?  

---

## **Task 3: Implement a Basic User Authentication System (Authentication)**  
### **Objective:**  
To demonstrate authentication by verifying usernames and passwords using a Python script.  

### **Step-by-Step Guide:**  
1. **Open a text editor (VS Code, Notepad++, or terminal-based editor like nano).**  
   ```bash
   nano authentication.py
   ```

2. **Write the following Python authentication script.**  
   ```python
   users = {"admin": "password123", "user1": "securepass"}

   username = input("Enter username: ")
   password = input("Enter password: ")

   if username in users and users[username] == password:
       print("Access Granted")
   else:
       print("Access Denied")
   ```

3. **Save the file and exit.**  
   - In nano, press `CTRL + X`, then `Y`, then `Enter`.  

4. **Run the script.**  
   ```bash
   python3 authentication.py
   ```

5. **Test different login attempts.**  
   - Enter correct credentials (`admin / password123`).  
   - Enter incorrect credentials.  

6. **Discussion Questions:**  
   - What happens when the username or password is incorrect?  
   - How can we improve this authentication system?  

---

### **Final Discussion & Reflection:**  
1. How do these security mechanisms protect data and users?  
2. Where are these techniques used in real-world applications?  
3. What are the weaknesses of basic encryption, hashing, and authentication?  

---
<html><head></head><body><p>Here’s the <strong>step-by-step guide</strong> for <strong>Activity 2</strong> with Windows-compatible instructions. This includes how to use OpenSSL, Command Prompt (CMD), and PowerShell.</p>
<hr>
<h1><strong>Step-by-Step Process for Activity 2 (Windows Version)</strong></h1>
<p>💡 <strong>Prerequisites:</strong></p>
<ul>
<li>Install <strong>OpenSSL</strong> for Windows: <a href="https://slproweb.com/products/Win32OpenSSL.html">Download OpenSSL</a></li>
<li>Use <strong>Command Prompt (CMD) or PowerShell</strong></li>
<li>Install <strong>Python</strong> (for Task 3) if not installed: <a href="https://www.python.org/downloads/">Download Python</a></li>
</ul>
<hr>
<h2><strong>Task 1: Encrypt and Decrypt a Message Using OpenSSL (Confidentiality)</strong></h2>
<h3><strong>Step 1: Open Command Prompt (CMD) or PowerShell</strong></h3>
<ul>
<li>Press <strong><code inline="">Win + R</code></strong>, type <code inline="">cmd</code>, and press <strong>Enter</strong></li>
<li>OR press <strong><code inline="">Win + X</code></strong>, select <strong>PowerShell</strong></li>
</ul>
<h3><strong>Step 2: Navigate to a Folder (Optional)</strong></h3>
<pre><code class="language-cmd">cd C:\Users\YourUsername\Documents
</code></pre>
<p>💡 This step ensures that files are stored in an easily accessible location.</p>
<h3><strong>Step 3: Create a Plain Text File</strong></h3>
<pre><code class="language-cmd">echo This is a secret message &gt; message.txt
</code></pre>
<ul>
<li>To verify, type:
<pre><code class="language-cmd">type message.txt
</code></pre>
</li>
</ul>
<h3><strong>Step 4: Encrypt the File using AES-256</strong></h3>
<pre><code class="language-cmd">openssl enc -aes-256-cbc -salt -in message.txt -out encrypted.txt -k mypassword
</code></pre>
<p>📌 <strong>Explanation:</strong></p>
<ul>
<li><code inline="">-aes-256-cbc</code>: Uses AES-256 encryption</li>
<li><code inline="">-salt</code>: Adds randomness for extra security</li>
<li><code inline="">-in message.txt</code>: Input file</li>
<li><code inline="">-out encrypted.txt</code>: Output encrypted file</li>
<li><code inline="">-k mypassword</code>: Encryption key (<strong>change the password</strong>)</li>
</ul>
<h3><strong>Step 5: Verify that the Encrypted File is Unreadable</strong></h3>
<pre><code class="language-cmd">type encrypted.txt
</code></pre>
<p>💡 You should see random unreadable characters.</p>
<h3><strong>Step 6: Decrypt the File</strong></h3>
<pre><code class="language-cmd">openssl enc -aes-256-cbc -d -in encrypted.txt -out decrypted.txt -k mypassword
</code></pre>
<p>📌 <strong>Explanation:</strong></p>
<ul>
<li><code inline="">-d</code> flag means <strong>decrypt</strong></li>
</ul>
<h3><strong>Step 7: View the Decrypted Message</strong></h3>
<pre><code class="language-cmd">type decrypted.txt
</code></pre>
<p>💡 The output should match the original text.</p>
<h3><strong>Discussion Questions:</strong></h3>
<ul>
<li>What happens if you try decrypting with the wrong password?</li>
<li>How does encryption ensure <strong>confidentiality</strong>?</li>
</ul>
<hr>
<h2><strong>Task 2: Generate a Hash to Ensure Integrity</strong></h2>
<h3><strong>Step 1: Create a File with Important Data</strong></h3>
<pre><code class="language-cmd">echo Important data &gt; data.txt
</code></pre>
<h3><strong>Step 2: Generate an SHA-256 Hash</strong></h3>
<pre><code class="language-cmd">certutil -hashfile data.txt SHA256
</code></pre>
<p>📌 This will output a unique <strong>hash value</strong> for the file.</p>
<h3><strong>Step 3: Modify the File</strong></h3>
<pre><code class="language-cmd">echo New information added &gt;&gt; data.txt
</code></pre>
<h3><strong>Step 4: Generate a New Hash</strong></h3>
<pre><code class="language-cmd">certutil -hashfile data.txt SHA256
</code></pre>
<p>💡 The <strong>hash will change</strong>, indicating the file has been altered.</p>
<h3><strong>Discussion Questions:</strong></h3>
<ul>
<li>Why did the hash change?</li>
<li>How does hashing provide <strong>integrity</strong>?</li>
</ul>
<hr>
<h2><strong>Task 3: Implement a Basic User Authentication System (Authentication)</strong></h2>
<h3><strong>Step 1: Open Notepad and Create a Python Script</strong></h3>
<ol>
<li>Open <strong>Notepad</strong> or <strong>VS Code</strong></li>
<li>Copy and paste the following Python code:</li>
</ol>
<pre><code class="language-python"># Simple Authentication System
users = {"admin": "password123", "user1": "securepass"}

# Get user input
username = input("Enter username: ")
password = input("Enter password: ")

# Check authentication
if username in users and users[username] == password:
    print("Access Granted")
else:
    print("Access Denied")
</code></pre>
<ol start="3">
<li><strong>Save the file</strong> as <code inline="">authentication.py</code> in <code inline="">C:\Users\YourUsername\Documents</code>.</li>
</ol>
<h3><strong>Step 2: Run the Python Script in CMD or PowerShell</strong></h3>
<pre><code class="language-cmd">python C:\Users\YourUsername\Documents\authentication.py
</code></pre>
<p>💡 <strong>Test different login attempts:</strong></p>
<ul>
<li><strong>Correct login:</strong> Enter <code inline="">admin</code> and <code inline="">password123</code>.</li>
<li><strong>Wrong login:</strong> Enter incorrect credentials.</li>
</ul>
<h3><strong>Discussion Questions:</strong></h3>
<ul>
<li>What happens when the username or password is incorrect?</li>
<li>How can authentication be improved? (E.g., hashing passwords)</li>
</ul>
<hr>
<h1><strong>Final Discussion &amp; Reflection</strong></h1>
<ol>
<li><strong>Encryption (Confidentiality)</strong> – How does AES-256 encryption protect messages?</li>
<li><strong>Hashing (Integrity)</strong> – Why does a modified file have a different hash?</li>
<li><strong>Authentication</strong> – How does user authentication prevent unauthorized access?</li>
</ol>
<hr>
<h2><strong>Evaluation (20 Points Total)</strong></h2>

Criteria | Description | Points
-- | -- | --
Encryption Task | Successfully encrypts and decrypts a message | 5
Hashing Task | Demonstrates understanding of hashing and integrity | 5
Authentication Task | Runs the authentication script and explains results | 5
Discussion & Reflection | Answers discussion questions effectively | 5


<hr>
<p>✅ <strong>This activity ensures students gain hands-on experience with real security services and mechanisms in a Windows environment.</strong> 🚀 Let me know if you need modifications!</p></body></html>Here’s the **step-by-step guide** for **Activity 2** with Windows-compatible instructions. This includes how to use OpenSSL, Command Prompt (CMD), and PowerShell.  

---

# **Step-by-Step Process for Activity 2 (Windows Version)**  
💡 **Prerequisites:**  
- Install **OpenSSL** for Windows: [[Download OpenSSL](https://slproweb.com/products/Win32OpenSSL.html)](https://slproweb.com/products/Win32OpenSSL.html)  
- Use **Command Prompt (CMD) or PowerShell**  
- Install **Python** (for Task 3) if not installed: [[Download Python](https://www.python.org/downloads/)](https://www.python.org/downloads/)  

---

## **Task 1: Encrypt and Decrypt a Message Using OpenSSL (Confidentiality)**  
### **Step 1: Open Command Prompt (CMD) or PowerShell**  
- Press **`Win + R`**, type `cmd`, and press **Enter**  
- OR press **`Win + X`**, select **PowerShell**  

### **Step 2: Navigate to a Folder (Optional)**
```cmd
cd C:\Users\YourUsername\Documents
```
💡 This step ensures that files are stored in an easily accessible location.

### **Step 3: Create a Plain Text File**  
```cmd
echo This is a secret message > message.txt
```
- To verify, type:  
  ```cmd
  type message.txt
  ```

### **Step 4: Encrypt the File using AES-256**  
```cmd
openssl enc -aes-256-cbc -salt -in message.txt -out encrypted.txt -k mypassword
```
📌 **Explanation:**  
- `-aes-256-cbc`: Uses AES-256 encryption  
- `-salt`: Adds randomness for extra security  
- `-in message.txt`: Input file  
- `-out encrypted.txt`: Output encrypted file  
- `-k mypassword`: Encryption key (**change the password**)  

### **Step 5: Verify that the Encrypted File is Unreadable**  
```cmd
type encrypted.txt
```
💡 You should see random unreadable characters.

### **Step 6: Decrypt the File**
```cmd
openssl enc -aes-256-cbc -d -in encrypted.txt -out decrypted.txt -k mypassword
```
📌 **Explanation:**  
- `-d` flag means **decrypt**  

### **Step 7: View the Decrypted Message**  
```cmd
type decrypted.txt
```
💡 The output should match the original text.

### **Discussion Questions:**  
- What happens if you try decrypting with the wrong password?  
- How does encryption ensure **confidentiality**?  

---

## **Task 2: Generate a Hash to Ensure Integrity**  
### **Step 1: Create a File with Important Data**  
```cmd
echo Important data > data.txt
```

### **Step 2: Generate an SHA-256 Hash**  
```cmd
certutil -hashfile data.txt SHA256
```
📌 This will output a unique **hash value** for the file.

### **Step 3: Modify the File**  
```cmd
echo New information added >> data.txt
```

### **Step 4: Generate a New Hash**  
```cmd
certutil -hashfile data.txt SHA256
```
💡 The **hash will change**, indicating the file has been altered.

### **Discussion Questions:**  
- Why did the hash change?  
- How does hashing provide **integrity**?  

---

## **Task 3: Implement a Basic User Authentication System (Authentication)**  
### **Step 1: Open Notepad and Create a Python Script**  
1. Open **Notepad** or **VS Code**  
2. Copy and paste the following Python code:  

```python
# Simple Authentication System
users = {"admin": "password123", "user1": "securepass"}

# Get user input
username = input("Enter username: ")
password = input("Enter password: ")

# Check authentication
if username in users and users[username] == password:
    print("Access Granted")
else:
    print("Access Denied")
```

3. **Save the file** as `authentication.py` in `C:\Users\YourUsername\Documents`.  

### **Step 2: Run the Python Script in CMD or PowerShell**  
```cmd
python C:\Users\YourUsername\Documents\authentication.py
```
💡 **Test different login attempts:**  
- **Correct login:** Enter `admin` and `password123`.  
- **Wrong login:** Enter incorrect credentials.  

### **Discussion Questions:**  
- What happens when the username or password is incorrect?  
- How can authentication be improved? (E.g., hashing passwords)  

---

# **Final Discussion & Reflection**
1. **Encryption (Confidentiality)** – How does AES-256 encryption protect messages?  
2. **Hashing (Integrity)** – Why does a modified file have a different hash?  
3. **Authentication** – How does user authentication prevent unauthorized access?  

---

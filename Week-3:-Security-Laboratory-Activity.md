
<hr>
<h3><strong>Hands-on Activity: Exploring Security Services and Mechanisms</strong></h3>
<p><strong>Course:</strong> Computer, Network, and Internet Security<br>
<strong>Topic:</strong> Security Services and Mechanisms<br>
<strong>Time:</strong> 1.5 - 2 hours<br>
<strong>Objective:</strong></p>
<ul>
<li>Identify and apply different security services (Confidentiality, Integrity, Authentication, Non-repudiation, and Availability).</li>
<li>Demonstrate security mechanisms such as encryption, hashing, and access control.</li>
<li>Analyze real-world scenarios and implement basic security techniques.</li>
</ul>
<hr>
<h3><strong>Activity: Hands-on Implementation of Security Mechanisms</strong></h3>
<h4><strong>Task 1: Encrypt and Decrypt a Message Using OpenSSL (Confidentiality)</strong></h4>
<ol>
<li>Open a <strong>Linux terminal (or Windows with Git Bash).</strong></li>
<li>Encrypt a text message using <strong>AES-256 encryption</strong>:
<pre><code class="language-bash">echo "This is a secret message" &gt; message.txt  
openssl enc -aes-256-cbc -salt -in message.txt -out encrypted.txt -k mypassword
</code></pre>
</li>
<li>Decrypt the message:
<pre><code class="language-bash">openssl enc -aes-256-cbc -d -in encrypted.txt -out decrypted.txt -k mypassword  
cat decrypted.txt  
</code></pre>
</li>
<li>Observe the process and discuss how encryption protects confidentiality.</li>
</ol>
<h4><strong>Task 2: Generate a Hash to Ensure Integrity</strong></h4>
<ol>
<li>Generate an <strong>SHA-256 hash</strong> of a file:
<pre><code class="language-bash">echo "Important data" &gt; data.txt  
sha256sum data.txt  
</code></pre>
</li>
<li>Modify the file (<code inline="">nano data.txt</code> or <code inline="">notepad data.txt</code>) and hash again:
<pre><code class="language-bash">sha256sum data.txt  
</code></pre>
</li>
<li>Discuss:
<ul>
<li>How did the hash change?</li>
<li>How does hashing ensure integrity?</li>
</ul>
</li>
</ol>
<h4><strong>Task 3: Implement a Basic User Authentication System (Authentication)</strong></h4>
<ol>
<li>Write a simple Python authentication script:
<pre><code class="language-python">users = {"admin": "password123", "user1": "securepass"}  
username = input("Enter username: ")  
password = input("Enter password: ")  

if username in users and users[username] == password:  
    print("Access Granted")  
else:  
    print("Access Denied")  
</code></pre>
</li>
<li>Run the script and test different logins.</li>
<li>Discuss how authentication prevents unauthorized access.</li>
</ol>
<hr>
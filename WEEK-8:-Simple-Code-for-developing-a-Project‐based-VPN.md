## Classroom Resources. DO NOT SHARE WITH ANYONE!

---

# Simple Python-based VPN using **WireGuard** as the backend. This script automates the setup of a VPN server and client configuration.  

---

### **Prerequisites:**  
1. Install **WireGuard** on your system:  
   - **Linux:** `sudo apt install wireguard`  
   - **Mac:** `brew install wireguard-tools`  
   - **Windows:** Install from [[WireGuard Official Site](https://www.wireguard.com/install/)](https://www.wireguard.com/install/)  

2. Install Python dependencies:  
   ```bash
   pip install cryptography
   ```

---

### **Simple Python Script for VPN Setup**
This script:  
✅ Generates WireGuard keys  
✅ Configures a server  
✅ Sets up a client  

```python
import os
import subprocess
from cryptography.hazmat.primitives.asymmetric import x25519
from cryptography.hazmat.primitives import serialization

# Generate key pairs
def generate_keys():
    private_key = x25519.X25519PrivateKey.generate()
    public_key = private_key.public_key()
    return private_key, public_key

def save_key(key, filename, is_private=True):
    with open(filename, "wb") as f:
        if is_private:
            f.write(key.private_bytes(
                encoding=serialization.Encoding.Raw,
                format=serialization.PrivateFormat.Raw,
                encryption_algorithm=serialization.NoEncryption()
            ))
        else:
            f.write(key.public_bytes(encoding=serialization.Encoding.Raw, format=serialization.PublicFormat.Raw))

# Generate server and client keys
server_private, server_public = generate_keys()
client_private, client_public = generate_keys()

save_key(server_private, "server_private.key")
save_key(server_public, "server_public.key", is_private=False)
save_key(client_private, "client_private.key")
save_key(client_public, "client_public.key", is_private=False)

# Server Configuration
server_config = f"""
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = {server_private.private_bytes(encoding=serialization.Encoding.Raw, format=serialization.PrivateFormat.Raw, encryption_algorithm=serialization.NoEncryption()).hex()}

[Peer]
PublicKey = {client_public.public_bytes(encoding=serialization.Encoding.Raw, format=serialization.PublicFormat.Raw).hex()}
AllowedIPs = 10.0.0.2/32
"""

with open("/etc/wireguard/wg0.conf", "w") as f:
    f.write(server_config)

# Client Configuration
client_config = f"""
[Interface]
Address = 10.0.0.2/24
PrivateKey = {client_private.private_bytes(encoding=serialization.Encoding.Raw, format=serialization.PrivateFormat.Raw, encryption_algorithm=serialization.NoEncryption()).hex()}
DNS = 8.8.8.8

[Peer]
PublicKey = {server_public.public_bytes(encoding=serialization.Encoding.Raw, format=serialization.PublicFormat.Raw).hex()}
Endpoint = YOUR_SERVER_IP:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
"""

with open("client.conf", "w") as f:
    f.write(client_config)

# Start WireGuard Service
subprocess.run(["sudo", "wg-quick", "up", "wg0"])
print("VPN Server Started!")
```

---

### **How It Works:**
1. Generates **public-private key pairs** for both server and client.  
2. Saves the keys securely.  
3. Creates a **WireGuard VPN server configuration** (`wg0.conf`).  
4. Creates a **client configuration file** (`client.conf`).  
5. Starts the VPN server automatically.  

---

### **How to Use It:**
1. Replace **YOUR_SERVER_IP** in the script with your actual VPN server's IP.  
2. Run the script:  
   ```bash
   python vpn_setup.py
   ```
3. Share the `client.conf` file with your client device to connect to the VPN.  

---


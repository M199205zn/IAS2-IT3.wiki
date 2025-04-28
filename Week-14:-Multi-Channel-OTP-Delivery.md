

### 📦 Prerequisites
- `npm install express nodemailer twilio dotenv`
- You need Twilio Account (for SMS)
- You need an SMTP server (Gmail SMTP or any)

---

### 🧩 Project Structure
```
/otp-service
  - server.js
  - .env
```

---

### 🛠️ `.env`
```env
# Twilio
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number

# Email
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_password_or_app_password

# Server
PORT=3000
```

---

### 🧩 `server.js`
```javascript
require('dotenv').config();
const express = require('express');
const nodemailer = require('nodemailer');
const twilio = require('twilio');

const app = express();
app.use(express.json());

// Twilio client
const twilioClient = twilio(process.env.TWILIO_ACCOUNT_SID, process.env.TWILIO_AUTH_TOKEN);

// Email transporter
const transporter = nodemailer.createTransport({
  service: 'gmail', // or your SMTP provider
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASS,
  },
});

// OTP generator
function generateOTP() {
  return Math.floor(100000 + Math.random() * 900000).toString(); // 6-digit OTP
}

// Send OTP via SMS
async function sendOtpSms(phoneNumber, otp) {
  await twilioClient.messages.create({
    body: `Your OTP is ${otp}`,
    from: process.env.TWILIO_PHONE_NUMBER,
    to: phoneNumber,
  });
}

// Send OTP via Email
async function sendOtpEmail(email, otp) {
  await transporter.sendMail({
    from: `"OTP Service" <${process.env.EMAIL_USER}>`,
    to: email,
    subject: 'Your OTP Code',
    text: `Your OTP is ${otp}`,
  });
}

// Main API
app.post('/send-otp', async (req, res) => {
  const { channel, destination } = req.body;

  if (!channel || !destination) {
    return res.status(400).json({ message: 'Channel and destination are required.' });
  }

  const otp = generateOTP();

  try {
    if (channel === 'sms') {
      await sendOtpSms(destination, otp);
    } else if (channel === 'email') {
      await sendOtpEmail(destination, otp);
    } else {
      return res.status(400).json({ message: 'Invalid channel. Use "sms" or "email".' });
    }

    res.status(200).json({ message: `OTP sent successfully via ${channel}.`, otp }); // Normally you don't return the OTP, but for testing we include it
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Failed to send OTP.', error: error.message });
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`OTP service running on port ${PORT}`);
});
```

---

### 🔥 How to Test
1. Start the server:  
```bash
node server.js
```
2. Send a POST request to `http://localhost:3000/send-otp` with JSON body:

**For SMS**
```json
{
  "channel": "sms",
  "destination": "+1234567890"
}
```

**For Email**
```json
{
  "channel": "email",
  "destination": "user@example.com"
}
```

---

### 🚀 Notes
- In production, **do not** return the OTP in the API response.
- Add **rate limiting** (e.g., limit OTP requests per user per hour).
- You can add other channels like WhatsApp (using Twilio), or Push Notifications later.

---
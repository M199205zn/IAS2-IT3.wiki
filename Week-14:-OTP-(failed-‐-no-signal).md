
<p>If SMS fails (for example, no signal, Twilio limit, invalid number), <strong>fallback to Email</strong> automatically.</p>
</li>
</ul>
<hr>
<h3>🛠️ Updated <code inline="">server.js</code></h3>
<p>Here's the enhanced version:</p>
<pre><code class="language-javascript">require('dotenv').config();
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
  return await twilioClient.messages.create({
    body: `Your OTP is ${otp}`,
    from: process.env.TWILIO_PHONE_NUMBER,
    to: phoneNumber,
  });
}

// Send OTP via Email
async function sendOtpEmail(email, otp) {
  return await transporter.sendMail({
    from: `"OTP Service" &lt;${process.env.EMAIL_USER}&gt;`,
    to: email,
    subject: 'Your OTP Code',
    text: `Your OTP is ${otp}`,
  });
}

// Main API
app.post('/send-otp', async (req, res) =&gt; {
  const { phoneNumber, email } = req.body;

  if (!phoneNumber &amp;&amp; !email) {
    return res.status(400).json({ message: 'At least phoneNumber or email is required.' });
  }

  const otp = generateOTP();

  try {
    if (phoneNumber) {
      // Try sending SMS first
      try {
        await sendOtpSms(phoneNumber, otp);
        return res.status(200).json({ message: `OTP sent successfully via SMS to ${phoneNumber}.`, otp });
      } catch (smsError) {
        console.error('SMS sending failed:', smsError.message);
        // Try fallback to Email
        if (email) {
          try {
            await sendOtpEmail(email, otp);
            return res.status(200).json({ message: `SMS failed. OTP sent successfully via Email to ${email}.`, otp });
          } catch (emailError) {
            console.error('Email fallback also failed:', emailError.message);
            return res.status(500).json({ message: 'Both SMS and Email failed.', error: emailError.message });
          }
        } else {
          return res.status(500).json({ message: 'SMS failed and no email provided for fallback.', error: smsError.message });
        }
      }
    } else if (email) {
      // If no phone number, directly send via email
      await sendOtpEmail(email, otp);
      return res.status(200).json({ message: `OTP sent successfully via Email to ${email}.`, otp });
    }
  } catch (error) {
    console.error(error);
    return res.status(500).json({ message: 'Unexpected server error.', error: error.message });
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () =&gt; {
  console.log(`OTP service running on port ${PORT}`);
});
</code></pre>
<hr>
<h3>🛜 POST Request Body</h3>
<pre><code class="language-json">{
  "phoneNumber": "+1234567890",
  "email": "user@example.com"
}
</code></pre>
<ul>
<li>
<p><strong>If SMS works</strong> → sends via SMS ✅</p>
</li>
<li>
<p><strong>If SMS fails</strong> → fallback to Email ✅</p>
</li>
<li>
<p><strong>If both fail</strong> → error message ❌</p>
</li>
</ul>
<hr>
<h3>⚡ Quick Improvements You Can Add Later:</h3>
<ul>
<li>
<p>Save OTPs temporarily to DB with expiration (like Redis, MongoDB)</p>
</li>
<li>
<p>Add retry limits (max 3 OTPs per 15 minutes)</p>
</li>
<li>
<p>Add push notifications or WhatsApp fallback</p>
</li>
<li>
<p>Encrypt OTPs when saving to server</p>
</li>
</ul>
<hr>
<h3>🚀 Summary</h3>

Case | Behavior
-- | --
Phone only, SMS success | Sends SMS
Phone only, SMS fails | Fails (no email fallback)
Phone + Email, SMS success | Sends SMS
Phone + Email, SMS fails | Sends Email fallback
Email only | Sends Email


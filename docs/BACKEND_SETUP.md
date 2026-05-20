# Node.js Backend Setup for Contact Form

## Overview

Your portfolio now includes a fully functional Node.js backend server that handles email submissions from the contact form using Nodemailer.

## 📦 Installation

### 1. Install Dependencies

```bash
cd /home/ahmed-jinaay/Documents/Portfolio
npm install
```

This will install:
- **express** - Web framework
- **cors** - Cross-Origin Resource Sharing
- **nodemailer** - Email sending
- **dotenv** - Environment variables
- **nodemon** - Development auto-reload

### 2. Configure Email

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Edit `.env` with your email configuration:

```env
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
ADMIN_EMAIL=your_email@gmail.com
PORT=5000
```

#### Gmail Setup Guide

1. **Enable 2-Factor Authentication**
   - Go to https://myaccount.google.com/security
   - Enable 2-Step Verification

2. **Generate App Password**
   - Go to https://myaccount.google.com/apppasswords
   - Select "Mail" and "Windows Computer"
   - Google will generate a 16-character password
   - Copy and paste into `.env` as `EMAIL_PASSWORD`

3. **Allow Less Secure Apps (Alternative)**
   - If app passwords don't work, enable "Less secure app access"
   - https://myaccount.google.com/lesssecureapps

#### Other Email Services

For other services (Outlook, Yahoo, etc.):

```env
EMAIL_SERVICE=outlook
EMAIL_USER=your_email@outlook.com
EMAIL_PASSWORD=your_password
```

## 🚀 Running the Server

### Development Mode (with auto-reload)

```bash
npm run dev
```

### Production Mode

```bash
npm start
```

### Check Server Status

```bash
curl http://localhost:5000/api/health
```

Expected response:
```json
{"status": "Server is running"}
```

## 📧 API Endpoints

### POST /api/contact

**Send a contact form submission**

Request:
```json
{
  "fullName": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "subject": "Inquiry",
  "message": "Hello..."
}
```

Response (Success):
```json
{
  "success": true,
  "message": "Message sent successfully! I will get back to you within 24 hours."
}
```

Response (Error):
```json
{
  "success": false,
  "message": "Error description"
}
```

### GET /api/health

**Check if server is running**

Response:
```json
{"status": "Server is running"}
```

## 📋 What Happens When Form is Submitted

1. **Validation** - Full name, email, and message are required
2. **Email to Admin** - Receives submission with all details
3. **Confirmation Email** - Sender receives confirmation
4. **Response** - Browser shows success message
5. **Form Reset** - Contact form clears for next submission

## 🔍 Testing the Form

### Test Locally

1. **Start the server:**
   ```bash
   npm run dev
   ```

2. **Open portfolio in browser:**
   ```
   http://localhost:5000
   ```
   or open `index.html` directly

3. **Fill and submit the form**

4. **Check emails:**
   - Admin email - should receive submission
   - Your email - should receive confirmation

### Debugging

Check server console for:
- Email sending logs
- Error messages
- Request details

## 🐛 Troubleshooting

### "Cannot GET /api/contact"
- Server is not running
- Solution: Run `npm run dev`

### "Invalid login" or "535 5.7.8 Error: authentication failed"
- Email credentials are wrong
- Solution: Double-check `.env` file

### "SMTP Error"
- Gmail may need "Less Secure Apps" enabled
- Solution: Enable at https://myaccount.google.com/lesssecureapps

### Emails not sending
- Check `.env` configuration
- Verify email service is active
- Check server console logs

## 📦 File Structure

```
Portfolio/
├── server.js              # Main Node.js server
├── package.json           # Dependencies
├── .env                   # Email configuration (DO NOT COMMIT)
├── .env.example          # Template for .env
└── docs/
    └── BACKEND_SETUP.md  # This file
```

## 🔐 Security Notes

1. **Never commit `.env` file** - It contains sensitive credentials
   - Add `.env` to `.gitignore`

2. **Environment variables** - Always use .env for sensitive data

3. **CORS** - Currently allows all origins; restrict in production:
   ```javascript
   app.use(cors({
       origin: 'https://yourdomain.com'
   }));
   ```

4. **Rate limiting** - Consider adding rate limiting for production:
   ```bash
   npm install express-rate-limit
   ```

## 🚢 Deployment

### Deploy to Heroku

1. **Install Heroku CLI**
2. **Create `.env` on Heroku:**
   ```bash
   heroku config:set EMAIL_USER=your_email@gmail.com
   heroku config:set EMAIL_PASSWORD=your_password
   heroku config:set ADMIN_EMAIL=your_email@gmail.com
   ```

3. **Deploy:**
   ```bash
   git push heroku main
   ```

### Deploy to Vercel

1. **Add serverless function** (`api/contact.js`)
2. **Set environment variables** in Vercel dashboard
3. **Deploy:**
   ```bash
   vercel
   ```

### Deploy to Railway/Render/Others

Follow similar steps:
1. Connect Git repository
2. Set environment variables
3. Deploy

## 📚 Additional Resources

- [Express.js Documentation](https://expressjs.com/)
- [Nodemailer Documentation](https://nodemailer.com/)
- [Gmail App Passwords](https://support.google.com/accounts/answer/185833)
- [CORS Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

## ⚡ Quick Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run production server
npm start

# Test API health
curl http://localhost:5000/api/health

# View logs
npm logs

# Kill server on port 5000
lsof -ti:5000 | xargs kill -9
```

---

**Need help?** Check server console logs with `npm run dev` to see detailed error messages.

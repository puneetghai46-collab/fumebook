# Email Setup Guide - SMTP Configuration

## Current Status

Your project uses **Nodemailer** for sending emails. Follow this guide to enable email sending.

## Option: Gmail Setup (Recommended for Testing)

### Step 1: Enable App Password

1. Go to: https://myaccount.google.com
2. Click **Security** in the left sidebar
3. Enable **2-Step Verification** (if not enabled)
4. Go back to **Security** tab
5. Scroll down to **App Passwords**
6. Select:
   - App: **Mail**
   - Device: **Windows Computer** (or your device)
7. Google will generate a **16-character password**
8. **Copy this password** (you'll need it next)

### Step 2: Add to Vercel Environment Variables

1. Go to: https://vercel.com/mukeshkumayadavs-projects
2. Select your project → **Settings** → **Environment Variables**
3. Add these variables:

| Variable    | Value                    |
| ----------- | ------------------------ |
| `SMTP_HOST` | `smtp.gmail.com`         |
| `SMTP_PORT` | `587`                    |
| `SMTP_USER` | `mukeshai333@gmail.com`  |
| `SMTP_PASS` | `[16-char app password]` |
| `MAIL_FROM` | `mukeshai333@gmail.com`  |

### Step 3: Test Email Sending

After deploying, submit a booking form on your website:

- Form sends to: `hello@fumecoworking.in`
- Confirmation sent to: user's email
- Notifications to: WhatsApp

## Security Notes

- ⚠️ Never use your Gmail password directly
- Use the **App Password** (16 characters) from Google
- Store credentials only in Vercel (not in code)
- Keep your 2FA enabled for security

## Alternative Services

If Gmail doesn't work or you prefer alternatives:

- **SendGrid**: https://sendgrid.com (free tier available)
- **Mailtrap**: https://mailtrap.io (testing emails)
- **Office 365**: smtp.office365.com (for business email)

## Contact Emails in Your Project

- **Primary**: hello@fumecoworking.in
- **Support**: puneetghai46@gmail.com
- **Additional**: mukeshai333@gmail.com

## Need Help?

Check `config.emails.json` for complete email system status and configuration details.

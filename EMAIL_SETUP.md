# EmailJS Setup Guide

This guide will help you set up EmailJS to receive contact form messages directly to your email account.

## Step 1: Create EmailJS Account

1. Go to [EmailJS.com](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email address

## Step 2: Add Email Service

1. In your EmailJS dashboard, go to "Email Services"
2. Click "Add New Service"
3. Choose your email provider (Gmail, Outlook, etc.)
4. Follow the setup instructions for your provider
5. Note down your **Service ID** (e.g., `service_abc123`)

## Step 3: Create Email Template

1. Go to "Email Templates" in your dashboard
2. Click "Create New Template"
3. Use this template content:

```
Subject: New Contact Form Message - {{subject}}

From: {{from_name}}
Email: {{from_email}}
Subject: {{subject}}

Message:
{{message}}

---
This message was sent from your portfolio website contact form.
```

4. Save the template and note down your **Template ID** (e.g., `template_xyz789`)

## Step 4: Get Public Key

1. Go to "Account" in your EmailJS dashboard
2. Find your **Public Key** (e.g., `user_abc123def456`)

## Step 5: Update Your Website

Replace the placeholder values in `script.js`:

```javascript
// Line 91: Replace YOUR_PUBLIC_KEY
emailjs.init("YOUR_PUBLIC_KEY"); // Replace with your actual public key

// Line 117: Replace YOUR_SERVICE_ID and YOUR_TEMPLATE_ID
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
```

### Example:
```javascript
emailjs.init("user_abc123def456");
emailjs.send('service_abc123', 'template_xyz789', templateParams)
```

## Step 6: Test Your Setup

1. Open your website
2. Fill out the contact form
3. Submit the form
4. Check your email for the message

## Troubleshooting

- **Messages not received**: Check your spam folder
- **Error messages**: Verify your Service ID, Template ID, and Public Key are correct
- **Gmail users**: Make sure "Less secure app access" is enabled or use App Passwords

## Free Plan Limits

- 200 emails per month
- Perfect for portfolio websites
- Upgrade if you need more emails

## Security Note

Your Public Key is safe to use in client-side code. EmailJS handles the security for you.

---

Once configured, all contact form submissions will be sent directly to your email account!


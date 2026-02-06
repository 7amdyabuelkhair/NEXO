# EmailJS Setup Guide for NEXO Contact Form

This guide will walk you through setting up EmailJS to make your contact form functional.

## Step 1: Sign Up for EmailJS

1. Go to **https://www.emailjs.com/**
2. Click the **"Sign Up"** button (top right corner)
3. You can sign up with:
   - Google account
   - GitHub account
   - Email and password
4. Verify your email address if required
5. Log in to your EmailJS dashboard

---

## Step 2: Get Your Public Key

1. In the EmailJS dashboard, click on **"Account"** in the left sidebar
2. Go to **"General"** tab
3. Scroll down to **"API Keys"** section
4. You'll see your **"Public Key"** (it looks like: `user_xxxxxxxxxxxxx`)
5. **Copy this key** - you'll need it in Step 5

**Note:** The Public Key is safe to use in client-side code (it's visible in your HTML)

---

## Step 3: Create an Email Service

1. In the EmailJS dashboard, click on **"Email Services"** in the left sidebar
2. Click the **"Add New Service"** button
3. Choose your email provider:
   - **Gmail** (recommended for beginners)
   - **Outlook/Hotmail**
   - **Yahoo**
   - **Custom SMTP** (for other providers)

### If using Gmail:

1. Select **"Gmail"**
2. Click **"Connect Account"**
3. Sign in with your Gmail account
4. Grant permissions to EmailJS
5. Give your service a name (e.g., "NEXO Contact Form")
6. Click **"Create Service"**
7. After creation, you'll see a **"Service ID"** (it looks like: `service_xxxxxxxxxxxxx`)
8. **Copy this Service ID** - you'll need it in Step 5

---

## Step 4: Create an Email Template

1. In the EmailJS dashboard, click on **"Email Templates"** in the left sidebar
2. Click **"Create New Template"** button
3. Fill in the template details:

   **Template Name:**
   ```
   NEXO Contact Form
   ```

   **Subject:**
   ```
   New Contact Form Submission from {{from_name}}
   ```

   **Content (HTML):**
   ```html
   <h2 style="color: #333;">New Contact Form Submission</h2>
   
   <div style="background-color: #f5f5f5; padding: 20px; border-radius: 5px; margin: 20px 0;">
     <p><strong>Name:</strong> {{from_name}}</p>
     <p><strong>Email:</strong> {{from_email}}</p>
     <p><strong>Phone Number:</strong> {{phone_number}}</p>
     <p><strong>Subject:</strong> {{subject}}</p>
   </div>
   
   <div style="margin-top: 20px;">
     <p><strong>Message:</strong></p>
     <p style="background-color: #fff; padding: 15px; border-left: 4px solid #007bff; border-radius: 3px;">
       {{message}}
     </p>
   </div>
   
   <hr style="margin: 30px 0; border: none; border-top: 1px solid #ddd;">
   <p style="color: #666; font-size: 12px;">
     This email was sent from the NEXO website contact form.
   </p>
   ```

4. **Important:** Make sure the variable names match exactly:
   - `{{from_name}}`
   - `{{from_email}}`
   - `{{phone_number}}`
   - `{{subject}}`
   - `{{message}}`

5. Click **"Save"** button
6. After saving, you'll see a **"Template ID"** (it looks like: `template_xxxxxxxxxxxxx`)
7. **Copy this Template ID** - you'll need it in Step 5

---

## Step 5: Update Your HTML Code

1. Open `index.html` in your code editor
2. Find the EmailJS script section (around line 540-560)
3. Replace the three placeholders:

   **Find this line:**
   ```javascript
   emailjs.init("YOUR_PUBLIC_KEY");
   ```
   
   **Replace with:**
   ```javascript
   emailjs.init("user_xxxxxxxxxxxxx");  // Your actual Public Key
   ```

   **Find this line:**
   ```javascript
   emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
   ```
   
   **Replace with:**
   ```javascript
   emailjs.send('service_xxxxxxxxxxxxx', 'template_xxxxxxxxxxxxx', templateParams)
   ```
   (Replace with your actual Service ID and Template ID)

4. Save the file

---

## Step 6: Test Your Contact Form

1. Open your website in a browser
2. Navigate to the contact form
3. Fill out all the fields:
   - Name
   - Email
   - Phone Number
   - Subject
   - Message
4. Click **"Submit"**
5. You should see a success message
6. Check the email inbox you connected in Step 3
7. You should receive an email with the form submission details

---

## Troubleshooting

### Form not sending emails?

1. **Check browser console** (F12 → Console tab) for error messages
2. **Verify all three IDs are correct:**
   - Public Key starts with `user_`
   - Service ID starts with `service_`
   - Template ID starts with `template_`
3. **Check EmailJS dashboard:**
   - Go to "Logs" to see if emails are being sent
   - Check for any error messages

### Getting "Invalid Public Key" error?

- Make sure you copied the **Public Key** (not Private Key)
- Ensure there are no extra spaces before or after the key
- The key should be in quotes: `"user_xxxxxxxxxxxxx"`

### Getting "Service not found" error?

- Verify your Service ID is correct
- Make sure the email service is active in EmailJS dashboard
- Check that you've completed the service setup (especially for Gmail)

### Getting "Template not found" error?

- Verify your Template ID is correct
- Make sure the template is saved and published
- Check that variable names in template match the code:
  - `{{from_name}}`
  - `{{from_email}}`
  - `{{phone_number}}`
  - `{{subject}}`
  - `{{message}}`

### Emails going to spam?

- Check your spam/junk folder
- Make sure your email service is properly verified
- Consider using a custom domain email for better deliverability

---

## EmailJS Free Plan Limits

- **200 emails per month** (free plan)
- Perfect for small to medium websites
- Upgrade to paid plans for more emails if needed

---

## Need Help?

- EmailJS Documentation: https://www.emailjs.com/docs/
- EmailJS Support: support@emailjs.com
- Check EmailJS dashboard → Logs for detailed error information

---

## Quick Reference

After setup, your code should look like this:

```javascript
// Initialize EmailJS
emailjs.init("user_YOUR_ACTUAL_PUBLIC_KEY");

// Send email
emailjs.send(
  'service_YOUR_ACTUAL_SERVICE_ID', 
  'template_YOUR_ACTUAL_TEMPLATE_ID', 
  templateParams
)
```

**Remember:** Never share your Private Key or expose it in client-side code. Only use the Public Key.


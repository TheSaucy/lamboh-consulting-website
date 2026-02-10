# Web3Forms Setup Guide

## Quick Setup (5 minutes)

Your contact form is configured to use **Web3Forms** - a free, no-signup email forwarding service.

### Important: You Can Use Your Own Email!

✅ **Sign up with YOUR email** (e.g., your personal or business email)  
✅ **Form submissions go to CLIENT** (njipwobertrand@gmail.com)  

This is perfect for managing multiple client websites!

### Step 1: Get Your Free Access Key

1. Visit: **https://web3forms.com**
2. Scroll down to the "Get Started" section
3. Enter **YOUR email** (your personal/business email - NOT the client's)
4. Click "Get Access Key"
5. Check your email and copy the access key (it looks like: `a1b2c3d4-e5f6-7g8h-9i0j-k1l2m3n4o5p6`)

### Step 2: Add Access Key to Website

1. Open `index.html` in your code editor
2. Find this line (around line 250):
   ```html
   <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
   ```
3. Replace `YOUR_ACCESS_KEY_HERE` with your actual access key
4. Save the file

**Note:** The form is already configured to send to `njipwobertrand@gmail.com` via this line:
```html
<input type="hidden" name="email" value="njipwobertrand@gmail.com">
```

### Step 3: Test It!

1. Open `index.html` in your browser
2. Scroll to the contact form
3. Fill it out and click "Send Message"
4. You should see a green success message
5. Check **njipwobertrand@gmail.com** for the email!

## That's It! 🎉

Your contact form will now:
- ✅ Send emails directly to njipwobertrand@gmail.com
- ✅ Work from any website (no server needed)
- ✅ Show success/error messages to users
- ✅ Include all form fields (name, email, phone, message)
- ✅ Reset the form after successful submission

## Features Included

- **Custom Subject Line**: "New Contact from Lamboh Consulting Website"
- **Spam Protection**: Built-in bot detection
- **Email Notifications**: Instant delivery to your inbox
- **No Limits**: Unlimited form submissions on free tier
- **Privacy**: Web3Forms doesn't store your data

## Troubleshooting

**Not receiving emails?**
- Check your spam folder
- Verify the access key is correct in `index.html`
- Make sure you confirmed your email with Web3Forms

**Form not working?**
- Open browser console (F12) to check for errors
- Ensure you have internet connection
- Verify the form is being served from a web server (not just opening the HTML file)

## Optional: Custom Configuration

### Managing Multiple Client Websites

Since you're using YOUR access key, you can:
- Use the same access key for all your client websites
- Each client's form sends to their specific email (set in the `name="email"` field)
- You get a copy of all submissions (if you want to CC yourself)
- Monitor all form submissions from your Web3Forms dashboard

To CC yourself on all submissions, add this line in `index.html`:
```html
<input type="hidden" name="cc" value="your-email@example.com">
```

### Other Customization Options

You can customize the form by editing the hidden fields in `index.html`:

```html
<!-- Change the email subject -->
<input type="hidden" name="subject" value="Your Custom Subject">

<!-- Send to a different email -->
<input type="hidden" name="email" value="different-client@email.com">

<!-- Add CC recipients -->
<input type="hidden" name="cc" value="manager@company.com">

<!-- Redirect after submission -->
<input type="hidden" name="redirect" value="https://yourdomain.com/thank-you">
```

For more options, visit: https://docs.web3forms.com

---

Need help? Contact Web3Forms support or check their documentation at https://web3forms.com

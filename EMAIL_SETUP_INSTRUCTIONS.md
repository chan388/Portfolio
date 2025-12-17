# Email Setup Instructions for Contact Form

Your contact form is now configured to send real emails! Follow these simple steps:

## Option 1: Web3Forms (Recommended - Free & Easy)

1. **Get Your Access Key:**
   - Visit: https://web3forms.com
   - Click "Create Access Key"
   - Enter your email: `chandru1534@gmail.com`
   - Click "Create Access Key"
   - Copy the access key you receive

2. **Add the Access Key to Your Code:**
   - Open: `src/components/portfolio/Contact.tsx`
   - Find line 69: `access_key: 'YOUR_WEB3FORMS_ACCESS_KEY'`
   - Replace `YOUR_WEB3FORMS_ACCESS_KEY` with your actual key
   - Example: `access_key: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890'`

3. **Done!** Your contact form will now send emails directly to chandru1534@gmail.com

## Features:
- ✅ No backend required
- ✅ Free forever (up to 250 submissions/month)
- ✅ Spam protection included
- ✅ Email notifications to your inbox
- ✅ Fallback to mailto: link if service is down

## Alternative Option: FormSpree

If you prefer FormSpree instead:
1. Visit: https://formspree.io
2. Sign up and create a new form
3. Get your form endpoint
4. Update the fetch URL in Contact.tsx

## Testing:
1. Fill out the contact form on your website
2. Click "Send Message"
3. Check your email inbox (chandru1534@gmail.com)
4. You should receive the message within seconds!

## Troubleshooting:
- If emails don't arrive, check your spam folder
- Verify your access key is correct
- The fallback mailto: link will open if the service fails

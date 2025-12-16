# Resend Email Setup Guide - Production Ready

## Current Status
- ❌ Domain NOT verified (Testing mode only)
- ✅ Resend API key configured
- ⚠️ Emails only sent to verified email: abhigromeerut@gmail.com

## Steps to Enable Real Email Sending

### Step 1: Verify Your Domain on Resend

1. **Go to Resend Dashboard**
   - Visit: https://resend.com/domains
   - Login with your account

2. **Add Domain**
   - Click "Add Domain" button
   - Enter: `organicchakki.com`
   - Click "Add"

3. **Configure DNS Records**
   Resend will provide 3 DNS records to add:
   
   **SPF Record:**
   \`\`\`
   Type: TXT
   Name: @
   Value: v=spf1 include:_spf.resend.com ~all
   \`\`\`
   
   **DKIM Record:**
   \`\`\`
   Type: TXT
   Name: resend._domainkey
   Value: [Resend will provide this value]
   \`\`\`
   
   **DMARC Record (Optional but recommended):**
   \`\`\`
   Type: TXT
   Name: _dmarc
   Value: v=DMARC1; p=none; rua=mailto:abhigromeerut@gmail.com
   \`\`\`

4. **Add DNS Records to Your Domain Provider**
   - Go to your domain registrar (GoDaddy, Namecheap, Cloudflare, etc.)
   - Navigate to DNS settings
   - Add all 3 records exactly as provided by Resend
   - Save changes

5. **Wait for Verification**
   - DNS propagation takes 15 minutes to 24 hours
   - Resend will automatically verify once DNS is active
   - You'll receive confirmation email

### Step 2: Update Environment Variable

Once domain is verified, update this file:

**File: `lib/email.tsx`**
\`\`\`typescript
// Change this line from:
const FROM_EMAIL = "onboarding@resend.dev"

// To:
const FROM_EMAIL = "orders@organicchakki.com"
\`\`\`

### Step 3: Test Email Sending

After domain verification:
1. Go to `/auth/signup`
2. Register with ANY email address
3. OTP email will be sent to that user's email
4. Check spam folder if not in inbox

## Email Types Sent

1. **OTP Verification** - During signup
2. **Order Confirmation** - After successful order
3. **Shipping Updates** - When order is shipped
4. **Password Reset** - Forgot password flow

## Troubleshooting

**Problem: Domain verification failing**
- Check DNS records are exactly as provided
- Wait 24 hours for full DNS propagation
- Use https://mxtoolbox.com to verify DNS records

**Problem: Emails going to spam**
- Add DMARC record
- Verify SPF and DKIM are correct
- Send test emails to warm up domain

**Problem: Still can't send to other emails**
- Verify domain status shows "Verified" in Resend dashboard
- Check FROM_EMAIL uses verified domain
- Ensure RESEND_API_KEY is correct

## Cost
- Free plan: 3,000 emails/month
- Paid plan: $20/month for 50,000 emails

## Support
If issues persist, contact Resend support: support@resend.com

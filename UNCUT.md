# Option 2: Setting up Custom Email with Namecheap DNS (Detailed Guide)

Here's how to do the entire setup while keeping your DNS managed at Namecheap:

## Part 1: Configure Cloudflare Email Routing

**Step 1:** Sign up for a free Cloudflare account (if you don't have one)

**Step 2:** Add your domain to Cloudflare
- In Cloudflare dashboard, click "Add a Site"
- Enter your Namecheap domain
- Select the Free plan
- **Important:** When Cloudflare asks you to change nameservers, **skip this step** - you're keeping Namecheap DNS

**Step 3:** Set up Email Routing in Cloudflare
- Go to Email → Email Routing (Beta)
- Click "Get Started" or "Enable Email Routing"
- Cloudflare will show you the DNS records you need to add

## Part 2: Add DNS Records in Namecheap

**Step 1:** Log into Namecheap
- Go to Domain List
- Click "Manage" next to your domain
- Go to "Advanced DNS" tab

**Step 2:** Add MX Records (for receiving email)

You'll need to add three MX records. Cloudflare will show you these, but they look like:

| Type | Host | Value | Priority |
|------|------|-------|----------|
| MX Record | @ | route1.mx.cloudflare.net | 92 |
| MX Record | @ | route2.mx.cloudflare.net | 1 |
| MX Record | @ | route3.mx.cloudflare.net | 50 |

**In Namecheap:**
- Click "Add New Record"
- Select "MX Record"
- Host: `@` (means root domain)
- Value: `route1.mx.cloudflare.net`
- Priority: `92`
- Repeat for all three records

**Step 3:** Add SPF Record (TXT Record)

Cloudflare will give you an SPF record like:
```
v=spf1 include:_spf.mx.cloudflare.net ~all
```

**In Namecheap:**
- Add New Record
- Type: TXT Record
- Host: `@`
- Value: `v=spf1 include:_spf.mx.cloudflare.net ~all`
- TTL: Automatic (or 300-3600)

**Step 4:** Verify in Cloudflare
- Go back to Cloudflare Email Routing
- Click "Verify Records" or it may auto-verify
- Once verified, set up your email routing rule (e.g., yourname@yourdomain.com → your-gmail@gmail.com)

**Step 5:** Verify Your Gmail
- Cloudflare sends a verification email to your Gmail
- Click the verification link
- Now you can receive emails!

## Part 3: Set up SendinBlue for Sending

**Step 1:** Sign up for free SendinBlue account

**Step 2:** Add and verify your domain in SendinBlue
- Go to Settings → Senders & IP → Domains
- Add your domain
- SendinBlue will show you DNS records to add

**Step 3:** Add SendinBlue DNS Records in Namecheap

You'll need to add several records:

**a) DKIM Record (TXT):**
- Host: `mail._domainkey` (SendinBlue shows exact value)
- Type: TXT Record
- Value: Long string starting with `v=DKIM1...` (copy from SendinBlue)

**b) SPF Record (Update existing one):**
You already have an SPF record from Cloudflare. You need to **modify** it to include SendinBlue:

Find your existing SPF record and change it from:
```
v=spf1 include:_spf.mx.cloudflare.net ~all
```
To:
```
v=spf1 include:_spf.mx.cloudflare.net include:spf.sendinblue.com mx ~all
```

**In Namecheap:**
- Find the existing TXT record with SPF
- Click edit
- Add `include:spf.sendinblue.com mx` before the `~all`

**c) DMARC Record (TXT):**
- Host: `_dmarc`
- Type: TXT Record
- Value: SendinBlue provides this (something like `v=DMARC1; p=none;`)

**Step 4:** Verify Domain in SendinBlue
- Click "Verify" in SendinBlue
- Wait a few minutes for DNS propagation
- Should show as "Authenticated"

**Step 5:** Create SMTP Credentials in SendinBlue
- Go to SMTP & API → SMTP
- Create new SMTP key
- **Save the password** - you'll need it for Gmail!

Details you'll need:
- SMTP Server: `smtp-relay.sendinblue.com`
- Port: `587`
- Username: Your SendinBlue login email
- Password: The generated SMTP key

## Part 4: Configure Gmail to Send

**Step 1:** Enable 2-Factor Authentication on your Gmail account
- Go to myaccount.google.com
- Security → 2-Step Verification

**Step 2:** Add Custom Email to Gmail
- Gmail Settings (gear icon) → See all settings
- Accounts and Import tab
- "Send mail as" section
- Click "Add another email address"

**Step 3:** Enter Details
- Name: Your name
- Email: yourname@yourdomain.com
- Uncheck "Treat as an alias"
- Click Next

**Step 4:** Enter SMTP Settings
- SMTP Server: `smtp-relay.sendinblue.com`
- Port: `587`
- Username: Your SendinBlue email
- Password: The SMTP key you saved
- Select "Secured connection using TLS"

**Step 5:** Verify
- Check your Gmail for verification email
- Click the confirmation link
- Done!

## Part 5: Optional - Set Up Gmail Avatar

- Go to myaccount.google.com
- Search "email"
- Add your custom email as an "alternate email"
- Verify it when Google sends confirmation
- Your Gmail profile picture will now show when you send from custom domain
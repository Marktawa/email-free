# How to set up a Professional Email Address for free

## Plan

## Introduction
Professional email addresses can be a nice enhancement to your business or personal profile. In this guide, I showcase a way one can do it for free. The advantage of this method is that you do not need to set up an email server.

### Warnings
This method has a daily limit of 300 emails a day (sending or receiving). It is not ideal for bulk email transacations. For that I would suggest using a paid method or setting up your own email server.

In this guide, I use a domain name I purchased from Namecheap. However, much of what is said can be applied to most widely known domain name providers.

## Prerequisites
To follow along with this guide, you will need:

1. A domain name. If you haven't already gotten a domain name, you can purchase one from [Namecheap]() or [Cloudflare]() or [GoDaddy]() or any other domain name seller.
2. A Cloudflare account. Sign up for a Cloudflare account by clicking this [link]().
3. A Brevo account. Sign up for a Brevo account by clicking this [link]().
4. A Gmail account. Sign up for a Gmail account by clicking this [link]().

## Part 1: Configure Cloudflare Email Routing

### Step 1: Add your domain to Cloudflare
[Log in to your Cloudflare account](dash.cloudflare.com). 
![Cloudflare login]()

In your Cloudflare dashboard, click "Add a Site"
![Cloudflare Dashboard with Add a Site highlighted]()

Enter your domain name. In my case, the domain name is `kwamwena.link`.
![Cloudflare Dashboard with input to enter domain name]()

For the plan, please select the "Free" plan.
![Cloudflare Dashboard with Free plan selected]()

Cloudflare will ask you to change nameservers, skip this step as we are keeping the DNS provided by Namecheap
![Cloudflare Dashboard with change nameservers step skipped]()

### Step 2: Set up Email Routing in Cloudflare

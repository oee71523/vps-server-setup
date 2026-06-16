# How to Set Up a VPS Server from Scratch: Step-by-Step Guide for Beginners — Which Plan Should You Pick, How Much Does It Cost, and What Do You Actually Need to Get Started?

If you've been running your project on shared hosting and things are starting to feel a bit cramped — slow load times, no root access, "resource limits exceeded" errors — you've probably started Googling "how to set up a VPS server." And then you hit a wall of jargon, conflicting tutorials, and pricing pages that feel like they were designed by someone who enjoys confusion.

This guide is going to fix that. We're going to walk through the whole process — from picking a provider to getting your server secured and running — in plain English. And along the way, we'll use as our example provider, because their setup process is clean, their prices are genuinely low, and their CPU performance is the kind of thing that makes you do a double-take.

---

## What Is a VPS and Why Bother?

A VPS (Virtual Private Server) is a slice of a physical server that behaves like its own machine. You get dedicated CPU, RAM, and storage — plus full root access to install whatever you want, configure however you like, and scale up when your workload grows.

Compared to shared hosting, a VPS gives you:

- **Full control** — install any OS, any software stack
- **Isolated resources** — your neighbor's traffic spike doesn't affect your server
- **Better performance** — no more mystery slowdowns from shared resource contention
- **Flexibility** — run web apps, Discord bots, game servers, databases, dev environments, anything

Compared to dedicated servers, a VPS is way cheaper and ready in minutes instead of days.

---

## Step 1: Choose the Right VPS Provider

Before you set up a VPS server, you need one. And not all VPS providers are equal — the most common trap beginners fall into is picking a cheap plan from a slow provider, then wondering why their app crawls.

The thing that actually matters most for most workloads is **single-core CPU clock speed**. Most of what runs on a typical VPS — web servers, Discord bots, WordPress sites, APIs — is more single-threaded than multi-threaded. A 6.0 GHz single core absolutely smokes a 2.3 GHz quad-core in these scenarios.

This is exactly where [Evoxt](https://bit.ly/Evoxt) stands out. Founded in 2020 and based in Malaysia, they built their entire pitch around high-frequency CPUs at budget prices. Their VMs run at a minimum 3.5 GHz base clock, with turbo frequencies reaching up to 6.0 GHz. For context, AWS, Azure, DigitalOcean, and Google Cloud are all hovering around 2.2–2.4 GHz on their budget tiers. That gap is real and you'll feel it.

VPSBenchmarks has ranked Evoxt in the top 2–3 providers across multiple price categories over several consecutive years (2022, 2023, 2024, and 2025/2026). That's not marketing — that's third-party testing.

Other things worth noting before you pick a provider:

- **Data center locations** — pick one close to your target audience
- **Bandwidth policy** — does the advertised price include bandwidth or is it extra?
- **OS support** — Linux only, or Windows too?
- **Backup policy** — do you get automatic backups, or do you pay extra?

Evoxt covers 16 locations (US, UK, Canada, Germany, France, Netherlands, Poland, Switzerland, Malaysia, Indonesia, Australia, Hong Kong, South Korea, Japan Osaka, Japan Tokyo, and more), includes weekly automatic offsite backups with every plan at no extra charge, and offers Windows VPS with RDP at zero additional licensing cost — something most competitors charge $10–20/month for.

---

## Step 2: Pick a Plan That Fits Your Use Case

Here's a practical breakdown of what each resource tier is actually for:

| Use Case | Recommended Tier |
|---|---|
| Discord bot, lightweight script | VM-0.5 or VM-0.75 |
| Personal blog, small WordPress site | VM-1 |
| Medium traffic website, dev server | VM-1.5 or VM-2 |
| Multi-site hosting, small SaaS | VM-3 or VM-4 |
| Heavy web app, game server | VM-6 or VM-8 |
| Large-scale production workloads | VM-12 or VM-16 |

When in doubt, start small. You can scale up individual resources (extra CPU cores at $3/month, extra RAM at $2/GB/month) without switching plans.

---

## Evoxt Plans & Pricing — Complete Comparison

All plans include KVM virtualization, weekly automatic offsite backup, IPv4 + IPv6 addresses, and a 1 Gbps network port. Prices are monthly.

### Standard Network (US, UK, Canada, Germany, Poland, Netherlands, Japan Tokyo, Malaysia, Australia)

| Plan | CPU | RAM | Storage | Transfer | Price | Link |
|---|---|---|---|---|---|---|
| VM-0.5 | 1 core (6.0 GHz) | 512 MB | 5 GB | 500 GB | $2.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (6.0 GHz) | 1 GB | 10 GB | 750 GB | $4.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (6.0 GHz) | 2 GB | 20 GB | 1,000 GB | $5.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1.5 | 2 cores (6.0 GHz) | 2 GB | 20 GB | 1,500 GB | $6.95/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (6.0 GHz) | 4 GB | 30 GB | 2,000 GB | $11.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-3 | 4 cores (6.0 GHz) | 4 GB | 30 GB | 3,000 GB | $14.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (6.0 GHz) | 8 GB | 60 GB | 4,000 GB | $23.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (6.0 GHz) | 8 GB | 60 GB | 5,000 GB | $29.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (6.0 GHz) | 16 GB | 80 GB | 6,000 GB | $47.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-12 | 16 cores (6.0 GHz) | 16 GB | 80 GB | 8,000 GB | $60.95/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (6.0 GHz) | 32 GB | 100 GB | 10 TB | $95.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |

### Premium Network (Hong Kong, Japan Osaka) — Same Prices, Lower Transfer Quota

| Plan | CPU | RAM | Storage | Transfer | Price | Link |
|---|---|---|---|---|---|---|
| VM-0.5 | 1 core (6.0 GHz) | 512 MB | 5 GB | 250 GB | $2.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (6.0 GHz) | 1 GB | 10 GB | 250 GB | $4.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (6.0 GHz) | 2 GB | 20 GB | 500 GB | $5.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (6.0 GHz) | 4 GB | 30 GB | 1,000 GB | $11.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (6.0 GHz) | 8 GB | 60 GB | 2,000 GB | $23.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (6.0 GHz) | 16 GB | 80 GB | 3,000 GB | $47.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (6.0 GHz) | 32 GB | 100 GB | 5,000 GB | $95.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |

### Premium Plus Network (Malaysia Premium) — Best Local Malaysia Routing

| Plan | CPU | RAM | Storage | Transfer | Price | Link |
|---|---|---|---|---|---|---|
| VM-0.5 | 1 core (6.0 GHz) | 512 MB | 5 GB | 150 GB | $3.49/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (6.0 GHz) | 2 GB | 20 GB | 300 GB | $5.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (6.0 GHz) | 4 GB | 30 GB | 600 GB | $11.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (6.0 GHz) | 8 GB | 60 GB | 1,000 GB | $23.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (6.0 GHz) | 16 GB | 80 GB | 2,000 GB | $47.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (6.0 GHz) | 32 GB | 100 GB | 4,000 GB | $95.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |

> **Discount tip:** Use promo code **EVOXT595** or **BHW595** at checkout for a **40% recurring discount** on VM-1 plans and above. That makes the VM-1 effectively about $3.59/month — permanently, not just the first billing cycle. One code per order.

---

## Step 3: Deploy Your VPS

Once you've 👉 [created your Evoxt account](https://bit.ly/Evoxt) and picked a plan, deployment takes about 2–3 minutes.

During the deploy flow you'll configure:

1. **Region** — pick the data center closest to your users
2. **Operating system** — Ubuntu 22.04 or 24.04 LTS is the safest bet for beginners. Debian works great too. If you need Windows with RDP, that's available at no extra cost.
3. **Hostname** — just a label for your own reference
4. **Authentication method** — SSH key (recommended) or password

Hit deploy. Within a few minutes you'll receive your VPS IP address and login credentials.

---

## Step 4: Connect to Your VPS via SSH

SSH (Secure Shell) is how you log into a Linux VPS from your local machine. It's not scary. Open a terminal and run:

bash
ssh root@YOUR_VPS_IP


On Windows, use Windows Terminal or PuTTY. On macOS and Linux, the built-in terminal works fine.

The first time you connect, it'll ask you to confirm the server's fingerprint. Type `yes`. Enter your password or let your SSH key handle authentication automatically.

You're in. You now have a command prompt on your own server.

---

## Step 5: Update the System

The very first thing you do on any new server is update the package list and installed packages. This patches known security vulnerabilities before you do anything else.

bash
apt update && apt upgrade -y


This takes a minute or two. Let it run.

---

## Step 6: Create a Non-Root User

Running everything as root is like doing your daily computing as Windows Administrator — technically possible, but a single typo can wipe your whole system. Create a regular user and give them sudo access:

bash
adduser yourname
usermod -aG sudo yourname


Then switch to that user for everything going forward:

bash
su - yourname


---

## Step 7: Set Up SSH Key Authentication (and Disable Password Login)

Password-based SSH login gets brute-forced constantly. SSH keys are both more secure and more convenient. If you didn't add an SSH key during Evoxt's deploy step, do it now.

Generate a key pair on your local machine (if you don't have one):

bash
ssh-keygen -t ed25519


Copy the public key to your VPS:

bash
ssh-copy-id yourname@YOUR_VPS_IP


Then edit `/etc/ssh/sshd_config` and set:


PasswordAuthentication no
PermitRootLogin no


Restart SSH: `sudo systemctl restart ssh`

---

## Step 8: Configure a Firewall

Evoxt includes an enterprise-level Layer 3 firewall you can manage from the control panel with a few clicks — no terminal needed for basic rules. But for more granular control at the OS level, UFW is simple and reliable:

bash
sudo apt install ufw
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp   # HTTP
sudo ufw allow 443/tcp  # HTTPS
sudo ufw enable


Check the status: `sudo ufw status`

---

## Step 9: Install Your Software Stack

This is where "set up VPS server" splits into different paths depending on what you're actually building:

**For a web server (WordPress, static sites, APIs):**

bash
sudo apt install nginx
# or
sudo apt install apache2


Evoxt also offers 1-click app deployment from their control panel, covering WordPress with LiteSpeed, LAMP, LEMP, Docker, GitLab, Nextcloud, CyberPanel, Joomla, Magento, and more. If you just want to get WordPress running without touching the command line, use that.

**For a Discord bot or Python app:**

bash
sudo apt install python3 python3-pip
pip3 install -r requirements.txt


**For Node.js apps:**

bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs


---

## Step 10: Enable Automatic Security Updates

Keeping your system patched is basic hygiene. Set it and forget it:

bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades


---

## Step 11: Set Up Monitoring and Backups

Evoxt automatically takes weekly offsite backups for every plan — no action needed on your end. If you want daily or more frequent backups, you can configure a paid backup plan from the VM control panel.

For monitoring, the Evoxt dashboard gives you CPU, RAM, disk, and network stats out of the box. For more detailed application monitoring, tools like Netdata or Prometheus are worth setting up once you're comfortable with the basics.

---

## What People Actually Say About Evoxt

The reviews break down pretty consistently: people are surprised by how fast the servers are at this price point, and the included weekly backups feel like a genuinely unexpected bonus. One user noted they'd been running their service on Evoxt for over a year with no complaints. Another said their VM-1 handled a heavy bot and browser usage simultaneously without lag.

The honest caveats: support response times can stretch to 4–8 hours during peak periods, especially for billing-related tickets. Technical support tends to be quicker. If you need 24/7 instant response SLAs, that's worth weighing. For most individual developers and small teams, response times are fine.

---

## Frequently Asked Questions

**Do I need to know Linux to set up a VPS?**
You'll need to run some commands, but nothing here requires deep expertise. Ubuntu with basic terminal familiarity is enough to follow this guide. Evoxt's 1-click apps reduce the command-line work significantly.

**What operating system should I choose?**
Ubuntu 22.04 or 24.04 LTS for most use cases — wide support, excellent documentation, easy to find help online. Debian is a good alternative. Windows is available if your app requires it.

**Can I upgrade my plan later?**
Yes. With Evoxt you can scale individual resources (CPU cores, RAM, bandwidth) without changing plans. Or you can upgrade to a higher VM tier at any time.

**What payment methods does Evoxt accept?**
Credit cards, debit cards, PayPal, Bitcoin, Litecoin, Ethereum, and USDT (Tron). Crypto-friendly in practice, not just in the marketing copy.

**Is there a money-back guarantee?**
Evoxt offers a 24-hour refund policy. If you deploy and the server isn't working for you within the first 24 hours, you can get a full refund.

---

## Bottom Line

Setting up a VPS server is less intimidating than it looks. The core steps are: pick a provider, deploy, connect via SSH, update the system, create a user, lock down SSH, configure a firewall, install your software. That's it. A focused afternoon gets you there.

For the provider, Evoxt hits a sweet spot that's hard to find elsewhere — CPU frequencies that genuinely outperform competitors at higher price points, transparent pricing with no hidden bandwidth fees, included weekly backups, and 16 global data center locations. The 40% recurring discount (code **EVOXT595**) on VM-1 and above makes the math even more compelling.

👉 [Get started with Evoxt and deploy your first VPS](https://bit.ly/Evoxt) — you'll be logged in and running commands within a few minutes.

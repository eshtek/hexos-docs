---
title: Use your own domain with HexOS Anywhere
description: The DNS records your own domain needs for HexOS Anywhere, and what to watch for at common DNS providers
published: true
date: 2026-12-07T22:28:12.142Z
tags: remote access, hexos anywhere, custom domain, dns, cname, cloudflare, namecheap, godaddy, porkbun, squarespace, route 53
editor: markdown
dateCreated: 2026-11-13T17:16:00.718Z
---

# Use your own domain with HexOS Anywhere

> **Info:** A custom domain is part of HexOS Anywhere, an add-on for HexOS Lifetime. See [Get HexOS Anywhere](/features/remote-access#get-hexos-anywhere).
{.is-info}

With HexOS Anywhere on, each app you share gets its own HexOS address. If you own a domain, you can use it instead, so Jellyfin answers at `jellyfin.example.com`. Your connection stays encrypted all the way to your server: we pass it along without reading it.

To use your domain, you add one DNS record where you manage it. If your DNS provider doesn't accept that record, you add a few instead (see [If your DNS provider does not accept the asterisk](#if-your-dns-provider-does-not-accept-the-asterisk)).

New to HexOS Anywhere? [HexOS Anywhere](/features/remote-access) covers the rest: turning it on for an app, sign-in, TV and phone apps, and limiting where visitors come from.

## Add your domain

1. In the Command Deck, open **Settings** > **Anywhere** > **Custom domain**. On a server that doesn't run HexOS, open **Settings** > **Custom domain** on the Anywhere page.
2. Type your domain, such as `example.com`, and select **Continue**.

<details>
<summary> Custom domain tab </summary>

![custom-domain-empty.png](/features/remote-access/custom-domain/custom-domain-empty.png){.medium .framed}
</details>

3. The Command Deck shows the record to add. Add it at your DNS provider, as described below.

<details>
<summary> The DNS record to add </summary>

![custom-domain-dns-record-pending.png](/features/remote-access/custom-domain/custom-domain-dns-record-pending.png){.medium .framed}
</details>

4. Back in the Command Deck, select **Re-check**. The badge changes from **Pending** to **Verified** once we find the record.

<details>
<summary> Domain verified </summary>

![custom-domain-verified.png](/features/remote-access/custom-domain/custom-domain-verified.png){.medium .framed}
</details>


5. To share your first app, click **Choose an app**, then pick its name. In the app's **Anywhere** tab, turn on **Anywhere**. Open the address shown there.

<details>
<summary> Choose an app after verifying your domain </summary>

![Choose an app on the verified domain card](/features/remote-access/custom-domain/choose-an-app.png){.medium .framed}
</details>

If you don't see **Choose an app**, open the app from **Apps** and click **Anywhere**. See [If an app has no Anywhere tab](/features/remote-access#if-an-app-has-no-anywhere-tab) if the tab is missing.

Most providers publish a change within minutes, but some take an hour or more (see [your provider](#notes-for-common-providers) below). If the check can't find the record yet, wait a little and select **Re-check** again.

Once your domain is verified, the apps you share answer only at their addresses on it, and their relay addresses stop working. Update your bookmarks and the addresses in TV and phone apps. If you remove the domain, your apps go back to their relay addresses.

## The records

| Type | Host | Value |
|---|---|---|
| CNAME | `*` | The value the Command Deck shows |
| CNAME | `_acme-challenge` (only if the Command Deck shows it) | The value the Command Deck shows |

Copy each value with its copy button in the Command Deck. They are unique to your account. Most setups need only the `*` record.

Leave **TTL** at your provider's default.

### Can I use more than one domain?

Each server can have one domain of its own, and every app on that server gets a name under it. A domain can belong to only one server. If you have two servers, each one can use a different domain.

### Type only the first part of the host

The Command Deck shows the full name, such as `*.example.com`, but most providers add your domain to the host for you. Type only `*` (and `_acme-challenge` if the Command Deck shows that record). If you type the full name, the record ends up at `*.example.com.example.com` and we won't find it.

### Turn off any proxy or CDN

The record must point straight at us. A provider setting that sends your traffic through its own servers (Cloudflare's orange cloud, Namecheap's HTTPS toggle) breaks the encrypted connection to your server. Set the record to **DNS only**.

### What the `*` record covers

The `*` record sends every name under your domain to us, except names that already have their own records. Your website at `www.example.com`, your email and anything else you set up keep working as they are. Those names can't be used for apps, though: an app named `www` wouldn't be reachable while `www` has its own record.

### One certificate for all your apps

The `*` record also lets your server get one certificate that covers all your apps. Certificates are listed in public logs that anyone can search, so one certificate for `*.example.com` keeps names like `jellyfin.example.com` out of them.

To check whether a wildcard certificate was issued, look up your domain on [crt.sh](https://crt.sh). For example, look for `*.example.com` if your domain is `example.com`. Renewals and other services can leave several entries. These public records show issuance history. To see which certificate an app uses now, open its address in your browser and view the certificate in the connection details.

This works only while `_acme-challenge` has no other records at your provider. An `_acme-challenge` TXT record, often left behind by an older SSL setup, stops your server from getting a certificate, and your addresses show a certificate error. The **Custom domain** tab then says **Your addresses can't get a security certificate yet**.

> **Warning:** Another service, such as your web host, may use the `_acme-challenge` record to renew its own certificate. Check that before you delete it. If a service still uses it, keep the record and use a subdomain that you don't use for anything else, such as `home.example.com`, as your domain in HexOS.
{.is-warning}

To fix it:

1. At your DNS provider, delete only unused `_acme-challenge` TXT records.
2. In the Command Deck, click **Re-check**.
3. If the Command Deck asks for a second DNS record, add the `_acme-challenge` CNAME it shows and click **Re-check** again.

If HexOS says that the DNS check didn't get through, it could not read your records. Click **Re-check** again after a few minutes. If your addresses open, you don't need to do anything.

If you added an `_acme-challenge` CNAME, keep it after that. HexOS uses it when it renews the certificate.

### If your DNS provider does not accept the asterisk

Some DNS providers, such as Wix, don't accept `*` as a host. You can still use your domain. Instead of one `*` record, add one CNAME record for each name you use. Every record gets the same value.

| Type | Host | Value |
|---|---|---|
| CNAME | `validation` | The value the Command Deck shows |
| CNAME | `_acme-challenge` | The same value |
| CNAME | The name of each app you share, such as `mealie` | The same value |
| CNAME | Your Command Deck name, such as `deck`, if you set one up | The same value |

- **Re-check** looks for the `validation` record. Without it, your domain stays **Pending**.
- Your server needs the `_acme-challenge` record to get a certificate. Without it, your addresses show a certificate error. If the Command Deck shows a different value for this record, use that value.
- An app's name is the first part of its address, shown in the app's **Anywhere** tab. For `mealie.k7pqm4tz.relay.hexos.com`, the name is `mealie`.
- Click the copy button next to **Value** and paste the value as it is. Don't add the app's name or anything else in front of it.
- Type each host yourself. The copy button next to **Host** copies `*.example.com`, which these providers refuse.

> **Warning:** An app can only be reached once its name has a record. When you share another app later, or change an app's address, add a record for the new name first.
{.is-warning}

### If your domain has CAA records

A CAA record says which certificate authorities may issue certificates for your domain. Most domains have none, and then there is nothing to do. If yours has one, add a CAA record that allows `letsencrypt.org`, or your server can't get its certificates.

## Command Deck

Once your domain is **Verified**, you can open your server's Command Deck from anywhere at an address on it, such as `deck.example.com`. We serve it through our relay the same way we serve your apps, so the connection stays encrypted all the way to your server.

1. Under **Command Deck** in the same tab, type a name, such as `deck`. Your domain is already filled in beside it.
2. Select **Apply**. The name can't be `join` or a name one of your apps uses.

<details>
<summary> Command Deck address field </summary>

![command-deck-name.png](/features/remote-access/custom-domain/command-deck-name.png){.medium .framed}
</details>

3. Open the address, such as `https://deck.example.com`, and sign in with your HexOS account as usual.

You don't need another DNS record: the `*` record you added already sends the name to us. If the name has a record of its own at your DNS provider, delete it, because a record for one name takes precedence over the `*` record. If your provider doesn't accept `*` and you added one record for each name instead, add one for this name too (see [If your DNS provider does not accept the asterisk](#if-your-dns-provider-does-not-accept-the-asterisk)). Like an app's address, a new Command Deck address can take a few minutes to start working.

### If signing in at this address fails

| You see | What to do |
|---|---|
| A page that says "We are sorry..." and "Invalid Redirect Uri" | The HexOS update of November 17, 2026 fixes this, and your server gets it on its own. Open your address again. If you still see this page, clear your browser's cookies for the address and try once more. |
| HexOS sign-in isn't turned on for this address | The address isn't saved and **Verified** for this server, or the server doesn't have HexOS Anywhere (an address your own proxy serves doesn't need it). Open the Command Deck at its usual address and check **Settings** > **Anywhere** > **Custom domain**. |
| HexOS sign-in didn't go through. Try again in a moment. | Wait a moment, then reload the page. |

### Advanced: your own reverse proxy

If you run a reverse proxy, you can instead serve the Command Deck from it at an address on another domain. That doesn't need HexOS Anywhere. See [Open the Command Deck through your own reverse proxy](/features/remote-access/own-reverse-proxy).

## Notes for common providers

### Cloudflare

- Set **Proxy status** to **DNS only** (the gray cloud) on every record you add for HexOS Anywhere. A proxied record won't work.
- Name: `*`, and `_acme-challenge` if the Command Deck shows that record.
- If you turned on **CNAME flattening** for all records, turn it off: a flattened record hides the CNAME we look for.
- An older SSL setup can leave `_acme-challenge` TXT records behind that don't always appear in the dashboard. To check, look up the TXT records for `_acme-challenge.example.com` with a DNS lookup tool. See [One certificate for all your apps](#one-certificate-for-all-your-apps) for what to do with them.
- Cloudflare can warn that your root domain (`example.com`) has no address record. HexOS does not need one: your app names come from the `*` record. Add a root record only if you want `example.com` itself to open a website.
- You may not see a **Flatten** switch on a record. Cloudflare offers it only on paid plans, and you do not need it for HexOS Anywhere.
- Changes take effect within about 5 minutes.
- After you turn on HexOS Anywhere with your domain, Cloudflare may show warnings about certificates issued outside Cloudflare. These warnings are a false positive and are safe to ignore. You don't need to turn off HexOS Anywhere because of them.

[Cloudflare: wildcard DNS records](https://developers.cloudflare.com/dns/manage-dns-records/reference/wildcard-dns-records/) · [Proxy status](https://developers.cloudflare.com/dns/proxy-status/)

### Namecheap

- Open **Domain List** > **Manage** > **Advanced DNS**, then **Add New Record** > **CNAME Record**.
- Host: `*`. Namecheap adds your domain itself, so don't type it.
- If your domain has an SSL certificate with web-based automation, turn the record's **HTTPS** toggle off.
- Remove any wildcard redirect (**Add Wildcard Redirect** under Redirect Domain); it uses the same `*` host.
- New records usually take effect within 30 minutes.

[Namecheap: wildcard subdomains](https://www.namecheap.com/support/knowledgebase/article.aspx/597/2237/how-can-i-set-up-a-catchall-wildcard-subdomain/) · [CNAME records](https://www.namecheap.com/support/knowledgebase/article.aspx/9646/2237/how-to-create-a-cname-record-for-your-domain/)

### GoDaddy

- In **DNS** > **DNS Records**, select **Add New Record**, then **CNAME**.
- Name: `*`, without your domain.
- Domain or subdomain forwarding changes your records. Don't forward the name you use for the Command Deck.
- Changes usually take effect within an hour, but can take up to 48 hours.
- We haven't confirmed that GoDaddy accepts a `*` CNAME for every domain. If it refuses the record, you can move your domain's DNS to a provider that does, such as Cloudflare, and keep the domain registered at GoDaddy.

[GoDaddy: add a CNAME record](https://www.godaddy.com/help/add-a-cname-record-19236)

### Porkbun

- New domains come with parking records pointing at `pixie.porkbun.com`, including one at `*`. Delete them first, or Porkbun refuses the new record because "a CNAME or ALIAS record with that host already exists".
- Host: `*`, without your domain.
- Porkbun can add `_acme-challenge` TXT records when it issues its free certificate. If you’re unsure which service uses a TXT record, leave it in place and ask Porkbun before removing it. Keep any `_acme-challenge` CNAME you copied from the Command Deck. [Why Porkbun adds these records](https://kb.porkbun.com/article/270-why-are-there-acme-challenge-dns-records-on-my-domain)
- Don't use **Park domain** later: it deletes the `*` record.

[Porkbun: wildcard records](https://kb.porkbun.com/article/94-what-is-a-wildcard-dns-record) · [Record already exists](https://kb.porkbun.com/article/239-cname-alias-record-with-that-host-already-exists-error) · [Parking](https://kb.porkbun.com/article/183-how-to-reset-dns-and-park-your-domain)

### Squarespace Domains (including former Google Domains)

- Squarespace adds your domain to the name itself: type `*`.
- Paste the value without a dot at the end; Squarespace can't save a value that ends with one.
- If it offers **Replace record**, check what it would replace first: it deletes the existing record.
- Changes can take 24 to 48 hours.
- We haven't confirmed that Squarespace accepts a `*` CNAME. If it refuses the record, you can move your domain's DNS to a provider that does.

[Squarespace: edit your DNS records](https://support.squarespace.com/hc/en-us/articles/360002101888-Edit-your-domain-s-DNS-records)

### Amazon Route 53

- In your hosted zone, select **Create record**. Record name: `*`. Record type: **CNAME**.
- The value works with or without a dot at the end.
- Changes reach Route 53's servers within about a minute.

[Route 53: wildcards](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DomainNameFormat.html)

### Other providers

- **Gandi**: end the value with a dot (`.`), or Gandi adds your domain to the end of it.
- **Hetzner**: end the value with a dot (`.`), or Hetzner adds your domain to the end of it.
- **DigitalOcean**: end the value with a dot. DigitalOcean documents wildcards for A and AAAA records; we haven't confirmed a `*` CNAME there.
- **Hover**: new domains may come with a `*` A record. Delete it before adding the CNAME.
- **Wix**: doesn't accept `*` as a host. Add one record for each name instead, as described in [If your DNS provider does not accept the asterisk](#if-your-dns-provider-does-not-accept-the-asterisk).

## When the check doesn't pass

| The Command Deck says | What to do |
|---|---|
| We couldn't find the record yet | Check that the host is only `*`, then give it time: some providers take an hour or more. |
| The record points somewhere else | Copy the value again with the copy button, and check that the record isn't proxied. |
| This domain is already connected to HexOS somewhere else | Remove it where it's connected, then select **Re-check**. |
| We couldn't check the record right now. Try again in a few minutes. | Wait a few minutes, then click **Re-check** again. |
| Your record is right. The relay is still confirming it; HexOS checks again every few minutes, or check now. | Your record is fine. Wait a few minutes. The badge changes to **Verified** on its own, or click **Re-check**. |
| The relay can't find your record yet | HexOS found your record, but the relay can't see it yet. Wait up to an hour. If the message stays, check that you saved the record at the DNS provider your domain uses now. |
| The relay sees the record pointing somewhere else | If you changed the record in the last hour, wait: the old value may still be in use. Otherwise, copy the value again with the copy button. |
| The relay found your record but couldn't follow it to HexOS | Don't change your record. HexOS checks again every few minutes. If the message stays for a day, contact HexOS support. |
| The relay couldn't look up your domain | Wait a few minutes. If the message stays, ask your DNS provider to check your domain for DNS or DNSSEC errors. |
| The relay stopped waiting for this domain to be confirmed | Click **Re-check** to start again. |
| The relay's entry for this domain is incomplete | Remove the domain in HexOS and add it again. Then update your DNS record with the new value. |
| The relay didn't accept this domain, and HexOS couldn't tell why | Wait a few minutes. If the message stays, contact HexOS support. |
| My DNS provider won't accept `*` as the host | See [If your DNS provider does not accept the asterisk](#if-your-dns-provider-does-not-accept-the-asterisk). |

### My domain is verified, but my browser shows a certificate error

For an app, first look under **Settings** > **Anywhere** > **Overview** > **Apps**. If the app isn't listed, [turn on sharing for it](/features/remote-access#turn-on-hexos-anywhere-for-an-app). If you just turned sharing on, leave it on. Even if the switch shows **On**, the address may show a security warning until your server gets its certificate. Try again later.

**Verified** means HexOS checked your DNS record and registered the domain with the relay. Your browser also needs a valid certificate for the exact address you open.

First check your Geo-restrictions in **Settings** > **Anywhere** > **Security**. When they leave out the country you're connecting from, the relay turns you away and the browser shows `ERR_SSL_PROTOCOL_ERROR`. See [What a blocked visitor sees](/features/remote-access#what-a-blocked-visitor-sees).

Next, open **Settings** > **Anywhere** > **Custom domain**. If it says **Your addresses can't get a security certificate yet**, follow the steps in [One certificate for all your apps](#one-certificate-for-all-your-apps).

Then open your custom Command Deck or app address in a private browser window. If you see the same warning, leave your DNS records in place and send HexOS support a private message with the hostname (for example, `deck.example.com`) and the exact error shown in your browser (for example, `ERR_SSL_PROTOCOL_ERROR`).

[Back to HexOS Anywhere](/features/remote-access#use-your-own-domain)

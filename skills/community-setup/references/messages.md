# Messages for the admin to send

Fill in every `[bracket]` from the research before showing a message, and drop any line
that doesn't apply. Show each one in a code block so it's easy to copy, and remind the admin
to send it. Send one through Slack's connector only if the admin says yes to that.
`community-setup` uses the IT and design messages; the support message is for an admin who
asks for a custom domain on its own.

## Tightknit support: custom domain

To: support@tightknit.ai

```
Subject: Custom domain for [community name]

Hi Tightknit team,

We'd like to move our community site to a custom domain.

Community: [community name]
Current site: [current site url]
Custom domain we want: [community.example.com]
Our IT contact for DNS: [name, email]

Could you send us the DNS record to add? Thanks!

[admin name]
```

## IT team: custom domain and firewall

```
Cc: support@tightknit.ai
Subject: DNS record and allowlist for our new community site

Hi [IT team / name],

We're launching our community on Tightknit, and we'd like it at [community.example.com].

1. DNS: I've copied Tightknit support, who will reply with the DNS record for
   [community.example.com] (our current site is [current site url]). Could you add it
   when it arrives?

2. Allowlist: so colleagues on the company network can open the site, please allowlist:
   - [community.example.com] (for a bare domain, both example.com and *.example.com)
   - api.tightknit.ai
   - cdn.tightknit.ai
   - assets.tightknit.ai

   A new domain has no browsing history, so web filters can block it by mistake until it's
   allowlisted.

Background: https://docs.tightknit.ai/community-site/custom-domain

Thanks!
[admin name]
```

## Design team

```
Subject: Graphics for our community launch

Hi [design team / name],

We're launching our community site and Slack community on Tightknit and need a few graphics
in our brand. Each one has a Canva template sized correctly if that's easier.

[for each missing image, one line:]
- [Image name]: [size], used for [where it appears]. Template: [Canva link]

Export at these sizes or larger (PNG, or JPG for photos). The profile frame, if included,
needs a transparent background.

Brand colors we're using: [hex values from the research]
Could we have these by [date]?

Thanks!
[admin name]
```

## Journey planning

```
Hi team,

We're setting up an onboarding journey for new community members: a short checklist they
complete in their first couple of weeks, with a badge at the end. Here's a first draft.
What would you add, cut, or change?

1. [milestone]
2. [milestone]
3. [milestone]
4. [milestone]
5. [milestone]

Badge name: [name]
Message they get when they finish: "[message]"

Also: does anyone want to design the badge (500 x 500 px)?

Please reply by [date].
```

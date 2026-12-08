<p align="center">
  <img src="nightloom-header.png" alt="Nightloom Sleep Co. case study header" width="100%">
</p>

# From one-time headset buyer to subscribed Sleeper

A marketing operations case study for a fictional sleep technology brand, Nightloom Sleep Co.

**Read it live:** https://mollypw.com/Nightloom-Sleep-Co.-A-Multi-Channel-Loyalty-Journey/

## What this is

Nightloom Sleep Co. sells premium sleep technology and calls its customers Sleepers. Most of them buy one entry-price product, a $129 headset, and never come back. This case study is how I would close that gap: one 119-day customer journey that runs across three channels, then carries Aura Topper buyers ($1,299) into a paid Sweet Dreams app subscription.

The three channels are:

- **Email** through Salesforce Pardot (officially Marketing Cloud Account Engagement now, but everyone still says Pardot)
- **Two-way SMS** through Mogli, an app that sends and receives texts from inside Salesforce
- **Paid social** on Facebook and Instagram, through Meta's Ads Manager

## What the case study covers

It is a design document, so it reads like a plan you could hand to a team. Sections include:

1. The business problem and the gap between a $129 headset and a $1,299 topper
2. Who qualifies, and how consent is collected before anything is sent
3. The 119-day calendar, with a separate track for people who never opt in to SMS
4. Where each system does its part (Shopify, Salesforce, Pardot, Mogli, Meta)
5. What happens when someone texts back, including STOP
6. One suppression layer across email, SMS, and paid ads
7. How I would prove the program is working, using a random 10% holdout group
8. Phase 2: moving Aura Topper buyers into the paid app subscription
9. Compliance operations, who builds what, and where AI agents could help run it

## The diagram

[![Full journey diagram, color-coded by system](nightloom-journey-diagram.png)](nightloom-journey-diagram.png)

Click the image to open it full size. Teal is Pardot, green is Salesforce, grey is Mogli, blue is Meta, and anything with a red outline is a suppression rule.

## What is real and what is made up

- **Made up on purpose:** the company, the products, the prices, the volumes, and all contact data. Nothing here comes from a real customer or employer.
- **Real:** how the platforms behave. The Salesforce, Pardot, Mogli, and Meta details come from each vendor's own documentation, and 28 numbered references at the bottom of the page link to the sources.
- **My design assumptions:** thresholds, intervals, and field names. The page labels these as assumptions wherever they show up.
- **Not run:** this is a plan on paper. I did not build it or run it in a live Salesforce, Pardot, Mogli, or Meta account, so the page tells the reader to confirm a few behaviors in a sandbox first.

## How it was made

I set the scenario and made the design decisions, and I used Claude to help draft the copy, build the diagram, and audit the page. The audit went through every SMS, paid social, and compliance claim, and anything the cited documentation did not support was cut or relabeled as a design assumption. For a real launch I would still have Legal and the platform admins confirm the details.

## What is in this repo

| File | What it is |
| --- | --- |
| `index.html` | The case study page |
| `nightloom-journey-diagram.png` | The full journey diagram |
| `nightloom-header.png` | The header image at the top of the page |
| `logo.svg` | The logo in the corner of the page |
| `README.md` | This file |

There is nothing to install. Open `index.html` in any browser, or just use the live link above.

## Questions or ideas

I would love to hear how you would run it differently. You can find me at [mollypw.com](https://mollypw.com).

<p align="right">
  <img src="logo.svg" alt="" width="48" height="48">
</p>

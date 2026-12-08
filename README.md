# Nightloom Sleep Co.: From One-Time Headset Buyer to Subscribed Sleeper

A portfolio design exercise in marketing operations. It shows the system I would build to move one-time buyers of a sleep tech brand to a higher-priced product and then to a paid app subscription, using Salesforce Pardot, two-way SMS through Mogli, and a suppression layer that also controls who sees the brand's Instagram and Facebook ads.

Nightloom Sleep Co. is a fictional brand, and it calls its customers Sleepers. This is not based on a real employer engagement.

## What the design covers

- **Who qualifies:** buyers whose only purchase is the $129 Hush Headset, 14 to 90 days after the order
- **Consent first:** a fork between Sleepers who opted in to SMS and those who did not, with double opt-in
- **A 119-day cadence:** email and SMS touches on a fixed calendar
- **A high-intent override:** an automatic SMS when someone views a higher-priced product page twice within 48 hours
- **Two-way SMS replies:** what happens automatically for STOP, keywords, and unmatched messages
- **Phase 2:** after an Aura Topper purchase, a behavior-based sequence that moves the Sleeper onto the Sweet Dreams app and, if they choose, a paid monthly plan
- **One suppression list, three channels:** email, SMS, and Meta ads all stop for the same reasons

## What is real and what is invented

- **Real:** the platform mechanics. The Mogli and Pardot integration behavior and Meta's Customer List Custom Audience and exclusion audience features come from each platform's documented behavior.
- **Invented:** the company, the products, the Sweet Dreams app and its subscription tiers, the volumes, and every contact record and KPI figure. No real employer or customer data appears anywhere in this project.

## Files

- `index.html`: the full case study page
- `nightloom-journey-diagram.png`: the end-to-end journey diagram
- `nightloom-header.png`: the page header and link preview image
- `logo.svg`: the monogram used on the page

## About the author

Molly Purcell-Weatherwalks, marketing operations and CRM analytics.
LinkedIn: linkedin.com/in/purcell-molly

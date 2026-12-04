# FCA Warning List and FTC alerts (3 to 4 Dec 2026, partial day)

- **Recorded:** 4 Dec 2026, about 1:10 pm ET. The 4 Dec items are a partial-day cutoff: the list publishes through the day, so later 4 Dec additions go in the next entry.
- **Sources:** [FCA Warning List](https://www.fca.org.uk/consumers/warning-list-unauthorised-firms), [FTC consumer alerts](https://consumer.ftc.gov/consumer-alerts)
- **Gap check:** the 3 Dec entry was recorded at about 1:15 pm ET and held four notices. Four more 3 Dec notices appeared on the list after that cutoff and are entered here. OFAC had nothing new since 23 Nov.

## FCA warnings first published 3 Dec 2026 (after the earlier cutoff)

Each notice says the firm or individual is not authorised by the FCA and may be targeting people in the UK. Addresses are source-reported, not verified locations, and not proof of fraud.

- **Cover Me / cover-me.insure:** [FCA notice](https://www.fca.org.uk/news/warnings/cover-me-wwwcover-meinsure). Lists a London address, a phone number, an email and a website.
- **Amir Mahvan:** [FCA notice](https://www.fca.org.uk/news/warnings/amir-mahvan). An individual's name. The only contact detail listed is a video-platform channel; no postal address.
- **unitedbuildingsociety.online:** [FCA notice](https://www.fca.org.uk/news/warnings/unitedbuildingsocietyonline). Lists a London address and a website.
- **ACCESS WORLD TRUST:** [FCA notice](https://www.fca.org.uk/news/warnings/access-world-trust). Lists a partial address in the Hounslow area and a website.

## FCA warnings first published 4 Dec 2026 (partial day)

- **TRUST GATE BANKK:** [FCA notice](https://www.fca.org.uk/news/warnings/trust-gate-bankk). Lists an address in Virginia, United States, and a website.
- **Household Service Group Ltd:** [FCA notice](https://www.fca.org.uk/news/warnings/household-service-group-ltd). Lists a UK address, two phone numbers, two email addresses and two websites.
- **Capital City Trust Bank:** [FCA notice](https://www.fca.org.uk/news/warnings/capital-city-trust-bank). Lists a New York address (with the country given as United Kingdom) and a website.

## Listing updates, not read in detail

- **www.jasmine-fx.com:** first published 3 Jun 2025, listed as updated 4 Dec 2026.
- **Ellington Trade / Prime Capital LLC:** first published 26 Jun 2026, listed as updated 4 Dec 2026.

What changed in these is not recorded here.

## FTC consumer alerts dated 3 Dec 2026

- **Home warranty letters:** [FTC alert](https://consumer.ftc.gov/consumer-alerts/2026/12/home-warranty-letter-may-not-be-what-it-seems). Warns about mailed home warranty offers with urgent "final notice" style wording that may claim a link to the reader's mortgage or utility company. The FTC advises checking with that company using a number you already know, not one on the letter.
- **Family Dollar settlement:** [FTC alert](https://consumer.ftc.gov/consumer-alerts/2026/12/family-dollar-shoppers-you-may-be-eligible-receive-money). Describes a settlement over shelf-versus-register pricing and how eligible shoppers claim a gift card, with claims made through the company's refund administrator. This is a consumer notice about a settlement, not a scam warning. A settlement claim channel is also something impersonators can copy, so checking the claim site against the FTC page is the safe route.

## Typology

unauthorised firm (seven new); individual-name listing with no postal address (one); bank-style or building-society names (four); insurance-themed name (one); mailed-offer impersonation of a lender or utility (FTC); settlement-claim notice (FTC)

## Candidate detection signals (hypotheses)

- [hypothesis] "Bank", "Trust" and "Building Society" in a firm name next to an address or website that does not obviously match a real institution may be worth checking against the FCA Firm Checker and the Bank of England's list of authorised banks. TRUST GATE BANKK repeats a doubled letter in "Bank", a spelling pattern that may be worth grouping for review. The name alone proves nothing.
- [hypothesis] The Capital City Trust Bank notice gives a New York address with the country listed as United Kingdom. A mismatch like this in source-reported details may be a data-quality flag worth reviewing, not evidence about the firm.
- [hypothesis] TRUST GATE BANKK lists another Virginia address, like several bank-style notices on 3 Dec. If the FCA's contact details are accurate, comparing addresses across notices may group warnings for review. It is a lead to check, not a link between firms.
- [hypothesis] A building-society name on an ".online" domain may be worth checking against the domain's age and the real society's own domain. The notice does not say either.
- [hypothesis] The FTC home warranty alert and the Household Service Group Ltd notice both concern household-service offers, but they are separate sources and nothing here connects them.

## Limits

These are authorisation warnings, not findings that each firm committed fraud beyond what the FCA states. Phone numbers, street addresses and email addresses in the notices are deliberately not reproduced. Signals above are review hypotheses only, not validated detection rules.

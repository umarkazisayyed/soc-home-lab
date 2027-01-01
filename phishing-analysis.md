# Phishing email analysis

**Sample:** `email/sample-100.eml` from [Phishing Pot](https://github.com/rf-peixoto/phishing_pot), a public collection of phishing emails caught by honeypots. I read it in the browser and did not open any link.

**Verdict:** phishing.

## Summary

A Portuguese email using Visa's name offers a World Cup 2026 prize worth R$100,000 and asks the reader to click "Quero Participar" (I want to take part).

## Headers

| Field | Value | What it tells me |
|---|---|---|
| From | Visa, at `promocoes701035750` | Not a real domain and not Visa's |
| Reply-To | `suporte@notificacoes` | Different from the sender, also not a real domain |
| SPF | none | The sending server could not be verified |
| DKIM | none | The message was not signed |
| DMARC | none | No policy to check against |
| Sender IP | 95.179.194.86 | A hosting server |
| X-Mailer | Custom Mailer v1.0 | Unusual sending software |

## Sender IP

AbuseIPDB, checked on 31 December 2026: hosting server in London (The Constant Company, Vultr hostname), 0% abuse score, no reports. A clean score only means nobody has reported it.

## Link

Written here in a safe form so it cannot be clicked:

`hxxps://cop4asojateosom0-1094100152898[.]us-central1[.]run[.]app/?cid=<recipient address>`

- It points to a Google Cloud Run address, not a Visa website.
- The recipient's email address is in the link, so the attacker can see who clicked.
- The attacker left a note in the code, "Substitua o href="SITE" pelo link real" (replace "SITE" with the real link). This suggests a reused template.

## Recommended actions

1. Delete the email and do not click the link.
2. Block the sender IP and the link's full hostname.
3. Search mail and web logs for anyone who received it or visited the link.
4. If someone entered card or login details, reset the password and contact the card issuer.

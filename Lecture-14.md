# Lecture 14 - Phishing (Dr. Giovanni Apruzzese)

## Phishing Landscape

- Phishing attacks are continuously increasing
- Most detection methods still rely on blocklists of malicious URLs
- Countering phishing websites can be done via data-driven methods

## Types of ML Based Phishing Detectors

### Feature-Based Detectors

- Feature-based detectors can be used to detect phishing with very high accuracy but has extremely high consumption of resources.
- Detection is done via
    - **The URL:**  Long URLs are more likely suspicious
    - **The HTML:** Phishing webpages have many elements hosted under a different domain
    - **Reputation:** a webpage whose domain has been active for a long time, or that is indexed in Google, is likely benign

### Reference-Based Detectors

- Most phishing websites try to mimic well-known brands. Reference-based detectors can provide protection against phishing websites that target a restricted set of brands (e.g. Paypal, Amazon)
- Works very well when the “visual similarity” is carried out from a logo perspective.
- Limitation**:** Only protects brands included in the detector's reference list.

**Workflow**

1. Check if webpage is visually similar to a webpage of well-known brands (e.g. logo extraction)
2. if a match is found, then the detector checks if the given webpage is hosted under the same domain of the well-known brand
3. If yes, then the website is benign. If not, then the website is likely phishing.

## Evading Phishing Website Detectors

- Phishing websites are taken down quickly. The moment they are blocklisted, they become useless.
- Phishing “evasion” is a two-step process:
    1. The website must bypass the detector
    2. the website must be able to mislead the human user (e.g. user must still click on the button / submit the credentials)
- Because phishing sites have short lifespans, attackers avoid heavy resource investments per page and favor scalable evasion tactics.
- **Perturbation: T**iny, subtle modifications made to an input like altering a single pixel in a fake logo or swapping one character in a phishing URL.

### Evading “Logo-based” Phishing Website Detectors

- The attacker expects the detector to have the “phished” brand in the protected set so he will manipulate the logo so the discriminator has lower confidence.
- The attack applies “Generative Adversarial Perturbations” (GAP)
- The GAP automatically “learns” to craft adversarial logos that mislead the logo discriminator while being minimally altered.
- When the attacker and defender use the same model architecture, the attack achieves a ~100% fooling ratio.

### LogoMorph

- Targets the full end-to-end detection pipeline rather than just the isolated logo discriminator.
- Uses diffusion models to alter image logos while preserving visual semantics for human users. (e.g. changing fonts, altering image logos just below the detection threshold)
- The main takeaway is: These systems can be evaded.

## The Human Factor

- **Research Gap:** Technical adversarial ML papers evaluate attacks only against models (ignoring whether humans still fall for the altered page), while user studies test phishing samples that automated detectors would block.
- They (Dr. Giovanni Apruzzese and his team) combined “technical” work with “user studies” with their research.
- **User Study 1:** They showed people an original logo and two attack examples from LogoMorph that had bypassed detection
    - Participants identified adversarial phishing pages slightly better than baseline phishing pages but still missed ~41% of adversarial attacks.
    - **Adversarial:** Subtle visual noise added specifically to trick an AI into not flagging the logo.
    - Altough, only 23% of participants who correctly spotted a phishing page cited the altered logo as their reason.
- **User Study 2:** They tested user trust rate with webpages that used gradual curtain effect (where the logo starts off as completely hidden but gets progressively revealed) or pixelation (where the logo starts off very pixelated and becomes more crisp later on).
    - Roughly 70% of participants still trusted the webpages despite the gradual curtain or pixelation rendering delays, showing that low-cost timing attacks successfully deceive both automated detectors and human users.
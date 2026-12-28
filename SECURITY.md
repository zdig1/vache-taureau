# Politique de sécurité

## Versions prises en charge

Seule la dernière version disponible sur la branche principale (`main`) et déployée sur GitHub Pages reçoit des correctifs de sécurité.

| Version | Prise en charge |
| ------- | ---------------- |# Security Policy

## Supported Versions

Security updates are provided for the latest version of Quran Reader.

Older versions may no longer receive security fixes. Users are encouraged to install the latest release.

| Version | Supported          |
|---------|--------------------|
| 1.1.x   | :white_check_mark: |
| < 1.1   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Instead, report privately via **GitHub Security Advisories**:

👉 https://github.com/zdig1/quranreader/security/advisories/new

When reporting an issue, include:
- A clear description of the vulnerability.
- The affected application version and platform (Android / Web / iOS PWA).
- Steps to reproduce the issue.
- The potential security impact.

## What to Expect

- **Acknowledgement:** within 3 business days.
- **Initial assessment:** within 7 business days.
- **Fix & disclosure:** we aim to release a fix within 30 days for confirmed high-severity issues. You will be credited in the release notes unless you prefer to remain anonymous.

## Scope

Security reports may concern:
- Application security and data handling.
- Local storage and user preferences.
- External links and network communications.
- Third-party libraries and dependencies.

### Out of Scope

- Known vulnerabilities in third-party dependencies already patched upstream.
- Issues requiring physical access to the user's device.
- Social engineering or phishing attacks.
- Denial of service through massive resource exhaustion.
- Automated scanner output without a concrete proof of concept.
- Reports about missing security headers that have no practical impact.

## Safe Harbor

We consider security research conducted in good faith to be authorized. We will not pursue legal action against researchers who:
- Report vulnerabilities privately through the channel above.
- Avoid privacy violations, data destruction, and service disruption.
- Give us reasonable time to fix the issue before public disclosure.

## Disclosure Policy

Please give us at least 30 days to fix the issue before publishing any details publicly. We will coordinate disclosure with you and credit you in the release notes (unless you prefer to remain anonymous).

Thank you for helping improve Quran Reader.

| 2.0.x   | :white_check_mark: |
| < 2.0   | :x:              |

## Signaler une vulnérabilité

Si vous découvrez une faille de sécurité dans **Vache/Taureau**, merci de **ne pas ouvrir d'issue publique** si elle peut être exploitée.

Vous pouvez signaler le problème :
1. En utilisant la fonctionnalité **Private vulnerability reporting** (onglet *Security* → *Report a vulnerability* sur GitHub), si elle est activée.
2. Ou en ouvrant une issue discrète demandant un contact privé pour détailler la faille.

Merci d'inclure :
- Une description claire du problème.
- Les étapes pour reproduire la vulnérabilité.
- L'impact potentiel.

## Notes de sécurité du projet

- **Stockage local uniquement :** La version active fonctionne entièrement côté client (`localStorage` et Service Worker) et ne collecte aucune donnée personnelle sur un serveur externe.
- **Module expérimental (`score.js`) :** Ce fichier contient une ébauche d'intégration avec l'API GitHub et n'est pas chargé dans `index.html`. **N'ajoutez jamais de jeton d'accès personnel (PAT) GitHub côté client** dans un dépôt ou une application publique.

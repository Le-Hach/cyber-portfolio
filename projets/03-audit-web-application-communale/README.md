# 03 · Audit de sécurité d'une application communale

**Contexte :** projet en équipe de 3, Guardia Cybersecurity School, novembre 2026, avec rapport écrit et restitution orale
**Cible :** espace citoyen en ligne d'une mairie fictive (démarches, rendez-vous, messagerie, gestion documentaire), fourni comme environnement d'entraînement
**Type :** test d'intrusion applicatif en **boîte grise** (compte citoyen standard), avant mise en production

`Burp Suite` `Nmap` `curl` `DevTools` `OWASP Top 10 (2021)`

> ⚠️ Cette fiche présente la **démarche** et les **types de vulnérabilités** trouvées. Les adresses de la cible, les charges d'exploitation et les preuves sont volontairement retirées : l'environnement sert encore à d'autres étudiants.

---

## 🧭 Méthodologie

1. **Reconnaissance** : cartographie de l'application, énumération des pages et endpoints, scan de ports et de services, analyse DNS et du certificat.
2. **Analyse des accès** : authentification, gestion de session (JWT), contrôles d'autorisation (IDOR, pages privilégiées).
3. **Exploitation** : reproduction et preuve de chaque faille, puis enchaînement en scénario de compromission.
4. **Restitution** : qualification de la criticité, recommandations, plan d'action priorisé.

L'IA a servi de **copilote d'audit** (reformulation, compréhension de fonctions, pistes d'attaque). Chaque hypothèse a été reproduite et validée manuellement sur la cible.

## 📊 Résultats

**Verdict : niveau de sécurité critique**. L'application ne doit pas être mise en production en l'état.

| Criticité | Nombre | Exemples de catégories |
|-----------|--------|------------------------|
| 🔴 Critique | 5 | Injection SQL (contournement d'authentification), IDOR sur des dossiers et des pièces justificatives, path traversal, accès au serveur |
| 🟠 Moyenne | 7 | Erreurs SQL verbeuses, rôle transporté dans le JWT, absence d'anti brute-force, clickjacking, XSS réfléchi et stocké |
| 🟡 Faible | 3 | En-têtes de sécurité manquants, bannières techniques, cookie sans `Secure` |

**Bonnes pratiques relevées aussi :** signature JWT vérifiée côté serveur, jetons anti-CSRF, cookie `HttpOnly` + `SameSite`, pièces jointes analysées par antivirus.

### Couverture OWASP Top 10 (2021)

| Catégorie | Statut |
|-----------|--------|
| A01 · Broken Access Control | 🔴 Critique |
| A03 · Injection | 🔴 Critique |
| A07 · Identification & Authentication Failures | 🔴 Critique |
| A04 · Insecure Design | 🟠 Moyenne |
| A05 · Security Misconfiguration | 🟠 Moyenne |
| A02 · Cryptographic Failures | 🟡 Faible |
| A06 · Composants obsolètes | À surveiller |

### Scénario de compromission (vue d'ensemble)

```mermaid
flowchart LR
    A[Reconnaissance] --> B[Lecture de fichiers serveur]
    B --> C[Récupération d'un secret d'accès]
    C --> D[Accès au serveur]
    D --> E[Pivot possible vers le réseau interne]
```

En parallèle, côté application : contournement de l'authentification → accès aux dossiers d'autres usagers → **fuite de données personnelles (enjeu RGPD)**.

## 🛠️ Plan d'action proposé

| Priorité | Actions |
|----------|---------|
| **P0** (avant mise en production) | Révoquer le secret exposé, corriger la lecture de fichiers, requêtes SQL paramétrées, contrôle d'autorisation côté serveur sur chaque objet |
| **P1** (rapidement) | Restreindre et durcir l'accès serveur, anti brute-force, messages d'erreur génériques, échappement des sorties + CSP |
| **P2** (planifié) | En-têtes de sécurité, cookie `Secure`, anti-clickjacking, masquage des bannières, fermeture des ports inutiles |

## 💡 Ce que j'en retiens

- Des failles « moyennes » isolées deviennent critiques une fois **enchaînées** : c'est le scénario de compromission qui convainc un décideur.
- Une vulnérabilité n'existe dans un rapport que si elle est **prouvée** et **reproductible**.
- Un bon rapport donne aussi les **bons points** et un **plan d'action priorisé**, pas seulement une liste de failles.

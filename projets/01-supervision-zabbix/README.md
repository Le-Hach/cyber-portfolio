# 01 · Supervision d'infrastructure avec Zabbix

**Contexte :** projet « Approfondissement ISR », Bachelor 2 (GCS2), Guardia Cybersecurity School, novembre 2026 (5 jours, rapport individuel)
**Objectif :** déployer un serveur de supervision, superviser des clients Linux et Windows, créer des alertes, puis analyser des incidents.

`Zabbix 8.0 LTS` `Grafana` `Ubuntu 26.04` `Windows Server` `MySQL` `Apache` `SSH` `VMware`

---

## 🏗️ Infrastructure

Quatre machines virtuelles sur un réseau NAT, sur un seul PC hôte :

```mermaid
flowchart LR
    ADM["PC hôte<br/>SSH · web"] -->|22 · 80 · 3000| SRV
    SRV["zbx-srv<br/>Zabbix server · MySQL · Apache · Grafana"]
    SRV <-->|10050 / 10051| WEB["lin-web<br/>Ubuntu (mode texte)"]
    SRV <-->|10050 / 10051| DB["lin-db<br/>Ubuntu (mode texte)"]
    SRV <-->|10050 / 10051| DC["SR-DC01<br/>Windows Server (AD)"]
```

| Machine | Rôle | Système |
|---------|------|---------|
| zbx-srv | Serveur Zabbix, base MySQL, interface web, Grafana | Ubuntu 26.04 LTS |
| lin-web | Client Linux n°1 | Ubuntu 26.04 (mode texte, 1 Go RAM) |
| lin-db | Client Linux n°2 | Ubuntu 26.04 (mode texte, 1 Go RAM) |
| SR-DC01 | Client Windows (contrôleur de domaine) | Windows Server |

## 🔧 Ce que j'ai fait

- **Administration Linux** : clonage de VM rendu propre (MAC, nom d'hôte, `machine-id`), IP fixes, gestion des services avec `systemd`, comptes de service dédiés.
- **SSH** : administration à distance depuis PowerShell, vérification de l'empreinte ED25519 ; durcissement prévu (`PermitRootLogin no`, authentification par clé, `MaxAuthTries 3`).
- **Zabbix** : installation depuis le dépôt officiel, base MySQL dédiée, agents Zabbix 2 sur Linux et Windows. 4 hôtes sur 4 supervisés.
- **Déclencheurs personnalisés** :

| Déclencheur | Sévérité | Expression |
|-------------|----------|------------|
| CPU élevé (> 80 %) | Haut | `avg(/lin-web/system.cpu.util,2m)>80` |
| Mémoire saturée (> 85 %) | Haut | `last(/lin-web/vm.memory.util)>85` |
| Hôte injoignable | Désastre | `nodata(/lin-web/agent.ping,1m)=1` |

- **Grafana** : branché sur l'API Zabbix par jeton, avec import de tableaux de bord.

## 🚨 Incidents analysés (8)

Trois provoqués pour tester les alertes, cinq rencontrés en conditions réelles :

| N° | Incident | Type | Cause / résolution |
|----|----------|------|--------------------|
| 1 | Saturation CPU | Provoqué | `stress-ng` : alerte en moins de 2 min, retour à la normale automatique |
| 2 | Panne d'un serveur | Provoqué | Coupure brutale : alerte « Désastre » environ 1 min après |
| 3 | Saturation mémoire | Provoqué | `--vm-bytes 90%` calculé sur la mémoire libre : test refait avec une taille fixe |
| 4 | Conflit d'adresse IP | Réel | Adresse APIPA sous Windows : doublon avec le serveur, corrigé |
| 5 | Agent en échec | Réel | Port 10050 tenu par l'ancien agent hérité du clone (`ss -tlnp`) |
| 6 | Grafana refusé par l'API | Réel | Apache ne transmettait pas l'en-tête `Authorization` à PHP |
| 7 | Horloge désynchronisée | Réel | VM suspendues ou clonées : il faut le NTP partout |
| 8 | Non-conformité Windows | Réel | Correctifs absents, SecureBoot et TPM désactivés |

**Méthode de diagnostic :** partir du symptôme (`systemctl status`), lire le journal du service, puis confirmer l'hypothèse par un test indépendant (`ss`, `curl`).

**Causes racines :** clonage de VM sans nettoyage, plan d'adressage non vérifié, ressources de l'hôte limitées, configuration Apache par défaut.

## 🤖 Usage de l'IA

J'ai utilisé un assistant IA comme guide et comme aide au diagnostic, en vérifiant chaque proposition sur le système réel. Plusieurs étaient fausses : une clé Zabbix inexistante, un changement de sous-réseau qui aurait cassé un autre lab, un paramètre `stress-ng` mal interprété. Je les ai documentées et corrigées dans le rapport.

## 💡 Ce que j'en retiens

- Une supervision ne vaut que par la méthode de diagnostic qui l'accompagne.
- Les incidents réels (port occupé, en-tête HTTP perdu, conflit d'IP) ont été plus formateurs que les incidents provoqués.
- Des horloges désynchronisées faussent la corrélation des logs, ce qui est critique en analyse d'incident de sécurité.

**Pistes d'amélioration :** notifications (e-mail, Teams), chiffrement PSK agent ↔ serveur, surveillance de `auth.log` (force brute SSH), fail2ban, Zabbix sous Docker Compose.

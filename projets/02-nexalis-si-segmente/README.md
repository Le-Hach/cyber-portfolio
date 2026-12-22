# 02 · NEXALIS : un SI segmenté, authentifié et supervisé

**Contexte :** projet de groupe (5 personnes), module « Techniques avancées de supervision et surveillance ISR », Guardia Cybersecurity School, décembre 2026 (2 semaines, soutenance finale)
**Entreprise fictive :** NEXALIS Services, 60 salariés, 5 services, site unique.
**Mon rôle :** exploitation et supervision, avec le déploiement du serveur **MONLOG01** (Zabbix, logs centralisés, NTP).

`pfSense` `Cisco IOS` `Active Directory` `802.1X / RADIUS (NPS)` `Zabbix 7.0 LTS` `Grafana` `rsyslog` `SNMPv3`

---

## 🎯 Besoins

Cloisonner les services, centraliser les identités, publier un site web en DMZ, contrôler l'accès filaire, et superviser l'ensemble avec des logs horodatés et des sauvegardes restaurables.

## 🏗️ Architecture

- **FW01 (pfSense)** route et filtre tout le trafic inter-VLAN, avec un refus par défaut journalisé.
- **Deux switches Cisco** agrégés en LACP, avec RSTP.
- **9 VLAN** en `10.60.X.0/24` :

| VLAN | Usage |
|------|-------|
| 10 · 20 · 30 · 40 | Postes des 4 services métier (DHCP relayé vers l'AD) |
| 50 | Informatique (poste d'administration) |
| 60 | Serveurs (contrôleur de domaine) |
| 70 | DMZ web |
| 80 | Management des équipements |
| 90 | Supervision (MONLOG01) |
| 999 · 998 | VLAN natif · parking (ports inutilisés éteints) |

## 🛡️ Mesures de sécurité (analyse DICAP : 13 risques)

| Critère | Risque → mesure |
|---------|-----------------|
| **Disponibilité** | Lien coupé → LACP + RSTP · Panne non vue → alertes Zabbix |
| **Intégrité** | Faux serveur DHCP → DHCP Snooping · DNS falsifié → DNSSEC · Switch modifié → SSH v2 + ACL |
| **Confidentialité** | Accès entre services → VLAN + refus par défaut · Rebond depuis la DMZ → DMZ isolée · Écoute → LDAPS, HTTPS |
| **Authentification** | Poste intrus → 802.1X + Port Security · Vol de compte → comptes nominatifs, verrouillage |
| **Preuve** | Chronologie fausse → NTP partout · Logs perdus → syslog TCP centralisé, 14 jours |

Couche 2 : Port Security (sticky), PortFast + BPDU Guard, DHCP Snooping, 802.1X (switch → NPS → groupe AD).
Identités : 60 comptes nominatifs, une OU et un groupe par service, GPO (verrouillage de session, pare-feu Windows), CA interne.

## 📡 Ma partie : la supervision (MONLOG01)

- **Métriques** : Zabbix 7.0 LTS supervise le pare-feu, les switches (SNMPv3 chiffré), le contrôleur de domaine, le serveur web et lui-même. Alertes : disque > 80 %, hôte injoignable, lien coupé.
- **Logs** : `rsyslog` centralisé en **TCP 514** (un message perdu est détecté, contrairement à l'UDP), un dossier par équipement, conservation 14 jours, lecture réservée à root et adm.
- **Heure** : NTP en cascade (Internet → pare-feu → contrôleur de domaine → reste du SI), tout en Europe/Paris pour comparer les logs.

### Incident corrélé (recette)

| Heure | Source | Événement |
|-------|--------|-----------|
| 14:07:19 | Log switch | BPDU reçu sur le port du serveur web : un switch y est branché |
| 14:07:19 | Log switch | BPDU Guard coupe le port 8 ms plus tard (err-disable) |
| ≈ 14:08 | Zabbix | Alerte « lien coupé », environ 1 min après |
| ≈ 14:11 | Zabbix | Alerte « agent du serveur web indisponible » |
| 14:18 | Log + Zabbix | Switch retiré, port réactivé, alertes résolues |

➡️ **Zabbix voit la conséquence, les logs prouvent la cause.** Une violation Port Security plus tôt n'avait déclenché aucune alerte : seuls les logs la prouvaient. D'où l'amélioration proposée : alerter aussi sur ces logs.

## ✅ Recette

16 tests : **12 OK**, 1 partiel, 3 à confirmer. Les écarts sont présentés tels quels, sans en masquer aucun.

## 💡 Limites et améliorations

- Le contrôleur de domaine a été supprimé par erreur pendant le projet : il faut des snapshots planifiés et un second DC.
- Une règle de pare-feu trop large pour le serveur de supervision est à restreindre.
- Bascule LACP lente → `lacp rate fast`.
- Passage de PEAP à EAP-TLS, et LAPS, une fois la PKI étendue aux postes.

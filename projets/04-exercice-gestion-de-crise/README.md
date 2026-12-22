# 04 · Exercice de gestion de crise : pilote de crise

**Contexte :** exercice de crise en équipe, Guardia Cybersecurity School, novembre 2026
**Entreprise fictive :** ASAP Entreprise, assureur (plus de 2 000 collaborateurs, 3 entités)
**Mon rôle :** **Pilote de crise**. J'ai préparé l'exercice, conduit la cellule, puis rédigé le PCA et le RETEX.

`Gestion de crise` `PCA` `RETEX` `DORA` `RGPD` `NIS 2` `Main courante`

---

## 🔥 Le scénario

**25 événements en 2 heures**, un toutes les 5 minutes, sur **6 fronts simultanés** :
attaque du SI avec demande de rançon, fuite de données, campagne de désinformation, manifestation puis alerte à la bombe au datacenter, perte de confiance des adhérents et des marchés, sextorsion visant le dirigeant.

| Phase | Temps | Ce qui se passe |
|-------|-------|-----------------|
| 1 · Déclenchement | T+0:00 → T+0:15 | Attaque du SI, activation de la cellule et du PCA, premiers appels |
| 2 · Escalade | T+0:20 → T+0:55 | Désinformation, manifestation, rançon, fuite de données |
| 3 · Pic de crise | T+1:00 → T+1:35 | Alerte à la bombe et évacuation, fuite interne, sextorsion, reportage TV |
| 4 · Sortie | T+1:40 → T+2:00 | Impact en bourse, échange avec l'ANSSI, rétablissement, démobilisation |

## 📄 Livrables

- **Fiches de poste** de la cellule (pilote, adjoint), fiche contacts, fiche prévention
- **Main courante** (chronologie horodatée, distinction fait / rumeur)
- **Plan de continuité d'activité (PCA)** :
  - 3 niveaux de déclenchement (vigilance, crise, crise majeure)
  - activités critiques avec **DMIA / PDMA** (RTO / RPO) et un mode dégradé pour chacune
  - sauvegarde **3-2-1** renforcée par une copie hors ligne et immuable (contre les rançongiciels)
- **RETEX** avec plan d'actions priorisé

## ⚖️ Obligations réglementaires

En tant qu'assureur, ASAP relève de **DORA**, qui prime sur NIS 2 pour les entités financières (*lex specialis*). L'autorité compétente pour l'incident TIC est l'**ACPR**.

| Obligation | Autorité | Délai |
|------------|----------|-------|
| DORA : notification initiale | ACPR | 4 h après classification « majeur » (max. 24 h) |
| DORA : rapport intermédiaire / final | ACPR | +72 h / +1 mois |
| RGPD : violation de données | CNIL | 72 h après connaissance |
| Signalement de l'attaque | ANSSI / CERT-FR | Dès que possible |
| Plaintes (rançon, sextorsion) | Police / Justice | Dès que possible |

## 🔍 RETEX : ce que j'en ai tiré

**Ce qui a fonctionné**
- Rôles définis à l'avance : chaque événement avait un responsable et une action attendue.
- Distinction **fait / rumeur** : 5 informations non confirmées traitées comme telles.
- Comptes à rebours réglementaires lancés automatiquement.
- Doctrine claire face au chantage : pas de paiement, conservation des preuves, plainte.
- Confidentialité de la sextorsion : traitée dans un cahier séparé à accès restreint.

**Ce qu'il faut améliorer** (constaté et assumé dans le RETEX)
- **Traçabilité** : aucune décision ni heure de notification consignée dans la main courante. Impossible de justifier la conduite de la crise devant un régulateur ou un juge.
- **Saturation** : la communication porte à elle seule 11 événements sur 25. Il faut des sous-cellules et un point de situation toutes les 30 min.
- **Lecture d'ensemble** : aucune hypothèse d'attaque coordonnée n'a été consignée.
- **Référentiel** : l'onglet des délais appliquait NIS 2 au lieu de DORA.

## 💡 Ce que j'en retiens

> L'enjeu n'est pas de faire plus, mais de **prouver ce qui a été fait** : décisions horodatées, notifications tracées, cadre réglementaire maîtrisé.

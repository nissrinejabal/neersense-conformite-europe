> **TL;DR** — EU compliance gap analysis of a fictitious ISO 27001-certified company (NIS2, GDPR, Cyber Resilience Act, eIDAS), with an AI-use policy, post-quantum readiness and a 5-action roadmap.

# Conformité européenne – NeerSense à la conquête de l'Europe

Étude de cas fictive · Nissrine Jabal · MSc 2 Management de la Cybersécurité (ECE Paris)

Ce projet analyse la conformité de **NeerSense**, une entreprise fictive de compteurs d'eau connectés (cloud NeerView, service managé NeerCare, boîtier NeerEdge), certifiée ISO 27001 et qui s'implante en Europe. Il répond à une question : *ce que le certificat ISO 27001 ne couvre pas — et nos 5 priorités*. Aucune donnée réelle n'est utilisée.

## Objectif

Montrer ce que le certificat ISO 27001 ne couvre pas face aux textes européens, et en tirer 5 priorités.

## Résultats en bref

- Le certificat ISO 27001 de NeerSense est une bonne base, mais il ne la rend pas conforme aux textes européens.
- Sept lignes sur huit de la déclaration d'applicabilité sont insuffisantes pour NIS2 ; seule l'exclusion de A.8.30 est justifiée.
- NeerEdge est un produit important de classe I au sens du CRA ; 5 constats sur 6 ne sont pas conformes.
- Seul Microsoft 365 Copilot remplit les trois conditions (contrat entreprise, SSO, pas d'entraînement sur nos données).
- DORA ne s'applique pas : il vise uniquement le secteur financier.

| Texte | Rôle de NeerSense | Autorité |
|---|---|---|
| NIS2 | Entité essentielle | ANSSI (établissement principal à Lyon, art. 26) |
| RGPD | Sous-traitant | CNIL |
| CRA | Fabricant (Inde) et importateur (Lyon) | Surveillance du marché, ENISA pour l'art. 14 |
| eIDAS | Créateur d'un cachet | Prestataire qualifié inscrit sur la liste de l'ANSSI |

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `rapport/Rapport — NeerSense à la conquête de lEurope.docx` | Rapport complet : synthèse, 6 missions, 5 priorités |
| [`rapport/Rapport_NeerSense_a_la_conquete_de_lEurope.md`](rapport/Rapport_NeerSense_a_la_conquete_de_lEurope.md) | Même rapport, lisible directement sur GitHub |
| `classeur/NeerSense.xlsx` | Classeur de travail : SoA ISO 27001 / NIS2, RGPD, CRA, eIDAS, IA, post-quantique, préparation CEO |
| `presentation/NeerSense_Presentation-finale.pptx` | Présentation finale (12 slides) |

## Démarche

1. **ISO 27001 et NIS2** : revue des 8 lignes de la SoA, écarts et références NIS2.
2. **RGPD et NIS2** : deux textes, deux protections ; qui notifie qui en cas de fuite de NeerView.
3. **Cyber Resilience Act** : rôles fabricant / importateur, classe du produit, 6 constats sur NeerEdge.
4. **eIDAS** : cachet électronique qualifié et horodatage qualifié pour les rapports mensuels.
5. **Gouvernance de l'IA** : outils autorisés, risques Shadow AI, politique IA en 5 règles.
6. **Post-quantique** : où agir maintenant, première étape l'inventaire cryptographique.

## Nos 5 priorités

| # | Action | Responsable | Échéance |
|---|---|---|---|
| 1 | S'enregistrer auprès de l'ANSSI et créer la procédure d'incident UE (24 h / 72 h / 1 mois) | Priya Raman (RSSI) | 1 mois |
| 2 | Publier une politique de divulgation, une SBOM et un processus de correction pour NeerEdge | Vikram Desai (CTO) | 3 mois |
| 3 | Appliquer la politique IA : bloquer DeepSeek, les comptes personnels et l'extension ; déployer Copilot | Priya Raman (RSSI) | 1 mois |
| 4 | Étendre le SMSI à NeerCare et à Lyon ; former le conseil d'administration | Neha Kulkarni (Conformité) | 6 mois |
| 5 | RGPD : tests de restauration, durées de conservation, clauses avec les clients | Karim Haddad (DPO) | 3 mois |

## Ce que ce projet montre

- La capacité à articuler ISO 27001 avec les textes européens (NIS2, RGPD, CRA, eIDAS, AI Act).
- La production de livrables de conseil : synthèse pour la direction, tableaux d'écarts, plan d'actions priorisé.
- Un regard sur les sujets émergents : gouvernance de l'IA et migration post-quantique.

## Ce que j'ai appris

- Une certification ISO 27001 ne suffit pas à couvrir NIS2, le CRA ou eIDAS : il faut une analyse d'écarts texte par texte.
- Traduire des exigences réglementaires en actions concrètes et priorisées pour une direction.
- Intégrer des sujets émergents (gouvernance de l'IA, cryptographie post-quantique) dans une feuille de route GRC.

## Références

- Directive (UE) 2022/2555 (NIS2) et règlement d'exécution 2024/2690
- Règlement (UE) 2016/679 (RGPD)
- Règlement (UE) 2024/2847 (Cyber Resilience Act)
- Règlement (UE) 910/2014 modifié (eIDAS / eIDAS 2)
- ISO/IEC 27001:2022

*Exigence → mesure → preuve : être conforme, c'est pouvoir le démontrer.*

---

**English summary:** EU compliance assessment of a fictitious smart water-metering company that is ISO 27001 certified: gap analysis against NIS2, GDPR, the Cyber Resilience Act and eIDAS, AI governance policy, post-quantum readiness, and a prioritised 5-action roadmap.

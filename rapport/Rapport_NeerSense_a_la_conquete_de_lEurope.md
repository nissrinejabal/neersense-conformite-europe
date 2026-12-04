# Rapport — NeerSense à la conquête de l'Europe

*Nissrine Jabal · MSc 2 Management de la cybersécurité (ECE)*

## Synthèse

Le certificat ISO 27001 de NeerSense est une bonne base, mais il ne la rend pas conforme aux textes européens. Une certification ISO 27001 démontre la conformité du SMSI à la norme dans un périmètre défini ; elle ne prouve pas automatiquement la conformité à NIS2. Quatre textes s'appliquent à NeerSense :

| Texte | Rôle de NeerSense | Pourquoi | Autorité |
| --- | --- | --- | --- |
| NIS2 | Entité essentielle | NeerView = cloud (annexe I, secteur 8), NeerCare = service managé (annexe I, secteur 9), 1 450 salariés (art. 3(1)(a)) | ANSSI (établissement principal à Lyon, art. 26) |
| RGPD | Sous-traitant | Données des compteurs des foyers, traitées pour les opérateurs d'eau (art. 28) | CNIL |
| CRA | Fabricant (Inde) et importateur (Lyon) | NeerEdge est un produit comportant des éléments numériques (art. 2(1), 3(1)) | Surveillance du marché, ENISA pour l'art. 14 |
| eIDAS | Créateur d'un cachet | Prouver l'origine, l'intégrité et la date des rapports mensuels | Prestataire qualifié inscrit sur la liste de l'ANSSI |

DORA ne s'applique pas : il vise uniquement le secteur financier.

## Mission 1 — ISO 27001 et NIS2

Sept lignes sur huit de la déclaration d'applicabilité sont insuffisantes pour NIS2 ; seule l'exclusion de A.8.30 est justifiée, car tout le code est écrit en interne.

| \# | Ligne de la SoA | Suffisant ? | Référence NIS2 | Action |
| --- | --- | --- | --- | --- |
| 1 | Clause 4.3 — Périmètre | Écart | Art. 2–3, annexes I–II | Qualifier les activités au regard de NIS2, puis étendre le périmètre à NeerCare, NeerEdge et Lyon |
| 2 | A.5.31 — Exigences légales | Écart | Art. 2, 21(2)(a) | Ajouter NIS2, RGPD et CRA au registre, avec responsables et veille réglementaire |
| 3 | A.5.5 — Autorités | Écart | Art. 23(1), 23(4) | Identifier l'ANSSI / le CERT-FR, désigner un contact, formaliser les canaux |
| 4 | A.5.24–A.5.26 — Incidents | Écart | Art. 23(4) | Notifier sous 24 h / 72 h et rapport final sous 1 mois |
| 5 | A.6.3 — Formation | Écart | Art. 20(2), 21(2)(g) | Former les membres du conseil et conserver les attestations |
| 6 | A.5.19–A.5.22 — Fournisseurs | Écart | Art. 21(2)(d), 21(3) | Réévaluations périodiques fondées sur le risque |
| 7 | A.8.8 — Vulnérabilités | Écart | Art. 21(2)(e) | Publier un contact security@ et une politique de divulgation coordonnée |
| 8 | A.8.30 — Développement externalisé | Oui | Art. 21(2)(d) | Garder l'exclusion ; couvrir le fabricant indien des boîtiers par A.5.19–A.5.21 |

**Ce qui diffère vraiment.** ISO est volontaire et l'entreprise choisit son périmètre ; NIS2 est une loi qui fixe le champ, des délais de notification (24 h, 72 h, 1 mois), la responsabilité juridique de la direction (art. 20), l'enregistrement auprès de l'autorité (art. 27) et des amendes d'au moins 10 M€ ou 2 % du chiffre d'affaires mondial (art. 34).

**Les 3 écarts les plus graves :** le périmètre (NeerCare et Lyon exclus), l'absence de notification à une autorité européenne, et un conseil d'administration ni formé ni responsable.

**En premier :** s'enregistrer auprès de l'ANSSI et créer la procédure d'incident européenne.

## Mission 2 — RGPD et NIS2

La protection des données de NeerSense n'est pas suffisante pour le RGPD : les quatre thèmes sont « à changer ». Le RGPD protège les personnes et leurs données ; NIS2 protège les systèmes et la continuité des services.

| Thème | RGPD | NIS2 | Action |
| --- | --- | --- | --- |
| Sécurité du traitement | Art. 32(1)(a)–(d) : chiffrement, restauration rapide, tests réguliers | Art. 21(2)(c), (f), (h), (i) | Tester les restaurations ; encadrer les accès depuis l'Inde (art. 28, 44–46) |
| Risques pour les personnes | Art. 24, 25, 32 ; AIPD si risque élevé (art. 35) | Art. 21(1), 21(2)(a) | Évaluer l'impact sur les personnes ; étudier la nécessité d'une AIPD |
| Minimisation et finalités | Art. 5(1)(b), (c), (e) ; base légale (art. 6) | Aucune règle équivalente | Réduire les durées ; politique de purge ; encadrer l'usage pour l'IA |
| Notification | Art. 33 : CNIL sous 72 h ; art. 34 : personnes si risque élevé | Art. 23(4) : 24 h / 72 h / 1 mois | Procédure UE : alerte immédiate au client, évaluation RGPD/NIS2 |

**Qui notifie qui en cas de fuite de NeerView.** NeerSense, sous-traitant, prévient l'opérateur sans retard injustifié (art. 33(2)). L'opérateur, responsable de traitement, notifie la CNIL sous 72 h et les foyers si le risque est élevé. En parallèle, NeerSense déclare l'incident à l'ANSSI au titre de NIS2.

## Mission 3 — Cyber Resilience Act

NeerEdge est un produit important de classe I : il assure le routage et le VPN (annexe III, classe I, points 5 et 12), sans pare-feu ni IDS/IPS.

- **Fabricant :** NeerSense Technologies Pvt Ltd (Inde), qui conçoit NeerEdge, le fait fabriquer et le commercialise sous sa marque (art. 3(13)).

- **Importateur :** NeerSense France SAS, qui vérifie l'évaluation de conformité, la documentation technique, le marquage CE, la déclaration UE et les notices avant de vendre (art. 3(17), 19).

- **Évaluation :** module A si des normes harmonisées sont appliquées intégralement ; sinon modules B+C ou H avec un organisme notifié (art. 32(2), annexe VIII).

- **Dates :** depuis le 11/09/2026, signalement des vulnérabilités exploitées et des incidents graves (art. 14) ; dès le 11/12/2027, exigences de sécurité, conformité, documentation et marquage CE.

| Constat | Exigence | Conforme ? | Responsable |
| --- | --- | --- | --- |
| F1 — Analyse de risques en notes | Art. 13(2)–(4), annexe VII | Non | Vikram Desai, avec Priya Raman |
| F2 — Firmware signé, mises à jour sûres | Annexe I, partie I 2(c), 2(e) ; partie II 7 | Oui | Vikram Desai |
| F3 — Pas de SBOM | Annexe I, partie II 1 | Non | Vikram Desai |
| F4 — Pas de contact public | Annexe I, partie II 5–6 ; art. 13(17) | Non | Vikram Desai, avec Priya Raman |
| F5 — Correction informelle | Annexe I, partie II 2, 3, 8 | Non | Vikram Desai, avec Priya Raman |
| F6 — Pas de documentation technique | Art. 31, annexe VII ; art. 19(2) | Non | Vikram Desai et Claire Martin |

**Prouver la conformité.** Le CRA ne délivre pas de certificat comme ISO 27001 : le fabricant établit une déclaration UE de conformité et appose le marquage CE (art. 28, 30). La documentation technique et la déclaration sont conservées au moins 10 ans ou pendant la période de support si elle est plus longue (art. 13(13)).

**Urgent :** le contact de divulgation (F4) et le processus de correction (F5), car l'art. 14 s'applique déjà.

## Mission 4 — eIDAS

Les rapports mensuels doivent porter un cachet électronique qualifié au nom de NeerSense France SAS et un horodatage électronique qualifié.

- **Cachet, pas signature :** le rapport est produit automatiquement par une personne morale ; il faut prouver l'origine et l'intégrité, pas le consentement d'une personne (eIDAS art. 3(24)–(25), 35).

- **NeerSense France SAS :** c'est elle qui signe les contrats avec les clients français.

- **Horodatage :** les clients veulent prouver que le rapport existait sous cette forme à une date précise (art. 41(2), 42).

- **Version qualifiée :** présomption d'intégrité et d'origine ; un cachet simple n'est pas refusé comme preuve (art. 35(1)), mais c'est à NeerSense de prouver qu'il est fiable. Avec la version qualifiée, la charge de la preuve s'inverse.

| Besoin | Prestataire | Service dans la liste | Statut | Depuis |
| --- | --- | --- | --- | --- |
| Cachet qualifié | Certigna | Certigna Document Signing Legal Person EU CA | Accordé | 24/11/2025 |
| Horodatage qualifié | Certigna | Certigna TSA - UH24 - 1.2.250.1.177.2.9.1 | Accordé | 12/05/2026 |

NeerSense doit choisir la politique QCP-l-qscd pour obtenir un cachet électronique qualifié. Source : EU Trust List Browser, liste de confiance française publiée par l'ANSSI (version du 16/10/2026).

## Mission 5 — Gouvernance de l'IA

Seul Microsoft 365 Copilot remplit les trois conditions (contrat entreprise, SSO, pas d'entraînement sur nos données) ; il peut recevoir jusqu'aux données confidentielles client, mais jamais de secrets.

| Outil | Autorisé ? | Pourquoi |
| --- | --- | --- |
| Microsoft 365 Copilot | Oui | Contrat entreprise, SSO, pas d'entraînement sur nos données |
| GitHub Copilot Business | Avec conditions | Contrat et SSO ; absence d'entraînement à confirmer ; jamais de secrets, surtout la clé de signature du firmware |
| ChatGPT (personnel) | Non | Pas de contrat, pas de SSO, entraînement activé par défaut |
| DeepSeek | Non | Aucun contrat, données stockées en Chine : transfert hors UE sans garanties (RGPD, chapitre V) |
| Gemini (personnel) | Non | Pas de contrat entreprise ni de SSO |
| Extension de prise de notes | Non | Enregistre des réunions avec des clients sans les informer (RGPD art. 6 et 13) |

**Risques Shadow AI les plus graves :** la configuration SCADA d'un client collée dans DeepSeek donne à un attaquant la carte d'une infrastructure d'eau ; la clé d'API dans ChatGPT est un chemin direct de compromission du cloud et doit être changée immédiatement.

**Politique IA :**

1.  Accès : uniquement des comptes de l'entreprise avec SSO et MFA, retirés au départ.

2.  Outils : liste approuvée ; tout nouvel outil passe une revue du RSSI (contrat, entraînement, localisation, SSO, journaux) et entre au registre IA ; le reste est bloqué.

3.  Données : public et interne dans les outils approuvés ; confidentiel et personnel seulement dans Microsoft 365 Copilot avec l'accord du RSSI et du DPO ; jamais de secrets ; DLP sur le copier-coller.

4.  Formation : obligatoire pour tous, avec des exemples réels, une fiche par outil et un rappel annuel (AI Act art. 4).

5.  Validation humaine : toute réponse est relue avant usage ; aucune décision sur une personne par l'IA seule (RGPD art. 22) ; journaux conservés.

## Mission 6 — Post-quantique

NeerSense doit agir maintenant sur le firmware NeerEdge et sur sa politique de cryptographie, car ses boîtiers restent 10 à 15 ans chez les clients.

| Texte | Ce que cela change | Agir quand ? |
| --- | --- | --- |
| Règlement NIS2 2024/2690 | Politique de cryptographie à l'état de l'art, déjà applicable au cloud et aux MSP | Maintenant |
| Cyber Resilience Act | Chiffrement à l'état de l'art ; firmware capable de changer d'algorithme | Maintenant |
| RGPD art. 32 | Chiffrement « compte tenu de l'état des connaissances » | Maintenant |
| Feuille de route UE | Démarrer fin 2026 ; cas à haut risque migrés d'ici 2030 | Maintenant |
| eIDAS 2 | Migration faite par le prestataire qualifié ; exiger sa feuille de route | Plus tard |
| Qualification ANSSI | Post-quantique hybride attendu à partir de 2027 (annoncé) | Plus tard |
| NIS2 — loi française | Pas encore adoptée | Plus tard |
| DORA | Secteur financier seulement | Non concerné |
| Feuille de route de l'État | Vise les administrations | Non concerné |

Première étape : l'inventaire cryptographique (TLS NeerView, VPN NeerCare, signature du firmware, cachet des rapports).

## Nos 5 priorités

| \# | Action | Responsable | Échéance |
| --- | --- | --- | --- |
| 1 | S'enregistrer auprès de l'ANSSI et créer la procédure d'incident UE (24 h / 72 h / 1 mois) | Priya Raman (RSSI) | 1 mois |
| 2 | Publier une politique de divulgation, une SBOM et un processus de correction pour NeerEdge | Vikram Desai (CTO) | 3 mois |
| 3 | Appliquer la politique IA : bloquer DeepSeek, les comptes personnels et l'extension ; déployer Copilot | Priya Raman (RSSI) | 1 mois |
| 4 | Étendre le SMSI à NeerCare et à Lyon ; former le conseil d'administration | Neha Kulkarni (Conformité) | 6 mois |
| 5 | RGPD : tests de restauration, durées de conservation, clauses avec les clients | Karim Haddad (DPO) | 3 mois |

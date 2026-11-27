# Charia — l'idée du projet enregistrée en entier

**28 novembre 2026 — document de cadrage.** Ce fichier enregistre, en un seul endroit, ce que les documents J1–J8 établissent sur le projet ETHIGONE du point de vue charia, ce qui reste HYPOTHÈSE, et ce qui bloque. Il ne remplace aucun document : il les relie. Il n'est **ni un avis juridique, ni une fatwa, ni une certification** (cf. `CONTRATS_ET_QUESTIONS_J5.md`, tête de document). Vocabulaire : DÉCIDÉ / CONFIRMÉ / HYPOTHÈSE / PROPOSITION / RISQUE / À VÉRIFIER / REJETÉ.

## 1. L'idée du projet, côté charia

ETHIGONE veut permettre à des particuliers éligibles — notamment détenteurs de stablecoins — de participer au financement d'**opérations commerciales réelles** d'entreprises ciblées, avec un partage du **bénéfice** et l'absence de tout intérêt. Le modèle 3 (entreprises et opérations ciblées) est DÉCIDÉ le 11 novembre 2026 (`sprint.json` → `decision_modele`). Le versement réel autorisé par la démonstration reste **zéro** et `financial_execution_authorized: false`.

## 2. Principes charia engagés

- **DÉCIDÉ** : la conformité charia est non négociable (`README.md` du dossier, § portée). Aucun contrat, ratio, stablecoin ou montage n'est certifié par ces documents.
- **HYPOTHÈSE** : le partage simulé 60 % du bénéfice aux investisseurs / 40 % opérateur, arrondis à l'opérateur, sans valeur contractuelle (`MODELE_CALCULS_J4.md`, § partage). Le prorata de pertes suppose des apports **réellement versés** (`CONTRATS_ET_QUESTIONS_J5.md`, C01 et « Corrections de lecture du modèle J4 »).
- **HYPOTHÈSE issu de J4** : à ticket 500 EUR, ETHIGONE perd 1 132,50 / 1 121,25 / 1 740 EUR après coûts complets sur les trois lots ; à 2 500 EUR sur O2 : +633,75 EUR ; sous stress combiné : −335 EUR. Tous montants HYPOTHÈSES.
- **À VÉRIFIER (Q05)** : quelles tâches opérateur/ETHIGONE sont distinctes du travail déjà rémunéré par la part de profit — les standards cités (BNM Mudarabah, §§16.21–22) distinguent travail inhérent et service distinct. Toute rémunération nouvelle exige recalcul, information et revue (`CONTRATS_ET_QUESTIONS_J5.md`, même section).
- **REJETÉ** : les prêts à intérêts — Lendahand est rejeté en l'état, sans adaptation charia présumée (`J3_ACCES_INVESTISSEURS.md`, § Lendahand).
- **À VÉRIFIER** : aucune garantie de capital ou rendement du gestionnaire déguisée en sûreté ; aucun tier indépendant artificiel (Q08). Aucune rémunération du seul temps écoulé sur une dette (Q10).

## 3. Les trois branches contractuelles et leur angle charia

Cette section enregistre l'idée telle que `CONTRATS_ET_QUESTIONS_J5.md` la pose : **les droits et la chaîne entière priment sur le nom du produit**.

- **C01 — participation à une opération commerciale** : droits contractuels sur capital et bénéfice réel ; propriété directe des biens à établir séparément ; faute instruite séparément de la perte commerciale (Q04). Le partage J4 n'est transférable qu'avec de vrais apports.
- **C02 — acquisition puis vente à prix différé** : le vendeur financeur doit acquérir et posséder réellement le bien avant de revendre ; il supporte le risque pendant la détention ; pas de majoration automatique pour retard (Q07, Q10). Biens à fabriquer : qualification distincte à étudier. Le modèle 60/40 **ne décrit pas ce contrat**.
- **C03 — actions directes de l'entreprise ciblée** : l'investisseur possède des actions, pas des biens ; dividende seulement selon résultats distribuables ; aucune sortie à date ou prix promis (Q09, Q11). Le standard BNM Mudarabah **ne certifie pas** et exclut actions, sukuk et placements collectifs de son périmètre : ne pas le transposer à Lita.

## 4. Les 20 questions J5

Toutes restent **À VÉRIFIER**, sans réponse professionnelle reçue ; le détail, les pièces à préparer et les critères d'arrêt par étape sont dans `CONTRATS_ET_QUESTIONS_J5.md` (Q01–Q20). Les plus sensibles côté charia :

- **Q03** : quels apports réellement encaissés et quelle définition du résultat autorisent le partage envisagé.
- **Q04** : distinguer perte commerciale, défaut client et faute ou dépassement de mandat.
- **Q05** : frais et travail — éviter la double rémunération injustifiée.
- **Q07** : pour C02, prix différé — tout nouveau calcul si les frais changent.
- **Q09** : que peut céder le participant quand le lot devient créances ou cash ; aucune sortie au pair promise sans droit validé.
- **Q10** : retard et insolvabilité — coûts réels compatibles droit local et charia.
- **Q11** : pour C03, ratios, dettes, trésorerie et préférences de titres selon une méthode explicitée.
- **Q12** : stablecoin et change — jeton exact, réserve, droit au rachat, revenu éventuel, moment de la possession au change, source des fonds.

## 5. Chaîne stablecoin

Ce qui est enregistré (`J3_ACCES_INVESTISSEURS.md`, Q12, Q17, Q20) :

- **HYPOTHÈSE** : aucune voie native en stablecoin établie pour V01/V02 ; la conversion préalable en EUR reste une hypothèse, avec frais de conversion perdus pour l'investisseur en cas de sous-collecte (`MODELE_CALCULS_J4.md`, § conversion).
- **À VÉRIFIER** : percevoir la « licéité » d'un jeton d'un texte réglementaire (MiCA) ou d'un ancien avis HAQQ est un motif d'arrêt d'étape explicite ; les avis charia historiques n'excluent pas suffisamment les nouveaux contrats pour certifier la chaîne actuelle (`J3_ACCES_INVESTISSEURS.md`, § Centrifuge/HAQQ).
- **RISQUE** : remboursement en jetons non couverts, EUR indisponibles, registre ou conservation omnibus non opposables en cas de gel ou faillite d'un acteur (Q20).

## 6. Secteurs, niches et screening

- **HYPOTHÈSE documentaire (non consultée professionnellement)** : les trois niches explorées (filtration non critique, emballages industriels simples, PC professionnels reconditionnés) relèvent d'activités de commerce licite ; les points charia y sont donc d'instrument et de chaîne, pas de secteur. Pour le PC reconditionné, vérifier selon le contenu et services qu'il embarque (logiciels, services en ligne) avant conclusion.
- **PROPOSITION (J6)** : N02 emballages B2B en réassort priorité d'enquête, N01 repli, N03 réserve. **Aucune niche adoptée** (`decision-j6.json`, `sprint.json`) ; les 17 entreprises J2 ne sont pas réputées demandeurs, revendeurs ou partenaires ; aucun avis sur leur conformité propre.

## 7. Ce qui manque pour une validation charia

Toutes les entrées sont **PROPOSITION / À VÉRIFIER** — aucun contact ni devis n'a été envoyé :

1. identifier le certificateur/avis à solliciter et la méthode de screening explicitée pour C01 suivant la forme réelle du contrat (Q01, Q11) ;
2. rédiger le schéma des parties (qui finance, achète, vend, gère, distribue) et l'avis comparant C01/C02/C03 par pays et compétence ;
3. obtenir l'avis spécifique sur le jeton stablecoin choisi (Q12) et sur le prestataire crypto (Q17) ;
4. mener les avis juridique, fiscal et comptable **dans le même dossier** que l'avis charia (Q13–Q19), car un avis seul expire vite.

**Critère d'arrêt déjà acté** (`METHODE_VALIDATION.md`) : incompatibilité charia ou juridique sans solution trouvée = arrêt, pas de contournement.

## 8. Règle de mise à jour de ce document

Toute modification du montant, du ticket, des frais, du contrat, de la TVA ou du flux déclenche un **nouveau calcul, une nouvelle information et une nouvelle revue charia** (`CONTRATS_ET_QUESTIONS_J5.md`, § corrections). Ce document est réécrit à cette occasion, jamais de force sur une base distante inconnue.

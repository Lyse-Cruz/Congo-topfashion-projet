# CongoTopFashion — Base de données

Documentation du fichier **`CongoTopFashion_Base_Donnees.xlsx`** : une base de données relationnelle simulant l'activité d'une enseigne de mode multi-boutiques en République Démocratique du Congo, sur la période **2021–2025**.

## Vue d'ensemble

- **24 feuilles** : 19 tables de données + 1 dictionnaire de données + 1 schéma relationnel + 2 feuilles de KPI pré-calculés + 1 feuille de paramètres
- **Devise** : USD
- **Réseau** : 11 boutiques physiques
- **Portefeuille** : 2 000 clients, 700 produits (11 catégories, 44 sous-catégories, 44 marques), 120 employés, 60 fournisseurs
- **Activité** : 15 000 commandes / 45 000 lignes de commande sur 5 ans

### Chiffres clés (feuille `KPI_Global`)

| Indicateur | Valeur |
|---|---|
| CA total 2021–2025 | 2 385 826 $ |
| Bénéfice total 2021–2025 | 686 050 $ |
| Nombre total de clients | 2 000 |
| Clients VIP (segment "Champions") | 341 |
| Nombre total de commandes | 15 000 |
| Nombre total de produits | 700 |
| Boutiques physiques | 11 |
| Panier moyen global | 169,58 $ |
| Taux de retour global | 13,33 % |
| Taux d'annulation global | 6,21 % |
| Marge nette moyenne | 33,45 % |
| Délai de livraison moyen | 2,3 jours |
| Taux de retard de livraison | 7,95 % |

### Évolution annuelle (feuille `KPI_Annuel`)

| Année | CA réalisé | Bénéfice | Marge nette | Commandes | Panier moyen | Clients actifs | Taux de retour |
|---|---|---|---|---|---|---|---|
| 2021 | 228 634 $ | 67 165 $ | 34,1 % | 1 678 | 136,25 $ | 267 | 14,1 % |
| 2022 | 346 304 $ | 100 716 $ | 33,7 % | 2 261 | 153,16 $ | 537 | 14,9 % |
| 2023 | 492 486 $ | 140 609 $ | 33,1 % | 2 828 | 174,15 $ | 841 | 12,7 % |
| 2024 | 609 231 $ | 174 464 $ | 33,2 % | 3 382 | 180,14 $ | 1 109 | 10,9 % |
| 2025 | 709 171 $ | 203 096 $ | 33,2 % | 3 920 | 180,91 $ | 1 414 | 14,7 % |

## Liste des tables et volumétrie

| Table | Lignes de données | Rôle |
|---|---|---|
| `Clients` | 2 000 | Fiche client (démographie, RFM, CLV, segment) |
| `Produits` | 700 | Catalogue produit (prix, coût, marge, stock) |
| `Catégories` | 11 | Référentiel des catégories produit |
| `Sous_Catégories` | 44 | Référentiel des sous-catégories produit |
| `Marques` | 44 | Référentiel des marques |
| `Fournisseurs` | 60 | Fournisseurs (pays, fiabilité, délais) |
| `Employés` | 120 | Personnel (poste, boutique, salaire) |
| `Boutiques` | 11 | Points de vente (ville, surface, objectif CA) |
| `Commandes` | 15 000 | Commandes (en-tête : montants, marge, canal, statut) |
| `Détails_Commandes` | 45 000 | Lignes de commande (produit, quantité, prix, remise) |
| `Paiements` | 15 000 | Paiements liés aux commandes |
| `Livraisons` | 15 000 | Livraisons (délais, retards, satisfaction) |
| `Retours` | 2 000 | Retours produits (motif, remboursement) |
| `Stocks` | 6 000 | Stock par produit / boutique |
| `Inventaires` | 500 | Inventaires physiques (écarts) |
| `Promotions` | 600 | Promotions (taux de remise, période, canal) |
| `Campagnes_Marketing` | 300 | Campagnes marketing (budget, ROI, ROAS) |
| `Objectifs_Commerciaux` | 500 | Objectifs commerciaux vs réalisé |
| `Achats_Fournisseurs` | 2 500 | Commandes passées aux fournisseurs |
| `Paramètres` | 23 | Paramètres généraux du modèle |
| `Dictionnaire_Données` | 271 | Description de chaque colonne de chaque table |
| `Relations` | 28 | Clés étrangères entre tables |
| `KPI_Annuel` | 5 | KPI agrégés par année |
| `KPI_Global` | 13 | KPI agrégés globaux |

## Modèle relationnel (feuille `Relations`)

`Commandes` et `Détails_Commandes` forment le cœur du modèle (table de faits) :

```
Clients ──< Commandes >── Boutiques
              │  └──< Employés (vendeur)
              │  └──< Promotions
              │
              └──< Détails_Commandes >── Produits ──< Marques
                                                   └── Fournisseurs
Commandes ──1:1── Paiements
Commandes ──1:1── Livraisons
Commandes ──< Retours >── Détails_Commandes / Produits / Clients / Boutiques
Produits ──< Stocks / Inventaires >── Boutiques
Fournisseurs ──< Achats_Fournisseurs >── Produits / Boutiques
Boutiques ──1:1── Employés (responsable)
Objectifs_Commerciaux ──> Boutiques ou Employés
```

Toutes les clés étrangères détaillées se trouvent dans l'onglet `Relations` du classeur (colonnes : `Table_Source`, `Colonne_Source`, `Table_Cible`, `Colonne_Cible`, `Cardinalité`).

## Dictionnaire de données par table

> Description complète disponible dans l'onglet `Dictionnaire_Données` (271 colonnes documentées). Résumé des champs par table ci-dessous.

### Clients
Identité et démographie (`Nom`, `Prénom`, `Sexe`, `Date_Naissance`, `Âge`, `Tranche_Age`), coordonnées (`Téléphone`, `Email`, `Ville`, `Province`, `Commune`, `Quartier`), profil socio-pro (`Profession`, `Entreprise`, `Secteur_Activité`, `Revenu_Mensuel_USD`, `Catégorie_SocioProfessionnelle`), acquisition (`Date_Inscription`, `Canal_Acquisition`, `Origine_Client`, `Segment_Client`), et **analyse RFM déjà calculée** : `Récence`, `Fréquence`, `Valeur`, `Nombre_Commandes`, `Montant_Total_Acheté`, `Dernier_Achat`, `Panier_Moyen`, `Segment_RFM`, `Score_Fidélité`, `CLV`, `Statut`, `Client_VIP`.

### Produits
Identification (`ID_Produit`, `SKU`, `Code_Barre`, `Nom_Produit`, `Description`), classification (`ID_Marque`/`Marque`, `Catégorie`, `Sous_Catégorie`, `Collection`, `Saison`, `Genre`, `Couleur`, `Taille`, `Matière`, `Pays_Origine`), fournisseur (`ID_Fournisseur`), pricing (`Coût_Achat`, `Prix_Vente`, `TVA_Taux`, `Marge`, `Marge_%`), logistique (`Poids_kg`, `Dimensions_cm`), cycle de vie (`Date_Ajout`, `Date_Fin`, `Statut`), indicateurs (`Produit_Premium`, `Produit_Tendance`, `Popularité`, `Rotation_Stock`), stock (`Stock_Minimum`, `Stock_Maximum`, `Stock_Actuel`), `Photo`.

### Marques / Catégories / Sous_Catégories
Référentiels : `Nom_Marque`, `Positionnement`, `Categories_Scope` (Marques) ; hiérarchie catégorie → sous-catégorie pour le catalogue.

### Fournisseurs
`Nom_Fournisseur`, `Pays`, `Ville`, `Type_Fournisseur`, `Contact_Referent`, `Téléphone`, `Email`, `Délai_Livraison_Moyen_Jours`, `Score_Fiabilité`, `Devise_Paiement`, `Statut`, `Date_Partenariat`.

### Employés
`Nom`, `Prénom`, `Sexe`, `Poste`, `ID_Boutique`, `Ville_Affectation`, `Date_Embauche`, `Salaire_Base_USD`, `Type_Contrat`, `Statut`, `Email_Professionnel`, `Téléphone`.

### Boutiques
`Nom_Boutique`, `Type_Boutique`, `Ville`, `Province`, `Commune`, `Adresse`, `Surface_m2`, `Date_Ouverture`, `Nb_Employés_Cible`, `Objectif_CA_Mensuel`, `Statut`, `ID_Responsable`.

### Commandes
En-tête de commande : `Date_Commande`, `Heure_Commande`, `ID_Client`, `ID_Employé_Vendeur`, `ID_Boutique`, `Canal_Vente`, `Mode_Paiement`, `ID_Promotion`, `Statut_Commande`, `Nb_Articles`, montants (`Montant_Brut`, `Montant_Net_TTC`, `Montant_HT`, `TVA_Totale`, `Coût_Total`, `Bénéfice`, `Remise_Totale`, `Marge_%`, `Bénéfice_Réalisé`, `CA_Réalisé`), et dimensions temporelles déjà dérivées (`Année`, `Trimestre`, `Mois`, `Nom_Mois`, `Semaine`, `Jour`, `Jour_Semaine`, `Week_End`, `Période_Journée`).

### Détails_Commandes
Ligne de commande : `ID_Commande`, `ID_Produit`, `Quantité`, `Catégorie`, `Prix_Unitaire`, `Coût_Unitaire`, `TVA_Taux`, `Remise_%`, montants de ligne (`Montant_Ligne_TTC`, `Montant_Ligne_HT`, `TVA_Ligne`, `Coût_Ligne`, `Bénéfice_Ligne`, `Montant_Brut_Ligne`).

### Paiements
`ID_Commande`, `ID_Client`, `Date_Paiement`, `Mode_Paiement`, `Montant_Commande`, `Montant_Payé`, `Statut_Paiement`, `Référence_Transaction`.

### Livraisons
`ID_Commande`, `Mode_Livraison`, `Ville_Livraison`, `Transporteur`, `Date_Expédition`, `Date_Livraison_Prévue`, `Date_Livraison_Réelle`, `Délai_Livraison_Jours`, `Retard_Livraison`, `Statut_Livraison`, `Coût_Logistique`, `Satisfaction_Client`.

### Retours
`ID_Commande`, `ID_Détail`, `ID_Produit`, `ID_Client`, `ID_Boutique`, `Date_Retour`, `Motif_Retour`, `Quantité_Retournée`, `Statut_Retour`, `Montant_Remboursé`, `Réintégration_Stock`.

### Stocks
`ID_Produit`, `ID_Boutique`, `Stock_Initial`, `Total_Vendu`, `Total_Acheté`, `Total_Retourné`, `Stock_Actuel`, `Stock_Minimum`, `Stock_Maximum`, `Valeur_Stock_USD`, `Statut_Stock`, `Date_Dernière_MàJ`.

### Inventaires
`ID_Boutique`, `ID_Produit`, `Date_Inventaire`, `Stock_Théorique`, `Stock_Compté`, `Écart`, `Valeur_Écart_USD`, `ID_Responsable`, `Commentaire`.

### Promotions
`Nom_Promotion`, `Type_Promotion`, `Année`, `Catégorie_Ciblée`, `ID_Boutique_Ciblée`, `Canal_Ciblé`, `Date_Début`, `Date_Fin`, `Taux_Remise_%`, `Code_Promo`, `Statut`.

### Campagnes_Marketing
`Nom_Campagne`, `Canal`, `Objectif`, `Public_Cible`, `Date_Début`, `Date_Fin`, `Année`, `Budget_USD`, `Impressions`, `Clics`, `Conversions`, `Taux_Clic_%`, `Taux_Conversion_%`, `CA_Généré_USD`, `ROI`, `ROAS`, `Statut`.

### Objectifs_Commerciaux
`Type_Cible` (Boutique/Employé), `ID_Cible`, `Année`, `Trimestre`, `Objectif_Montant_USD`, `Réalisé_Montant_USD`, `Taux_Réalisation`, `Statut`, `Prime_USD`.

### Achats_Fournisseurs
`ID_Fournisseur`, `ID_Produit`, `ID_Boutique`, `Date_Commande_Fournisseur`, `Date_Livraison_Prévue`, `Date_Livraison_Réelle`, `Quantité`, `Coût_Unitaire`, `Montant_Total`, `Statut`, `Retard_Jours`.

## Points d'attention pour l'analyse

- **Dates stockées en numéros de série Excel** (ex. `45759` = une date) dans la plupart des colonnes `Date_*` : à convertir avant tout calcul de délai ou de série temporelle.
- **Valeurs manquantes attendues et normales** : ex. `Entreprise` vide pour les clients salariés (non entrepreneurs) dans `Clients`.
- **Champs déjà pré-calculés** à réutiliser plutôt que recalculer : RFM et CLV dans `Clients`, dimensions temporelles dans `Commandes`, marge dans `Produits`/`Commandes`/`Détails_Commandes`.
- **Intégrité référentielle** entre les 19 tables à vérifier avant toute jointure (clés étrangères listées dans `Relations`).
- **Devise unique (USD)** sur toutes les tables monétaires — pas de conversion de change nécessaire.

---
*Document généré à partir de l'audit du fichier `CongoTopFashion_Base_Donnees.xlsx` (feuilles `Dictionnaire_Données`, `Relations`, `KPI_Global`, `KPI_Annuel`).*

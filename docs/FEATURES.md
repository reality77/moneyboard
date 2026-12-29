# Moneyboard — Fonctionnalités principales

Moneyboard est une application de gestion de finances personnelles permettant de suivre ses comptes bancaires, ses transactions et d'analyser ses dépenses.

## Architecture

| Couche | Technologie | Description |
|--------|------------|-------------|
| **Frontend** | Vue.js + TypeScript | SPA (Single Page Application) dans `src/webapp` |
| **Backend API** | ASP.NET Core (C#) | API REST dans `src/webapi/api` |
| **Business Logic** | C# | Moteurs d'import et de détection dans `src/webapi/business` |
| **Data Access** | Entity Framework Core + PostgreSQL | Couche DAL dans `src/webapi/dal` |
| **Shared DTOs** | C# | Objets de transfert partagés dans `src/common/dto` |

---

## 1. Gestion des comptes bancaires

- **Création de comptes** avec nom, devise (EUR) et solde initial
- **Liste de tous les comptes** avec affichage du solde courant
- **Détail d'un compte** avec solde initial et solde actuel
- **Recalcul automatique du solde** : `Solde = Solde initial + Σ(montants des transactions)`
- **Statistiques mensuelles par compte** : répartition revenus / dépenses sur 12 mois glissants

**Endpoints API :** `GET/POST /accounts`, `GET /accounts/{id}`, `GET /accounts/{id}/monthlystatistics`

---

## 2. Gestion des transactions

- **Consultation paginée** des transactions par compte (25 par page par défaut)
- **Solde courant glissant** affiché sur chaque ligne de transaction
- **Types de transactions** :
  | Type | Valeur | Description |
  |------|--------|-------------|
  | `Unknown` | 0 | Non défini |
  | `Payment` | 1 | Paiement (carte bancaire) |
  | `Transfer` | 2 | Virement bancaire |
  | `Withdrawal` | 3 | Retrait d'espèces |
  | `Debit` | 4 | Prélèvement bancaire |

- **Champs d'une transaction** : date, date utilisateur, montant, libellé, commentaire, catégorie, tiers (payee), compte associé
- **Traçabilité d'import** : conservation du libellé original et du hash d'import

**Endpoints API :** `GET /Transactions?accountId`, `GET /Transactions/{id}`, `POST /Transactions`, `GET /transactions_view/account/{accountId}`

---

## 3. Gestion des catégories

- **Création de catégories** avec validation d'unicité (insensible à la casse)
- **Liste de toutes les catégories**
- **Suppression de catégories**
- **Statistiques mensuelles par catégorie** : évolution des montants groupés par catégorie et par mois
- **Statistiques globales** : vue de toutes les catégories sur une période

**Endpoints API :** `GET/POST /categories`, `GET/DELETE /categories/{id}`, `GET /categories/monthlystatistics`, `GET /categories/{categoryId}/monthlystatistics`

---

## 4. Gestion des tiers (Payees)

- **Création de tiers** (bénéficiaires / émetteurs) avec validation d'unicité
- **Liste de tous les tiers**
- **Suppression de tiers**
- **Statistiques mensuelles par tiers** : évolution des montants pour un tiers donné

**Endpoints API :** `GET/POST /payees`, `GET/DELETE /payees/{id}`, `GET /payees/monthlystatisticsbypayee`

---

## 5. Import de transactions

### Formats supportés
| Format | Statut | Détection de doublons |
|--------|--------|----------------------|
| **QIF** | ✅ Fonctionnel | Hash SHA1 (date + libellé + montant + memo + numéro) |
| **OFX** | 🚧 Non implémenté | — |

### Processus d'import en 3 étapes

#### Étape 1 — Préparation (`POST /import/prepare`)
- Upload du fichier QIF/OFX
- Parsing du fichier et extraction des transactions brutes
- **Détection des doublons** via hash SHA1 comparé aux transactions existantes
- **Détection automatique** par moteur de regex (voir section 6)

#### Étape 2 — Validation (`interface web`)
- Revue des transactions détectées dans l'interface
- Création à la volée de tiers et catégories manquants
- Sélection des transactions à importer (tout sélectionner / rien sélectionner)
- **Enregistrement de règles de correspondance** pour les prochains imports

#### Étape 3 — Import (`POST /import/uploadtoaccount`)
- Persistance en base des transactions sélectionnées (transaction DB atomique)
- **Recalcul automatique du solde** du compte
- Conservation du hash d'import pour éviter les doublons futurs

**Endpoints API :** `POST /import/prepare`, `POST /import/uploadtoaccount`, `POST /import/registerpayeerule`

---

## 6. Moteur de détection automatique

Le moteur d'import utilise des **expressions régulières configurables** pour analyser automatiquement les libellés de transactions bancaires.

### Règles pré-configurées (seedées en base)

| Regex | Type détecté | Champs extraits |
|-------|-------------|-----------------|
| `^VIR (?'mode'(.*?)) (?'payee'(.*))$` | Virement | mode, payee |
| `^PAIEMENT (?'mode'(.*?)) (?'user_date_FR'(.*?)) ((?'comment'(.*?)) \|)(?'payee'(.*))$` | Paiement | mode, date utilisateur, commentaire, payee |
| `^RETRAIT (?'mode'(.*?)) (?'user_date_FR'(.*?)) (?'comment'(.*))$` | Retrait | mode, date utilisateur, commentaire |
| `^PRLV (?'mode'(.*?)) (?'payee'(.*))$` | Prélèvement | mode, payee |

### Groupes nommés supportés
| Groupe | Description |
|--------|-------------|
| `payee` | Nom du tiers détecté |
| `mode` | Mode de paiement (CB, VIR, etc.) |
| `comment` | Commentaire extrait |
| `user_date_FR` | Date au format français (ddMMyyyy) |
| `user_date_EN` | Date au format anglais (MMddyyyy) |

### Règles de correspondance tiers/catégories
- Association **regex + libellé importé → tiers + catégorie + libellé de transaction**
- Enregistrées via `POST /import/registerpayeerule`
- Réutilisées automatiquement lors des prochains imports

---

## 7. Statistiques et reporting

| Statistique | Endpoint | Description |
|-------------|----------|-------------|
| **Revenus/Dépenses mensuelles** | `GET /accounts/{id}/monthlystatistics` | Deux séries (revenus +, dépenses -) sur 12 mois |
| **Par catégorie** | `GET /categories/{id}/monthlystatistics` | Une série par catégorie, groupée par mois |
| **Par tiers** | `GET /payees/monthlystatisticsbypayee` | Évolution mensuelle des montants pour un tiers |

Toutes les statistiques acceptent des paramètres optionnels `dateStart` et `dateEnd` (12 mois glissants par défaut).

---

## 8. Interface utilisateur (Vue.js)

| Vue | Route | Description |
|-----|-------|-------------|
| **Home** | `/` | Page d'accueil |
| **Comptes** | `/accounts` | Liste des comptes avec soldes |
| **Détail compte** | `/account_transactions/{id}` | Transactions paginées avec solde glissant |
| **Import** | `/account_import` | Assistant d'import de fichiers QIF/OFX |
| **Tiers** | `/payees` | Gestion des tiers |
| **Catégories** | `/categories` | Gestion des catégories |

---

## Résumé des entités

```
Account (1) ──────── (N) Transaction (N) ──────── (1) Category
    │                          │
    │                          └──────── (1) Payee
    │
    └── Balance = InitialBalance + Σ(Transaction.Amount)

ImportRegex (1) ──────── (N) ImportPayeeSelection (N) ──────── (1) Payee
                                                          (N) ──────── (1) Category
```

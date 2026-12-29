# Cycle de vie d'une transaction

Ce document décrit le parcours complet d'une transaction dans Moneyboard, de son import initial jusqu'à sa consultation et son utilisation dans les statistiques.

---

## Vue d'ensemble

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   IMPORT     │────▶│  DÉTECTION   │────▶│   REVUE /    │────▶│ PERSISTANCE  │────▶│ CONSULTATION │
│  (QIF/OFX)   │     │  (Regex)     │     │  VALIDATION  │     │   (Database) │     │  & STATS     │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
     │                    │                    │                    │                    │
     ▼                    ▼                    ▼                    ▼                    ▼
  Fichier           Transactions          Utilisateur          Table                Vues +
  bancaire          enrichies             valide et            Transaction          statistiques
                    (payee, cat.,         ajuste               + recalcul
                    type, date)           (crée tiers/         du solde
                                          catégories)
```

---

## Phase 1 — Import du fichier

**Acteur :** Utilisateur  
**Endpoint :** `POST /import/prepare?accountId={id}`  
**Composants :** `ImportController`, `QIFImporter` / `OFXImporter`

### Étapes

1. **Sélection du compte cible** dans l'interface (ou création d'un nouveau compte)
2. **Upload du fichier** QIF (OFX non implémenté actuellement)
3. **Parsing du fichier** par l'importateur approprié :
   - Lecture ligne par ligne
   - Extraction des champs : date (`D`), montant (`T`/`$`), libellé/tiers (`P`), catégorie (`L`), mémo (`M`), numéro (`N`)
4. **Génération d'un hash SHA1** pour chaque transaction :
   ```
   hash = SHA1("td:{date}/cp:{libellé}/tt:{cible}/a:{montant}/m:{mémo}/n:{numéro}")
   ```
5. **Détection des doublons** : le hash est comparé aux `ImportedTransactionHash` existants en base
   - Si doublon trouvé → transaction ignorée
   - Sinon → transaction ajoutée à la liste importée

### Résultat
Un objet `ImportedAccount` contenant les transactions brutes non dupliquées.

---

## Phase 2 — Détection automatique

**Acteur :** Système (automatique)  
**Composants :** `TransactionDetection`, `ImportRegex`, `ImportPayeeSelection`

### Étapes

Pour chaque transaction importée :

1. **Application des regex** configurées en base (`ImportRegex`) sur le libellé (`CaptionOrPayee`)

2. **Extraction des groupes nommés** :
   | Groupe regex | Champ destination | Exemple |
   |-------------|-------------------|---------|
   | `payee` | `DetectedPayee` | `CARREFOUR` |
   | `mode` | `DetectedMode` | `CB` |
   | `comment` | `DetectedComment` | `FACTURE 123` |
   | `user_date_FR` | `DetectedUserDate` | `15012024` → 15/01/2024 |
   | `user_date_EN` | `DetectedUserDate` | `01152024` → 15/01/2024 |

3. **Définition du type de transaction** selon la regex matchée :
   - `^VIR ...` → `Transfer` (Virement)
   - `^PAIEMENT ...` → `Payment` (Paiement CB)
   - `^RETRAIT ...` → `Withdrawal` (Retrait)
   - `^PRLV ...` → `Debit` (Prélèvement)

4. **Résolution des règles de correspondance** (`ImportPayeeSelection`) :
   - Si le payee détecté correspond à une règle enregistrée :
     - `DetectedPayeeId` ← payee configuré
     - `DetectedCategoryId` ← catégorie configurée
     - `DetectedCaption` ← libellé configuré

5. **Marquage** : `DetectionSucceded = true` et `DetectedRegexId` renseigné

### Résultat
Les transactions sont enrichies avec les données détectées automatiquement.

---

## Phase 3 — Revue et validation

**Acteur :** Utilisateur  
**Composant frontend :** `account_import.vue` + `import-part.vue`  
**Endpoints :** `POST /payees`, `POST /categories`, `POST /import/registerpayeerule`

### Étapes

1. **Affichage des transactions** dans l'interface d'import avec :
   - Les données détectées automatiquement
   - Un indicateur de sélection (coché par défaut)

2. **Traitement des transactions non résolues** (`DetectedPayeeId == null`) :
   - L'utilisateur peut **sélectionner un tiers existant** dans une liste déroulante
   - Ou **créer un nouveau tiers** à la volée → `POST /payees`
   - L'utilisateur peut **sélectionner ou créer une catégorie** → `POST /categories`
   - L'utilisateur peut **définir un libellé personnalisé**

3. **Enregistrement de règles** (optionnel) :
   - Case « set default » cochée → création d'une `ImportPayeeSelection`
   - `POST /import/registerpayeerule` avec : regexId, libellé importé, payeeId, categoryId, transactionCaption
   - **Bénéfice :** les prochains imports reconnaîtront automatiquement ce tiers

4. **Sélection des transactions** à importer :
   - Boutons « Tout sélectionner » / « Tout désélectionner »
   - Case à cocher individuelle par transaction

5. **Propagation des corrections** : si une règle est créée, toutes les transactions avec le même payee détecté sont mises à jour dans l'interface

### Résultat
L'utilisateur a validé et ajusté les transactions, et potentiellement créé des règles réutilisables.

---

## Phase 4 — Persistance en base

**Acteur :** Système (déclenché par l'utilisateur)  
**Endpoint :** `POST /import/uploadtoaccount`  
**Composants :** `ImportController`, `MoneyboardContext`

### Étapes

1. **Ouverture d'une transaction DB** (atomicité garantie)

2. **Création des entités `Transaction`** pour chaque transaction sélectionnée :
   ```csharp
   new Transaction {
       AccountId                  = account.Id,
       Amount                     = importedTrx.Amount,
       Caption                    = importedTrx.DetectedCaption ?? importedTrx.CaptionOrPayee,
       CategoryId                 = importedTrx.DetectedCategoryId,
       PayeeId                    = importedTrx.DetectedPayeeId,
       Type                       = importedTrx.DetectedTransactionType,
       Date                       = importedTrx.TransactionDate,
       UserDate                   = importedTrx.DetectedUserDate,
       ImportedTransactionCaption = importedTrx.CaptionOrPayee,  // Traçabilité
       ImportedTransactionHash    = importedTrx.ImportTransactionHash  // Anti-doublon
   }
   ```

3. **Recalcul du solde du compte** :
   ```
   Balance = InitialBalance + Σ(Transaction.Amount)
   ```

4. **Commit** de la transaction DB (ou **rollback** en cas d'erreur)

### Résultat
Les transactions sont persistées en base, le solde du compte est à jour.

---

## Phase 5 — Consultation et exploitation

**Acteur :** Utilisateur  
**Endpoints :** `GET /transactions_view/account/{id}`, `GET /accounts/{id}/monthlystatistics`, etc.

### 5.1 Consultation des transactions

- **Vue paginée** (`/account_transactions/{id}`) avec 25 transactions par page
- **Solde glissant** calculé pour chaque ligne :
  ```
  Solde_ligne = Solde_initial + Σ(montants des transactions jusqu'à cette ligne)
  ```
- **Tri** par date puis par ID
- **Affichage** : date, libellé, catégorie, tiers, type, montant, solde courant

### 5.2 Statistiques

| Vue | Endpoint | Agrégation |
|-----|----------|------------|
| Revenus/Dépenses | `GET /accounts/{id}/monthlystatistics` | GroupBy (Année, Mois) → somme des montants positifs / négatifs |
| Par catégorie | `GET /categories/{id}/monthlystatistics` | GroupBy (Catégorie, Année, Mois) → somme |
| Par tiers | `GET /payees/monthlystatisticsbypayee` | GroupBy (Année, Mois) → somme pour un payee |

### 5.3 Réimport (prévention des doublons)

Lors d'un nouvel import, le hash SHA1 de chaque transaction est comparé aux `ImportedTransactionHash` existants. Les transactions déjà présentes sont automatiquement exclues.

---

## Diagramme de séquence simplifié

```
Utilisateur          Frontend           API              Business           Database
   │                    │                │                  │                  │
   │── Upload QIF ─────▶│                │                  │                  │
   │                    │── POST /import/prepare ──────────▶│                  │
   │                    │                │── Parse QIF ────▶│                  │
   │                    │                │── Génère hash ──▶│── Check doublons ─▶│
   │                    │                │── DetectTransaction ─▶│              │
   │                    │                │    (regex + règles)   │── Read regexes ─▶│
   │                    │◀── Transactions détectées ──────────│                  │
   │                    │                │                  │                  │
   │── Valide/Ajuste ──▶│                │                  │                  │
   │   (crée tiers,     │── POST /payees ──────────────────────────────────────▶│
   │    catégories)     │── POST /categories ─────────────────────────────────▶│
   │                    │── POST /import/registerpayeerule ────────────────────▶│
   │                    │                │                  │                  │
   │── Confirme import ─▶│                │                  │                  │
   │                    │── POST /import/uploadtoaccount ──▶│── BEGIN TRANSACTION ─▶│
   │                    │                │                  │── INSERT transactions ─▶│
   │                    │                │                  │── RecomputeBalance ──▶│
   │                    │                │                  │── COMMIT ──────────▶│
   │                    │◀── OK ─────────│                  │                  │
   │                    │                │                  │                  │
   │── Consulte ───────▶│── GET /transactions_view ────────▶│── Read + calcul solde ─▶│
   │◀── Liste + stats ──│◀───────────────│── Statistiques ──│── Agrégations ────▶│
```

---

## États d'une transaction

| État | Description | Stockage |
|------|-------------|----------|
| **Importée** | Extraite du fichier, hash généré | `ImportedTransaction` (mémoire) |
| **Détectée** | Enrichie par le moteur de regex | `ImportedTransaction.Detected*` |
| **Validée** | Revue et ajustée par l'utilisateur | `ImportedTransaction` (mémoire) |
| **Persistée** | Enregistrée en base de données | Table `Transactions` |
| **Exploitée** | Utilisée dans les vues et statistiques | Requêtes SQL / LINQ |

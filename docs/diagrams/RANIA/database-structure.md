# ColocDZ — Structure de la base de données (PostgreSQL)

![Diagramme de classes](class-diagram.png)

## users
| Colonne | Type | Contraintes |
|---|---|---|
| id | SERIAL | PK |
| full_name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | NOT NULL, UNIQUE |
| password_hash | VARCHAR(255) | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() |

## groups
| Colonne | Type | Contraintes |
|---|---|---|
| id | SERIAL | PK |
| name | VARCHAR(100) | NOT NULL |
| description | TEXT | NULL |
| type | VARCHAR(20) | NOT NULL, IN ('COLOCATION','VOYAGE','ETUDIANTS') |
| currency | CHAR(3) | NOT NULL, DEFAULT 'DZD', IN ('DZD','EUR','USD') |
| created_by | INTEGER | NOT NULL, FK → users(id) |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() |

## memberships
| Colonne | Type | Contraintes |
|---|---|---|
| id | SERIAL | PK |
| user_id | INTEGER | NOT NULL, FK → users(id) ON DELETE CASCADE |
| group_id | INTEGER | NOT NULL, FK → groups(id) ON DELETE CASCADE |
| role | VARCHAR(10) | NOT NULL, DEFAULT 'MEMBER', IN ('ADMIN','MEMBER') |
| joined_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() |
| | | UNIQUE (user_id, group_id) |

## expenses
| Colonne | Type | Contraintes |
|---|---|---|
| id | SERIAL | PK |
| group_id | INTEGER | NOT NULL, FK → groups(id) ON DELETE CASCADE |
| paid_by | INTEGER | NOT NULL, FK → users(id) |
| title | VARCHAR(150) | NOT NULL |
| amount | NUMERIC(12,2) | NOT NULL, CHECK (amount > 0) — montant converti en DZD |
| original_amount | NUMERIC(12,2) | NOT NULL, CHECK (original_amount > 0) |
| original_currency | CHAR(3) | NOT NULL, DEFAULT 'DZD', IN ('DZD','EUR','USD') |
| exchange_rate | NUMERIC(12,6) | NOT NULL, DEFAULT 1, CHECK (exchange_rate > 0) |
| split_type | VARCHAR(10) | NOT NULL, DEFAULT 'EQUAL', IN ('EQUAL','CUSTOM') |
| expense_date | DATE | NOT NULL, DEFAULT CURRENT_DATE |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() |
| | | CHECK (original_currency <> 'DZD' OR exchange_rate = 1) |
| | | CHECK (amount = ROUND(original_amount * exchange_rate, 2)) |

## expense_shares
| Colonne | Type | Contraintes |
|---|---|---|
| id | SERIAL | PK |
| expense_id | INTEGER | NOT NULL, FK → expenses(id) ON DELETE CASCADE |
| user_id | INTEGER | NOT NULL, FK → users(id) |
| amount_owed | NUMERIC(12,2) | NOT NULL, CHECK (amount_owed >= 0) |
| | | UNIQUE (expense_id, user_id) |

## settlements
| Colonne | Type | Contraintes |
|---|---|---|
| id | SERIAL | PK |
| group_id | INTEGER | NOT NULL, FK → groups(id) ON DELETE CASCADE |
| payer_id | INTEGER | NOT NULL, FK → users(id) |
| payee_id | INTEGER | NOT NULL, FK → users(id) |
| amount | NUMERIC(12,2) | NOT NULL, CHECK (amount > 0) |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'PENDING', IN ('PENDING','CONFIRMED','CANCELLED') |
| note | VARCHAR(255) | NULL |
| settled_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() |
| | | CHECK (payer_id <> payee_id) |

## Relations
| Table enfant | Clé étrangère | Table parent | Cardinalité |
|---|---|---|---|
| groups | created_by (créateur) | users | N : 1 |
| memberships | user_id | users | N : 1 |
| memberships | group_id | groups | N : 1 |
| expenses | group_id | groups | N : 1 |
| expenses | paid_by | users | N : 1 |
| expense_shares | expense_id | expenses | N : 1 |
| expense_shares | user_id | users | N : 1 |
| settlements | group_id (NOT NULL) | groups | N : 1 |
| settlements | payer_id | users | N : 1 |
| settlements | payee_id | users | N : 1 |
| users ↔ groups | via memberships | | N : N |
| expenses ↔ users | via expense_shares | | N : N |

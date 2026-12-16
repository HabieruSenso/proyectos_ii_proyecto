# Data Model: Recipe Shopping Lists

## Entities

### User

| Field | Type | Constraints | Source |
|---|---|---|---|
| `id` | integer identity | Primary key | Feature identity |
| `username` | text | Required, unique | Form login |
| `password_hash` | text | Required; never store the submitted password | FR-019, security constraint |

Only consumer/demo users are part of this feature. Administrator recipe management
and administrator accounts are out of scope.

### Recipe

| Field | Type | Constraints | Source |
|---|---|---|---|
| `id` | integer identity | Primary key | Recipe lookup |
| `name` | text | Required | FR-002 |
| `description` | text | Required | FR-002 |
| `is_available` | boolean | Required; seeded recipes start available | FR-015 |

Recipes are read-only through the application. Sample recipes are inserted from SQL.
`is_available` lets list generation reject a recipe that became unavailable after it
was displayed; this feature provides no recipe-editing operation.

### Ingredient

| Field | Type | Constraints | Source |
|---|---|---|---|
| `id` | integer identity | Primary key | Ingredient-line identity |
| `recipe_id` | integer | Required foreign key to `Recipe.id` | FR-002 |
| `name` | text | Required | FR-003 |
| `quantity` | numeric | Required, greater than zero | FR-003, FR-012 |
| `unit` | text | Required; preserve the supplied unit text | FR-003, Assumptions |

A recipe may have zero ingredient rows (FR-013). Identical ingredient names and units
are not unique: separate lines remain separate (Edge Cases).

### ShoppingList

| Field | Type | Constraints | Source |
|---|---|---|---|
| `id` | integer identity | Primary key | List lookup |
| `user_id` | integer | Required foreign key to `User.id` | FR-007 |
| `recipe_id` | integer | Required foreign key to `Recipe.id` | FR-005, FR-006 |
| `created_at` | timestamp with time zone | Required, defaults to creation time | List history |

List queries are scoped to the authenticated session's `user_id`. The client does not
choose the owner. Requests for another user's list return the same not-found response
as an unknown list so the response does not disclose its existence (FR-014, SC-005).

### ShoppingItem

| Field | Type | Constraints | Source |
|---|---|---|---|
| `id` | integer identity | Primary key | Item lookup |
| `shopping_list_id` | integer | Required foreign key to `ShoppingList.id` | FR-006, FR-009 |
| `name` | text | Required snapshot copied from the ingredient | FR-006 |
| `quantity` | numeric | Required, greater than zero | FR-006, FR-012 |
| `unit` | text | Required snapshot copied from the ingredient | FR-006 |
| `status` | text | Required; only `pendiente` or `comprado`; defaults to `pendiente` | FR-010, Edge Cases |

Each ingredient creates one item. The item stores a snapshot of its name, quantity,
and unit; duplicate ingredient lines remain separate items. A status update is
persisted. An invalid status is rejected without changing the prior status (FR-011).

## Relationships

- One `User` owns many `ShoppingList` records.
- One `Recipe` has zero or more `Ingredient` records.
- One `Recipe` can be the source of many `ShoppingList` records.
- One `ShoppingList` has zero or more `ShoppingItem` records.

## State transitions

`ShoppingItem.status` has two permitted values:

```text
pendiente <-> comprado
```

New items start `pendiente`. Invalid values are rejected and leave the stored state
unchanged. An empty recipe produces a valid list with zero items.

## Data integrity rules

- Enforce required relationships with foreign keys and required fields with `NOT NULL`.
- Enforce positive quantities with SQL `CHECK (quantity > 0)` and request validation.
- Do not add a uniqueness constraint on ingredient name/unit within a recipe.
- Do not merge items when copying ingredients into a list.
- Keep user ownership on the list; derive it from the authenticated session.


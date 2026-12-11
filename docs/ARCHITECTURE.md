# Architecture and decisions

## Shape of the system

```mermaid
flowchart LR
    U[Browser / phone] --> N[nginx + php-fpm<br>one container]
    N --> L[Laravel 12<br>Inertia + React pages]
    L --> M[(MongoDB Atlas<br>documents, sessions, cache)]
    L --> B[Bold checkout]
    B -- webhook --> L
    L --> H[Hebcal API]
    L --> G[Google login]
    L --> E[Mail]
```

One application serves every module. Each module has its own controllers, services, pages and middleware, and can be switched on or off from the backoffice without a deploy. The library can also be mounted on its own domain: the route names stay identical in both shapes, so printed QR labels keep working after the move.

| Layer | Size |
|---|---|
| Controllers | 95 |
| Services | 144 |
| React pages | 98 |
| Artisan commands | 27 |
| Routes | 311 |

## Decisions

### MongoDB only

The first version ran on SQL. Version 2 moved everything to MongoDB: documents, sessions and cache. There are no schema migrations; the files in `database/migrations` only declare indexes and backfill documents. One database to back up, one driver in the image, and a free Atlas tier that covers the load.

### Seat holds without locks or cron

Starting checkout holds the chosen seats for a configurable number of minutes. To everyone else those seats read as "someone is buying this". The claim is all or nothing: if any seat in the selection is taken, the ones already claimed are released.

```php
/**
 * The atomic step. The filter re-tests availability inside the write, so
 * the loser of a race gets a null document back rather than a stale read.
 */
private function claim(string $seatId, User $buyer, string $purchaseId, Carbon $now, Carbon $expiresAt): bool
{
    $filter = Seat::availableFilter($now);
    $filter['_id'] = new ObjectId($seatId);

    $result = Seat::raw(fn ($collection) => $collection->findOneAndUpdate(
        $filter,
        ['$set' => [
            'held_by' => (string) $buyer->getKey(),
            'held_at' => new UTCDateTime($now),
            'hold_expires_at' => new UTCDateTime($expiresAt),
            'hold_purchase_id' => $purchaseId,
            'updated_at' => new UTCDateTime($now),
        ]],
    ));

    return $result !== null;
}
```

"Available" means no attendee and no live hold:

```php
return [
    'attendee_id' => null,
    '$or' => [
        ['hold_expires_at' => null],
        ['hold_expires_at' => ['$lte' => new UTCDateTime($now)]],
    ],
];
```

An expired hold is simply one whose date has passed, so nothing has to run in the background to free seats. A buyer who abandons a hold waits a cooldown before holding again, which stops one person from blocking the room.

### Access control by scope

```
users.roles[]  ->  roles.actions[]  ->  actions.scopes[]  ->  scopes
```

Six levels: visitor (no session), community member, module operator, module admin, general admin, super admin. Middleware and policies ask for a scope (`books:write`), never for a role name.

The source of truth is a JSON file in the repository (17 roles, 38 actions, 128 scopes). A command writes it to MongoDB on every boot. Editing the database by hand is pointless by design: the next deploy reverts it. This came from a lesson on an earlier project, where the catalogue lived in a spreadsheet that got lost and the database drifted with nothing to compare it against.

### Cold starts on a free plan

The host sleeps after 15 minutes without traffic and reruns the entrypoint on every wake. Running migrations and catalogue syncs each time made the first request slow.

The boot now computes one hash from the deployed commit plus the value of every environment variable the code can read, and compares it with the hash saved by the last full boot. Same hash: skip straight to serving. The variable names are harvested from the source (every quoted `UPPER_SNAKE` string in `config/`, `app/` and `database/`), not listed by hand, because missing one would silently skip a needed sync, while over-matching is harmless. Only the hash is stored; values never leave the process.

### Tests as guard rails

- **1,735 PHPUnit tests** against a real MongoDB inside Docker. The suite refuses to start unless the database name ends in `_test`.
- **170 Vitest tests** for React components.
- **Playwright flows** for login, access control, loans, attendance and the seat map, run locally and, read-only, against production after a deploy.
- **Structural tests** that protect decisions rather than features: no hardcoded text on translated screens, no native browser dialogs, every long list paginates, security headers present, every page fits a 390 px screen.

### Security and compliance

- Pinned PHP patch version in the Dockerfile, session upload progress disabled, version header hidden.
- Security headers middleware, trusted proxy configuration (so rate limiting sees the real client IP), login throttling, request ids.
- New accounts wait for approval; reserved emails cannot be registered.
- Terms are versioned. Each purchase records which version was accepted and how (online by the buyer, or attested at the desk by an operator).
- Emails are masked in logs and alerts.

### Operations

- Everything runs through Docker. Nothing is installed on the host.
- Development branch first, production after validating build, scripts and flows.
- Weekly database backups, a health check endpoint, and exception alerts by mail.
- Production changes go through a gated runner that requires an explicit unlock.

## What I would do next

- Finish translating the staff desks (about 780 strings, already measured).
- Replace the click-to-send WhatsApp reminders with the Business API to get delivery status.
- Merge duplicate reader records imported from the community's spreadsheet.

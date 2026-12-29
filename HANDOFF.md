# MPTM-Database handoff (v1.1.1) | سند تحویل

## Start prompt
```text
You maintain the MPTM-Database repository. Read HANDOFF.md and README.md. Answer the owner in Persian and briefly.
The router commits here too: pull with --ff-only before any change. Never edit iran-db.txt by hand. Never publish
tokens, addresses of the routers or logs. Change nothing on a router without approval.
```

## What it is
Data for [MPTM](https://github.com/Majid-Mahzarnia/MPTM): `iran-db.txt` (Iranian IPv4 ranges, one CIDR per line,
published by the router every 6 hours when it changes) and `iran-domains.txt` (a domain snapshot, updated by hand,
not loaded by the router). `env.example/` shows local settings; `env/` is ignored.

## Rules
- A list with fewer than 1000 entries is invalid and must not replace the active one.
- Sources and licences: see README and `LICENSE.iran-domains`; check their terms before reuse.

## Tested and not tested
Publishing from the router was tried with a real push; the list was compared with the router's active list on
2026-12-26. The ownership script of MPTM is not tested. The domain list is not applied by any router.

## Errors and fixes
See the troubleshooting table in README.

## Remaining
1. Apply or remove the non-`.ir` names of the domain list (today they have no effect).
2. Refresh the domain snapshot automatically.
3. Review the token of the router periodically (it has no expiry).

<div dir="rtl">

## خلاصهٔ فارسی
فهرست IP ایران را روتر خودکار منتشر می‌کند؛ آن را دستی ویرایش نکنید و پیش از هر تغییر pull بگیرید. فهرست دامنه‌ها
دستی است و روتر آن را نمی‌خواند.

</div>

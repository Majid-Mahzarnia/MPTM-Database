# MPTM-Database

[MPTM](https://github.com/Majid-Mahzarnia/MPTM) list of Iranian IPv4 ranges that bypass the tunnel.

- `iran-db.txt`: one CIDR per line, sorted, no overlaps.

This is the list verified as active on the router on 2026-12-26. It is the intersection of
[ipverse/country-ip-blocks](https://github.com/ipverse/country-ip-blocks) and
[aminvakil/ir-ip-list](https://github.com/aminvakil/ir-ip-list); check their terms before reuse.

The MPTM-IR router publishes this file when its active list changes (every 6 hours; needs a token on the router).

<div dir="rtl" align="right">

فهرست رنج‌های IPv4 ایران که از تونل رد نمی‌شوند. این نسخه در ۲۶ دسامبر ۲۰۲۶ با لیست فعال روتر مطابقت داده شد. روتر هنگام تغییر لیست، خودش این فایل را به‌روز می‌کند (هر ۶ ساعت؛ نیاز به توکن روی روتر).

</div>

## Domains

- `iran-domains.txt`: Iranian-hosted domains, one per line, sorted. Snapshot of
  [bootmortis/iran-hosted-domains](https://github.com/bootmortis/iran-hosted-domains) (MIT, see `LICENSE.iran-domains`).
  Updated by hand; not yet applied on the router.

<div dir="rtl" align="right">

فایل `iran-domains.txt` فهرست دامنه‌های ایرانی است. فعلاً دستی به‌روز می‌شود و هنوز روی روتر اعمال نشده است.

</div>

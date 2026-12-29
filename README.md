# MPTM-Database

**ادامهٔ پروژه | Handoff:** [HANDOFF.md](HANDOFF.md)

[MPTM](https://github.com/Majid-Mahzarnia/MPTM) list of Iranian IPv4 ranges that bypass the tunnel.

## Install the routers | نصب روترها

- 🤖 [One-prompt installation with AI | نصب تک‌پرامپتی](https://github.com/Majid-Mahzarnia/MPTM/blob/main/docs/AI-INSTALL.md)
- 🛠 Manual, no AI | دستی: [English](https://github.com/Majid-Mahzarnia/MPTM/blob/main/docs/en/INSTALL.md) | [فارسی](https://github.com/Majid-Mahzarnia/MPTM/blob/main/docs/fa/INSTALL.md)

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
  Updated by hand. The router does not load this file; it routes every `.ir` name direct by DNS rule. Other names here are not applied yet.

<div dir="rtl" align="right">

فایل `iran-domains.txt` فهرست دامنه‌های ایرانی است. دستی به‌روز می‌شود. روتر این فایل را نمی‌خواند؛ همه‌ی دامنه‌های `.ir` را با یک قانون DNS مستقیم می‌کند و بقیه‌ی دامنه‌ها هنوز اعمال نشده‌اند.

</div>

## Flow

![flow](docs/flow.svg)

## Setup / راه‌اندازی

1. Install the updater and publisher from [MPTM](https://github.com/Majid-Mahzarnia/MPTM/blob/main/docs/en/INSTALL.md) (section 6).
2. In the publisher script, set your repository name.
3. Create a fine-grained token for this repository only (Contents: read and write) and keep it only on the router.
4. Keep local values in `env/` (copy `env.example/`); it is never pushed.

To use the list elsewhere:
`https://raw.githubusercontent.com/Majid-Mahzarnia/MPTM-Database/main/iran-db.txt`

## Troubleshooting / رفع اشکال

| Symptom / نشانه | Fix / راه حل |
| --- | --- |
| List not updating / فهرست به‌روز نمی‌شود | `/log print where message~"MPTM DB"`; `/system script run MPTM-DB-Updater-V2`, then `MPTM-DB-Publisher` |
| `NO TOKEN`, HTTP 401/403 | recreate the token / توکن را دوباره بسازید |
| `ACTIVE DB INVALID` | fewer than 1000 entries; fix the updater first / اول به‌روزرسان را درست کنید |
| Push rejected locally / push محلی رد می‌شود | the router commits too: `git pull --ff-only` first |

## Router account and ownership / یوزر و مالکیت

The publisher and updater are RouterOS scripts with an owner account. Before disabling or removing that account, follow
[Router accounts](https://github.com/Majid-Mahzarnia/MPTM/blob/main/docs/en/ACCOUNTS.md) and confirm a publish still works.

پیش از غیرفعال کردن یوزر روتر، [راهنمای یوزرها](https://github.com/Majid-Mahzarnia/MPTM/blob/main/docs/fa/ACCOUNTS.md) را دنبال کنید و مطمئن شوید انتشار هنوز کار می‌کند.

## Ready prompts / پرامپت‌های آماده

```text
Check read-only that the IP list updater and publisher on MPTM-IR ran, that the active list has over 1000 entries,
and that iran-db.txt on GitHub matches it. Report differences. Change nothing.
```
```text
The list stopped publishing. Find out why from the router log and the token permissions, without printing the token.
Propose one fix and wait for approval.
```

More: [prompt library](https://github.com/Majid-Mahzarnia/MPTM/blob/main/docs/PROMPT-LIBRARY.md).

Note: the ownership transfer script in MPTM (`deployment/take-ownership.rsc`) is **untested** (syntax check only).

توجه: اسکریپت انتقال مالکیت در MPTM **آزمایش نشده است** (فقط بررسی نحو).

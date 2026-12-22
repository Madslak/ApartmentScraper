# Instagram broker scraper — setup

How `src/scrapers/instagram.py` reads brokers' posts, and how to reproduce the setup.

## How it works

Reads recent posts from brokers' public **Business/Creator** accounts via the
**Business Discovery** edge of the Facebook-Login Graph API:

```
GET https://graph.facebook.com/v21.0/<OUR_IG_USER_ID>
    ?fields=business_discovery.username(<broker>){media{caption,permalink,timestamp,media_type}}
    &access_token=<EAA_TOKEN>
```

It returns full post history (not just 24h — that limit is only on the *hashtag*
endpoint), so new posts are detected by tracking already-seen media IDs.

## Accounts / IDs

- Our IG Business account: **apartmentwatcher**, IG User ID **17841424332024827**
- Linked Facebook Page: **Apartment Watch** (id 1053379241202916)
- `IG_USER_ID` is hardcoded in `instagram.py` (stable, not secret); override with
  env `INSTAGRAM_IG_USER_ID` if the account changes.

## Token

`.env` → `INSTAGRAM_TOKEN` must be a **Facebook-Login token (`EAA…`)**.

⚠️ An Instagram-Login token (`IGAA…`, from `graph.instagram.com`) does **not**
support `business_discovery` ("nonexisting field" error). Wrong token type is the
single most likely cause of failure.

### Production: non-expiring System User token (recommended)

Business Settings → **System Users** → `apartment-scraper` → **Generér token**:
1. **Vælg app** → `ApartmentScraper`
2. **Angiv udløb** → **Aldrig** (never expires — no refresh, no `fb_exchange_token`)
3. **Tilknyt tilladelser** — select **all** of:
   `instagram_basic`, `instagram_manage_insights`, `pages_read_engagement`,
   `ads_read`, `pages_show_list`
4. **Generér token** → paste into `.env` as `INSTAGRAM_TOKEN=` (starts with `EAA`)

> ⚠️ **`ads_read` is required.** The system user's Page role is granted via
> Business Manager, and Meta's `business_discovery` reference requires `ads_read`
> **or** `ads_management` in that case. Omitting it — or `instagram_manage_insights`
> — fails with `(#10) Application does not have permission for this action`, even
> though the token is otherwise valid and non-expiring.

Assets required on the system user: the **Apartment Watch Page** (Full access).
The IG account is reached *through* the Page — no separate IG assignment needed.

Verify a token:
```bash
curl -s "https://graph.facebook.com/v21.0/debug_token?input_token=$T&access_token=$T" # expires_at:0, scopes list
curl -s "https://graph.facebook.com/v21.0/17841424332024827?fields=business_discovery.username(nybolig){followers_count}&access_token=$T"
```

### Quick POC alternative: Graph API Explorer (short-lived)

Select the app → **Get User Access Token** with the same permissions, and select
the Apartment Watch Page + apartmentwatcher IG account on the consent popup.
Tokens last ~1–2h — fine for one-off testing, not production.

## Gotchas (learned the hard way)

- **`/me/accounts` returns empty** `{"data":[]}` because "Apartment Watch" is a
  New Pages Experience page. Harmless — query the page directly
  (`/<page_id>?fields=instagram_business_account`) or use the hardcoded IG User ID.
- **`(#10) Application does not have permission`** on `business_discovery` = a
  required scope is missing (usually `ads_read` or `instagram_manage_insights`),
  **not** App Review. Regenerate the token with all five scopes above.
- **Tester invites are NOT needed for broker targets.** `business_discovery`
  reads *public* Business/Creator data, so brokers (nybolig etc.) work in
  Development mode without any invite. A tester invite is only relevant for an IG
  account you act *as*, not the accounts you look *at*.
- **error_subcode 2207013** = broker username not found (not a permission error).
  Treated as empty in code.
- Targets must be Business/Creator accounts. Verified working: `nybolig`,
  `home.dk`. Not found: `danbolig`, `edc`, `estate.dk`.

## Run the POC

```bash
uv run python -m src.scrapers.instagram
```

Prints Copenhagen-relevant broker posts (caption + permalink), filtered by
neighborhood/city keywords from `scrapers/base.py`.

## Production status

- ✅ **Non-expiring token** — System User token with expiry *Aldrig* (see above).
  No refresh needed; no `fb_exchange_token` exchange.
- ✅ **No App Review needed** — `business_discovery` reads *public* Business/
  Creator data; with the correct scopes on a System User token it works in
  Development mode, and brokers do not need Instagram Tester invites.
- ✅ Wired into the notifier/pipeline (`src/notifier.py`, `src/pipeline.py`).
- Remaining: curate/expand the broker list as needed.
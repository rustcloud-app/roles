# RustCloud Roles and Credits

**English** · [Русский](README.md)

This repository stores `roles.json` with profile badges displayed inside the [RustCloud](https://github.com/rustcloud-app/RustCloud) desktop client. The app downloads this file from `raw.githubusercontent.com` and caches it in SQLite for 24 hours.

## How to get the supporter badge

You can support development on [CloudTips](https://pay.cloudtips.ru/p/0f9e310f).

The `supporter` badge is granted when both conditions are met:
1. Donation amount is **500+ RUB**.
2. Your numeric **SoundCloud ID** is included in the transfer comment (not your handle or short link, so the badge survives renames).

The list is updated manually by the project owner after verifying the transfer.

## Role tiers

- `founder`: project creator (orange badge `#FF5500`).
- `supporter`: donor of 500+ RUB (amber badge `#F59E0B`).
- `contributor`: author of merged PRs across org repositories (sky-blue badge `#38BDF8`).

## `roles.json` format

Each key must be a numeric SoundCloud `user_id` string:

```json
{
  "version": 1,
  "roles": {
    "123456789": {
      "tier": "supporter",
      "name": "username",
      "note": "Thanks for supporting"
    }
  }
}
```

The client reads only the `tier` field; `name` and `note` are kept for credits and history.

## Credits

- **founder**: [0DNH0KИÑ B0JIK](https://soundcloud.com/z7x8c9) (`1396531500`)
---
name: homebox
description: Use whenever the user asks about anything in their Homebox, which holds two separate inventories. The household inventory (`references/household.md`): what they own around the house, devices in the home, specs, manuals, warranty and purchase history for an item, adding or updating an item. The DIY parts inventory (`references/diy.md`): which components, microcontrollers or tools they already have for a project, what to suggest or buy for a build, recording parts they bought or ordered. Also anything about "homebox" explicitly. This is the accumulating knowledge base for how this user's Homebox instance is set up and how to talk to its API, so read it, and the reference for the inventory in question, before assuming access method, API shape, or inventory conventions from scratch.
---

# Homebox

Two inventories of the user's things, searchable by an agent: the household inventory (everything they own around the house, loosely defined, with exact specs, links to relevant pages and PDF manuals) and the DIY parts inventory (the components for hands-on projects).

**Related systems**: Homebox runs as an app on TrueNAS — see the `truenas` skill for the install playbook and "TrueNAS deployment" below for this app's install notes; `home` has the topology map.

## Instance

Runs as the `homebox` app from TrueNAS's `community` catalog train. The browser URL is `https://home.rn.ax`, published through Cloudflare Access, and it is the base for every link to a Homebox resource (`https://home.rn.ax/item/<entity id>`, `/location/<id>`). The API wrappers talk to the LAN address `http://truenas.lan:30149`.

API credentials live in the "Homebox" item in the "Agent" 1Password vault: `password` = the household API token (the DIY section holds the DIY inventory's `api token` and web login), the **website** URL = base URL. The URL sits in the item's `urls` array rather than `fields`, so it needs `item get --format json | jq -r '.urls[0].href'`.

Use `hb-api --inventory household|diy <method> <path> [curl-args...]` (this skill's own directory) for an authenticated call. The inventory is always named: the household inventory is this skill's subject, and the DIY parts inventory (see `references/diy.md`) is a separate Homebox user with its own collection and token, so a call reaches only the collection of the inventory it names. `<path>` is relative to `<base_url>/api/v1`, e.g. `hb-api --inventory household GET '/entities?q=mac&pageSize=5'`. Like `wm-api`, it goes through `~/tasks/op-service-account`, so it needs that machine's `op-service-account-agent` Keychain entry set up first. Multipart uploads (`-F`) work: the wrapper only sets a JSON content type when no `-F` is passed. `hb-set` and `hb-needs-info` act on the household inventory only.

## Which inventory

Homebox holds two separate inventories, each its own Homebox user with its own collection. Read the reference for the one the task is about before reading or writing anything in it. This file holds what both share: the instance, the wrapper, the API and its quirks, and the deployment.

| Inventory | Holds | Read |
|---|---|---|
| `household` | everything the user owns around the house: devices, appliances, furniture, tools, with specs, manuals and purchase history | `references/household.md` |
| `diy` | parts and components for hands-on projects: microcontrollers, sensors, LEDs, transistors, resistors, connectors | `references/diy.md` |

## API shape (v0.26)

The live OpenAPI spec is at `<base_url>/swagger/doc.json` (UI at `/swagger/index.html`); read it rather than guessing routes.

This version names things differently from older Homebox docs and blog posts:
- Inventory records are **entities** (`/entities`), not items. Locations are entities too, distinguished by `/entity-types`; `/entities/tree` returns the hierarchy.
- Labels are **tags** (`/tags`).
- `/entities/fields` and `/entities/fields/values` list the custom field names and values already in use — check these before inventing a new custom field name, so specs stay consistent across items.
- Attachments: `POST /entities/{id}/attachments` uploads a file (`-F file=@… -F type=photo|manual|attachment|warranty -F name=…`; `-F primary=true` makes a photo the item's main image). Links to manuals and product pages go in the `Documentation` custom field as markdown; `POST /entities/{id}/attachments/external` answered 400 to `{title, url, type}`.
- Creating a record takes two calls: `POST /entities` with `name`, `parentId`, `entityTypeId`, `tagIds` and `quantity` returns the new `id`, then `PUT /entities/{id}` with that `id` in the body fills in the built-in fields and the whole `fields` array (`type: "text"`, `name`, `textValue`). `purchaseDate` is sent as RFC 3339 (`2026-10-15T00:00:00Z`).
- A custom field value of about 580 characters made the `PUT` fail with HTTP 500 `Unknown Error` while 383 characters were accepted, so long specs are split across several fields (`Tech Specs`, `Performance`, `Compatibility`, `Environment`, `Dimensions`).
- `/templates` and `/templates/{id}/create-item` create items from a reusable field set.
- `/group/exports` and `/entities/export` produce backups; `/actions/wipe-inventory` deletes everything, so treat it as off-limits without explicit instruction.

## Behaviour worth knowing

- Locations take asset IDs from the same sequence as items, so IDs are not contiguous across items.
- Item search matches serial numbers and asset IDs (`q=%23000-012` finds asset `000-012`).
- Uploads are capped by `HBOX_WEB_MAX_UPLOAD_SIZE` (MB), which defaults to 10. This instance sets it to 100 so full-size manuals fit; an over-limit upload fails with `Connection reset by peer` or `failed to parse multipart form`.
- Archiving is a flag on the item (`archived: true`). Archived items are absent from default searches and lists, readable by id, and listed with `includeArchived=true`. Archive keeps the record, purchase details and attachments; delete removes them.
- Homebox attachments can't be imported or exported through CSV, so files are uploaded through the API after the records exist.
- Phone photos in HEIC are converted before upload with `sips -s format jpeg -Z 1600 in.HEIC --out out.jpg`, which keeps them small and viewable in Homebox.
- A custom field's text value holds at most 500 characters; a longer value makes `PUT /entities/{id}` answer `500 Unknown Error`. Long procedures are split over several fields (for example `Setup` and `Rebuild And Recovery`).
- `PUT /entities/{id}` applies its field list as it goes: a field with an `id` is updated, a field without one is created, and a field left out of the list is deleted. A request that fails partway keeps the changes made before the failure (duplicate field names are the visible sign), so after any error `GET` the entity and tidy it by sending the list again. The update body needs only the `EntityUpdate` keys (`name`, `description`, `notes`, `manufacturer`, `modelNumber`, purchase fields, `quantity`, `parentId`, `tagIds`, `fields`), with each existing field reduced to `id`, `name`, `type`, `textValue`.

## TrueNAS deployment

Installed 2026-10-11 from the `community` catalog train via `app.create` (app name `homebox`, compose project `ix-homebox`), published on port `30149`. See the `homebox` skill for the API and inventory conventions.

- The container runs as `568:568` (`apps:apps`) with one persistent mount, `/data`, bound to `Storage/Configuration/homebox/data` as a host path. No ACL grant is needed.
- The catalog's `values.storage` accepts only `data`; passing `additional_storage` fails validation with `values.storage.additional_storage: Field was not expected`.
- `values.homebox.api_key_pepper` is required and must stay stable across restarts; rotating it invalidates every issued API key. The generated value went to a dated credentials file on `~/Desktop` per the standing install convention.
- The web UI allows open registration (`allowRegistration: true` in `/api/v1/status`) until disabled.
- `HBOX_WEB_MAX_UPLOAD_SIZE=100` is set through `values.homebox.additional_envs` (the default is 10 MB, too small for PDF manuals). Changing it goes through `app.update` with the full `app.config` values minus the `ix_*` keys, followed by `app.redeploy`.

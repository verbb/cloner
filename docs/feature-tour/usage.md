# Usage

Cloner adds a `+` action to supported settings indexes in the control panel. You must be signed in as an administrator, and Craft's `allowAdminChanges` setting must be enabled. The action is hidden in environments where administrative changes are disabled.

## Supported Configuration

Cloner supports:

- Asset Transforms
- Category Groups
- Entry Types
- Fields
- Filesystems
- Global Sets
- Sections
- Sites
- Tag Groups
- User Groups
- Volumes

Cloner also supports settings from other Verbb plugins when they're installed and enabled:

- Event Types in [Events](https://verbb.io/craft-plugins/events)
- List Types in [Wishlist](https://verbb.io/craft-plugins/wishlist)
- Voucher Types in [Gift Voucher](https://verbb.io/craft-plugins/gift-voucher)

Navigation has its own **Duplicate** action on each menu's settings screen, which also copies the menu's nodes.

## Clone Configuration

Open the relevant settings index, select the `+` action beside the configuration you want to copy, and enter a distinct name. Cloner generates a handle from that name and saves the new configuration through Craft's project config. Open the copy afterwards to review the generated handle and any values that must be unique to its destination.

For example, when a new content area needs the same category fields and site settings as an existing taxonomy, open **Settings → Categories**, select the `+` action beside the source group, and name the copy. The resulting category group has its own identity and field layout but contains no categories.

If you only need another entry type and your Craft installation provides **Save as a new entry type**, you can use Craft's native action instead. Cloner remains useful when you are working from the settings indexes or cloning one of the other supported configuration types.

## What Gets Copied

Cloner copies configuration, not content. Category and tag groups do not include their categories or tags, global sets do not include their content values, volumes do not duplicate assets, and user groups do not assign any users. A cloned user group does retain the source group's permissions.

Event types, list types and voucher types copy their settings and field layouts, but not their events, lists or vouchers. Event types and voucher types also copy their per-site settings. A cloned event type has its own event, session and ticket type field layouts, and a cloned list type has its own list and item field layouts. A cloned list type is never made the default list type.

Fields copy their type, instructions, search and translation options, and type-specific settings, but not any content stored in the source field. A cloned field is not added to any field layouts. A cloned Matrix field uses the same entry types as the source by reference rather than separate copies. A cloned Content Block field gets its own copy of the source's field layout.

Fields that manage their own nested field layouts can't be cloned yet. These include Neo fields, Hyper fields with **Link Type Config** set to **Custom**, and fields from Vizy 3 or Hyper 2. Cloner reports an error for these rather than creating a field that would share its layouts with the source.

Vizy 4 fields and Hyper fields that use a shared link type config can be cloned, because their layouts are stored outside the field. The copy uses the same block types or link type config as the source, so changing one of those affects both fields.

Sections retain their configured entry types by reference. Cloner does not create separate copies of those entry types. Channel and structure sections keep their per-site URI formats; a cloned Single receives a distinct URI so it does not conflict with the source.

Sites retain raw environment-aware language, base URL, and enabled values, but a cloned site is never made primary. Volumes keep their filesystem references and receive distinct top-level asset and transform paths based on the new handle. A volume that occupies an entire filesystem cannot be cloned safely onto that same filesystem, so Craft reports a validation error instead of creating overlapping asset indexes.

Review copied filesystem and volume settings before indexing assets, and review site URLs before enabling a new site in a public environment.

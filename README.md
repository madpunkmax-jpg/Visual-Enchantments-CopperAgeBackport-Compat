# Visual Enchantments — Copper Age Backport Compat

**Unofficial community addon.** Adds Visual Enchantments-style enchantment icons and equipped-armor display for the copper tools/weapons/armor added by the [Copper Age Backport](https://github.com/madpunkmax-jpg/Copper-Age-Backport) mod. Not affiliated with the original Visual Enchantments author or the Copper Age Backport author.

This is a stacked **addon**, not a replacement pack — it only adds new content for copper items and never modifies anything from the base fix pack.

## Dependencies (all required)

- Minecraft **1.21.1**
- [CIT Resewn](https://modrinth.com/mod/cit-resewn) (NeoForge)
- [Visual Enchantments 4.0.1+ CITfix](https://github.com/madpunkmax-jpg/Visual-Enchantments-4.0.1-CITfix) — the base fix pack this stacks on top of (any version, 4.0.1 through the latest)
- [Copper Age Backport](https://github.com/madpunkmax-jpg/Copper-Age-Backport) **v0.1.5+** specifically — earlier releases have a `CopperArmorMaterial` duplicate-registry crash on NeoForge startup that this addon's target build fixes

## What this adds

Copper gets the exact same visual treatment every other tool/weapon/armor material already has in the base pack:

- **Inventory icon combos** for sword, axe, pickaxe, shovel, and hoe — full enchantment coverage (damage types, Fire Aspect, Looting, Knockback, Mending, Unbreaking, Fortune, Silk Touch, Efficiency, Sweeping Edge, Vanishing Curse, and their combinations), matching each category's full combo set from the base pack one-for-one.
- **Full armor icon combos** for helmet/chestplate/leggings/boots — every enchantment and combination the base pack supports for other materials.
- **Worn/equipped-armor enchantment display** — copper armor shows the correct enchantment texture on the actual player model when worn, not just in the inventory icon. (The official upstream Visual Enchantments pack, since it moved to a pure-vanilla format, structurally cannot offer this for *any* material anymore — this is a genuine advantage of staying on the CIT Resewn line.)

Not included: copper horse armor (no enchantment support exists for horse armor on any material in this pack line, on any version) and cosmetic compatibility for other mods' copper-tier items (Ender Dragon Loot, Enderite Mod, Oreganized, etc.) that ship alongside Copper Age Backport in some modpacks.

## Install

Drop the zip in `resourcepacks/`, and make sure it's listed **above** the base Visual Enchantments CITfix pack in the resource pack order (Options → Resource Packs).

## Credits

Enchantment icon/texture designs are adapted from the official [Visual Enchantments](https://github.com/CiscuLog/Visual-Enchantments) pack by Siscu/CiscuLog (its `5.0.3` release, which added official copper support for the newer vanilla-format line), converted to this fix pack's CIT Resewn-based system.

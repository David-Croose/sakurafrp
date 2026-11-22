# sakurafrp

Standalone OpenWrt feed for SakuraFRP.

This feed provides two packages:

- `sakurafrp` - the NAT tunnel daemon (from `sakurafrp/`)
- `luci-app-sakurafrp` - its LuCI control page (from `luci-app-sakurafrp/`)

Packages live in subdirectories because the OpenWrt feed scanner expects
packages as subdirectories of the feed root. The LuCI package includes
`$(TOPDIR)/feeds/luci/luci.mk` directly.

# Proxmox Security Advisories as OSV

Machine-readable mirror of the [Proxmox Security Advisories](https://forum.proxmox.com/forums/security-advisories.26/),
which the vendor publishes only as forum posts. Generated hourly by an n8n workflow and consumed by an internal release-monitoring service.

Proxmox publishes no machine-readable advisory feed, so this repository exists to fill that gap. It is
public because the contents are public vendor information and the gap is not only mine; use it, but read
the caveat at the bottom first.

**Nothing here is written by hand.** A file in this repository is the output of a parser run against
a forum post. If a post cannot be read completely, nothing is written for it and the workflow reports
to Mattermost instead — a missing entry beats a half-read one.

## Layout

| Path | Content |
|---|---|
| `advisories/PSA-YYYY-NNNNN.json` | one OSV 1.6 document per advisory |
| `index.json` | `{generated, advisories: [{id, modified, revision, path}]}` |

## Conventions

These are agreements between this repository and its consumer, not OSV rules:

- **The `id` carries no revision.** Proxmox numbers revisions (`PSA-2026-00148-1`); the file is named
  after the advisory alone, so a new revision overwrites the same file. The full number including the
  revision is in `aliases`, and the revision number in `database_specific.revision`.
- **`proxmox-kernel` is an agreed pseudo-package, not an apt package.** Kernel advisories name no
  version separate from the package — the version is the package name
  (`proxmox-kernel-6.8.12-20-pve(-signed)`). Those become ranges on the single name `proxmox-kernel`
  with `introduced` = the kernel series (`6.8`) and `fixed` = the ABI version (`6.8.12-20`); `-pve`
  and `(-signed)` are dropped, and `or later` is read as the `>=` it means. Several series in one
  advisory become several ranges. The meaning is "the running kernel, compared by ABI version".
- **Ecosystem is `Proxmox`, or `Proxmox:bookworm` / `Proxmox:trixie` / `Proxmox:bullseye`** when the
  post names a Debian release or a product version that maps to one (PVE/PBS 9 = trixie, 8 = bookworm,
  7 = bullseye). Where a post names a product version that does not map unambiguously (PMG, PDM), the
  ecosystem stays plain `Proxmox` rather than being guessed.
- **`database_specific.products`** lists every product thread the advisory was posted in, in the order
  `pve, pbs, pmg, pdm`. 18 of the current advisories appear in more than one thread; they are one file
  with the union of all `affected` entries and one `ADVISORY` reference per thread.
- **`database_specific.fixed_in_raw`** keeps the original `Fixed in` lines verbatim, so both the
  consumer and a human can check the parse.
- **`summary` is Proxmox' own subject line** plus the packages and fixed versions. The vendor's
  `Details` prose is deliberately not copied; this repository carries facts and the link.

## Caveat

The source is prose written by humans in a forum. Observed shapes include `Advisory date` and
`Publication Date`, `Fixed in:` and `Fixed:`, versions with `>=`, with a colon, in parentheses or with
no operator at all, editorial `Edit <date>:` lines inside the fix list, and at least one typo in a
release name. The parser handles these; it will meet shapes it does not handle, and then it reports
instead of guessing.

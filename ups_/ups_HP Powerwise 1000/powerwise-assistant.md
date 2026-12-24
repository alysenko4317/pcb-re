# HP PowerWise Assistant — Software Preservation and Protocol Research

[Back to the HP PowerWise 1000 reverse-engineering project](./README.md)

This page collects sources of original management software for the mid-1990s HP PowerWise UPS family, with particular emphasis on the **HP PowerWise 1000 (C4277A)**. The objective is to recover the original **HP PowerWise Assistant (PWA)** application for future analysis of the UPS serial communication protocol.

The software was distributed both as standalone media and as part of certain HP NetServer Navigator CD-ROM releases. Several Navigator discs have survived in public software archives. Copies of the images listed below have also been downloaded and retained by the author of this project.

**Research status:** The archived media have been identified and downloaded, but their internal file systems have not yet been inspected for PWA. The presence of the required application on a particular downloaded image must still be verified.

## Archived HP NetServer Navigator media

The following Internet Archive item pages and file listings were checked on December 24, 2026. The item pages include metadata and, in some cases, scans of the original media.

| Release | Year stated by uploader | Image or archive format | Approx. size | Source |
| --- | --- | --- | ---: | --- |
| Navigator L15.10a | 1999 | BIN/CUE in ZIP | 301.5 MB | [Archive item](https://archive.org/details/hp-netserver-navigator) · [ZIP](https://archive.org/download/hp-netserver-navigator/HPNetServerNavigatorL15.10a.zip) |
| Navigator L15.15 | 1999 | BIN/CUE in ZIP | 290.2 MB | [Archive item](https://archive.org/details/hp-netserver-navigator) · [ZIP](https://archive.org/download/hp-netserver-navigator/HPNetServerNavigatorL15.15.zip) |
| Online Documentation 16.00 | 1999 (collection metadata) | BIN/CUE in ZIP | 213.9 MB | [Archive item](https://archive.org/details/hp-netserver-navigator) · [ZIP](https://archive.org/download/hp-netserver-navigator/HPNetServerOnlineDocumentation16.00.zip) |
| Navigator, revision not yet identified | 2001 | ISO | 538.9 MB | [Archive item](https://archive.org/details/hp-netserver) · [ISO](https://archive.org/download/hp-netserver/NSNAVIGATOR.ISO) |
| Navigator M.04.05 (HP 5065-7470) | 2002 | MDF/MDS | 634.4 MB (MDF) | [Archive item](https://archive.org/details/HPNetServerNavigatorM.04.05) · [MDF](https://archive.org/download/HPNetServerNavigatorM.04.05/NSNAVIGATOR.mdf) · [MDS](https://archive.org/download/HPNetServerNavigatorM.04.05/NSNAVIGATOR.mds) |

Additional material:

- [Complete file listing for the 1999 Navigator collection](https://archive.org/download/hp-netserver-navigator), including [scans of the original media](https://archive.org/download/hp-netserver-navigator/Scans.zip).
- [Complete file listing for the 2001 collection](https://archive.org/download/hp-netserver).
- [Complete file listing for M.04.05](https://archive.org/download/HPNetServerNavigatorM.04.05).

These are preservation uploads, not current manufacturer-hosted distributions. The dates and sizes above are archive metadata, not independently verified manufacturing dates or checksums. Online Documentation 16.00 is primarily a documentation collection; it should not be assumed to contain the installers.

## Other releases and standalone software to locate

| Release or identifier | Evidence | Status |
| --- | --- | --- |
| Navigator **G.01.65** | A historical HP support article (document ID **tis12828**), reproduced in an HPE forum discussion, explicitly identifies the `PWA` directory on this release. | PWA documented; disc image not located. |
| Navigator **S.02.05** (retired NetServers) | An HPE forum participant reported that this disc contained PWA and was supplied with newer Navigator sets. | PWA reported; disc image not located. |
| Standalone PowerWise Assistant, **5010-1721**, revision **D.01.00** | The surviving original HP installation guide reproduces the software media label. | Media positively identified; image not located. |
| HP/APC PowerWise Assistant Software, **5969-5954** (also written **59695954**) | A third-party spare-parts catalogue identifies the product under this number. | Catalogue lead only; media format, revision and availability not verified. |

The standalone HP media number **5010-1721** is the strongest identifier for searches for the original software. The **5969-5954** reference is supplementary and should not be assumed to identify the same physical disc or release.

Historical Navigator ISO mirrors were also discussed in the [HPE Community in 2006](https://community.hpe.com/t5/netservers/download-the-hp-netserver-navigator-cd-here-for-models-lc-lh-and/m-p/3759035). The surviving Internet Archive copies above are preferable to obsolete file-hosting links.

## Finding PowerWise Assistant inside a disc image

The original HP documentation identifies the following installation paths, relative to the root of a Navigator CD:

| Target | Documented path |
| --- | --- |
| Windows NT | `\PWA\WINNT\DISK1\SETUP.EXE` |
| Novell NetWare / Windows client | `\PWA\NETWARE\DISK1\SETUP.EXE` |
| NetWare installation notes | `\PWA\NETWARE\DISK1\README` (README filename extension not specified) |
| NetWare installation without a Windows client | `\PWA\NETWARE\DOS\` (see its README) |

Source: [HP NetServer LH Pro User Guide, Chapter 4 — Installing UPS Software](https://manualzz.com/doc/48930517/hp-netserver-lh-pro-user-guide).

The standalone release D.01.00 additionally documents support for Windows 95, Windows NT, NetWare, HP OpenView and NetServer Assistant. The exact Windows 95 installer path on a Navigator disc has not been established.

### Inspection procedure

1. Extract ZIP containers, preserving the paired BIN/CUE or MDF/MDS files. Open BIN/CUE and MDF/MDS images with an image reader that understands the corresponding format; do not simply rename a raw image to ISO.
2. Mount or extract each disc read-only. A conventional ISO can be mounted directly in modern Windows.
3. Look for the root directory `PWA` (case-insensitive). Also inspect the software and documentation directories, nested archives, installer packages and any supplementary retired-server CDs.
4. If found, record the disc revision, complete PWA directory tree, installer version, dates and checksums. Extract the complete relevant directory, including its README files, resource files and platform-specific packages, rather than copying only SETUP.EXE.
5. Compare the extracted packages across media revisions before choosing a candidate for static analysis. Legacy installers should only be executed, if needed, in an isolated period-appropriate virtual machine.

Example PowerShell search for a mounted or extracted image (replace `D:\` with the actual location):

```powershell
$root = 'D:\'

Get-ChildItem -LiteralPath $root -Recurse -Force -ErrorAction SilentlyContinue |
    Where-Object {
        $_.Name -match 'powerwise|^pwa|hpups|hpslave|aiocomx'
    } |
    Select-Object FullName, Length
```

The following module names are additional search clues from the HP NetWare installation instructions, not confirmed filenames on the downloaded images:

```text
AIOCOMX
HPUPS
HPSLAVE
HPUPSCAG
HPUPSSD
PWALOAD
PWA_CON
```

Search case-insensitively and inspect the contents of compressed installer packages, which may not expose these names in the disc's top-level listing.

### Media inspection log

| Media | PWA directory / application | Notes |
| --- | --- | --- |
| L15.10a | Not inspected | |
| L15.15 | Not inspected | |
| Online Documentation 16.00 | Not inspected | Documentation may provide additional clues. |
| 2001 Navigator | Not inspected | Identify exact revision from disc label or release notes. |
| M.04.05 | Not inspected | Later release; PWA inclusion not established. |

## Future serial protocol research

If the original software is recovered, the following research tasks may complement the existing hardware reverse engineering:

- Identify the executable, libraries, service or driver responsible for communication with the UPS.
- Examine the serial port configuration and discover the message framing, checksums, request/response commands and timing requirements.
- Correlate software-visible measurements, status flags and alarm codes with the reconstructed hardware.
- Investigate configuration commands and persistent parameter storage, if implemented.
- Identify the distinction between local serial management and optional network/SNMP management.
- Document the protocol and develop a small independent monitoring utility if sufficient evidence is obtained.

These are proposed research objectives, not a claim that the protocol, command set, or firmware has already been recovered. Initial hardware communication should be limited to non-destructive monitoring and read-only queries; configuration and shutdown commands should not be issued to a UPS powering critical equipment.

## Original documentation and historical references

- [HP PowerWise Assistant Installation Guide — HP 5962-0868, October 1996, edition 3 (PDF)](https://community.hpe.com/hpeb/attachments/hpeb/itrc-249/3846/1/12019.pdf) — original installation booklet, including the standalone media label and supported platforms.
- [HP NetServer LH Pro User Guide — Chapter 4](https://manualzz.com/doc/48930517/hp-netserver-lh-pro-user-guide) — Navigator directory structure, installation instructions and NetWare module names.
- [HPE Community — HP PowerWise Assistant software (2002)](https://community.hpe.com/t5/netservers/hp-powerwise-assistant-software/m-p/2859617/highlight/true) — discussion specifically concerning the PowerWise 1000 and Navigator S.02.05.
- [HPE Community — Where do I post regarding old products? (2004)](https://community.hpe.com/t5/servers-general/where-do-i-post-regarding-old-products/td-p/3174568) — historical HP support information about Navigator G.01.65 and the transfer of the PowerWise product line to APC.
- [HP NetServer Navigator CD — HP 5065-7470](https://community.hpe.com/t5/netservers/netserver-navigator-cd-part-no-5065-7470/td-p/3535925) — identification of the M.04.05 release.
- [HP/APC PowerWise Assistant Software — catalogue entry 59695954](https://www.tamayatech.com/parts.php?g=59695954) — supplementary search identifier.

## Preservation copies and contact

The original disc images are not included in this GitHub repository because of their size. The repository links to the public archive entries instead.

I have downloaded and retained local copies of the images listed above. If any of the archive entries disappear or the original links become unavailable, feel free to contact me. I may be able to provide a copy for historical preservation or research purposes, where redistribution is permitted.

**Contact:** Anton Lysenko — [alysenko4317@gmail.com](mailto:alysenko4317@gmail.com)

I would also be interested in hearing from anyone who has the original HP PowerWise Assistant media (5010-1721, D.01.00), Navigator G.01.65, Navigator S.02.05, or other archived PowerWise software, documentation, protocol information or firmware.

All original HP/APC software remains the property of its respective copyright holders. No ownership of the archived software is claimed by this project.

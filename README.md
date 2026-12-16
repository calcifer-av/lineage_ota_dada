# LineageOS 24.0 for the Xiaomi 15 (dada): releases and updates

Releases and the updater feed for calcifer-av's unofficial LineageOS 24.0 (Android 17) build for the Xiaomi 15
(`dada`), with root (SukiSU Nova, SUSFS, NoMount) built into the kernel. Download builds from
[Releases](../../releases). Build sources: [calcifer-av/lineage_manifest_dada](https://github.com/calcifer-av/lineage_manifest_dada).

The Updater in these builds reads `dada/gapps.json` (Google apps build) or `dada/vanilla.json` (no Google apps) from
this repository. Until a file exists, the Updater reports no updates for that flavour.

## Publishing a release

1. Attach the zip, the fastboot images, `SHA256SUMS` and the pinned `manifest.xml` to a release tagged
   `lineage-24.0-<date>`. GitHub release assets must be under 2 GiB.
2. After the zip downloads from its release link, generate the index on the build machine:
   `scripts/make-ota-json.sh <zip> <download-url> > dada/gapps.json` (from lineage_manifest_dada).
3. Add the notes to the top of `changelog.md`, then push.

Only zips signed with the same keys as the installed build install over it; the Updater and recovery reject others.

## Index format (LineageOS 24.0 Updater)

```json
[
    {
        "datetime": 1797400000,
        "files": [
            {
                "filename": "lineage-24.0-20261217-UNOFFICIAL-GAPPS-dada.zip",
                "os_patch_level": "2026-12-05",
                "os_sdk_level": 37,
                "sha256": "<sha256 of the zip>",
                "size": 2000000000,
                "url": "<direct https download URL>"
            }
        ],
        "type": "UNOFFICIAL",
        "version": "24.0"
    }
]
```

`datetime` is the zip's `post-timestamp`; the Updater only offers builds newer than the installed one, with the same
`version` and `type`.

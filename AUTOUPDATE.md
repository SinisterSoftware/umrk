# umrk Scoop bucket: automatic update policy

## Daily automation

`.github/workflows/update-bucket.yml` runs daily at 03:17 JST and can also
be started manually from GitHub Actions (`workflow_dispatch`).

It runs Scoop's `checkver.ps1` against every manifest:
1. `-Update` discovers newer versions and expands `autoupdate` URLs.
2. `-ForceUpdate` refreshes hashes even if the version did not change.
3. `autoupdate.hash.mode = download` asks Scoop to download the target
   asset and calculate its hash when the publisher has no checksum feed.
4. `typptx` uses its published `SHA256SUMS`; `arke` uses per-asset `.sha256`
   files.
5. JSON is parsed before changes are committed and pushed.

## Automated manifests

- Aseet
- RadiRec
- Arke
- DiskInfo
- HotKeysList
- LibreDWG
- memo
- rustyfiles
- Snapboard
- Apache Tika
- typptx
- xdoc2txt

## Intentionally pinned / requires manual review

- mapitool: Google Code Archive snapshot; no usable release/version feed.
- massren: upstream Windows binary releases were discontinued at v1.3.
- Stirling: Vector-hosted 1.31 is a legacy fixed release; no machine-readable
  upstream update feed was found.
- nkf: latest Windows release tag has a `-3` suffix, and the asset name in
  the existing manifest cannot safely be inferred from that tag. The old
  URL/hash is retained rather than creating a broken autoupdate URL.

## Notes

- A successful workflow run means all detected versions, expanded URLs,
  and hash calculations completed. A failed download/checkver stops the
  job before commit.
- Review the Actions log after the first manual run. Some publishers may
  block automated requests or change their download layout.
- The workflow commits directly to the default branch. The repository's
  Actions setting must allow GitHub Actions to create and approve commits.

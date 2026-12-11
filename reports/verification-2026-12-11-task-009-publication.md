# November 7 Pages deployment compared with the public site

On December 11, 2026, all 730 files in the November 7 deployment inventory matched their [public counterparts](https://internalforces.github.io/open-store-searcher/) by path, byte length and SHA-256. The files totaled 691,265,307 bytes. This completes the public-file comparison for AC-009-4.

## Evidence from the deployment

[Initial-import run 42342079496, attempt 1](https://github.com/internalforces/open-store-searcher/actions/runs/42342079496) prepared candidate `13562073013` at commit `492ac224d51846196d458f3816a726d65c7adbde`. The [protected deploy job](https://github.com/internalforces/open-store-searcher/actions/runs/42342079496/job/128317037092) succeeded at 2026-11-07T05:51:23Z. GitHub records deployment `7617206738` and success status `21636972545`.

| Object bound by the [prepare job](https://github.com/internalforces/open-store-searcher/actions/runs/42342079496/job/128311752375) | Bytes | SHA-256 |
|---|---:|---|
| Preparation record | 27,121 | `c88ef722aab157cb22bc51b315375b0cc0217caadc58013f3a703af2bdd5c393` |
| Canonical inventory | 140,218 | `69b23c73678b420febf3edfae23d8bd2dae780fd9cb6a9bcd4382d30a772b82a` |
| Original Pages tar | 691,834,880 | `40aeae77e3e1239b0edea68ce48a6f22d2d2da97af102076a4610f0ded685a5a` |

GitHub returned an empty artifact list for the run and HTTP 404 for both artifact IDs. Searches of accessible project storage and GitHub Releases found no archived copy of the deployed tar or its complete inventory. The prepare log retained the preparation record and run binding. The recovered preparation record matched its recorded digest.

## Inventory reconstruction and independent public readback

The November descriptor digest authenticated `release.json`, which supplied the manifest and baseline bindings. The authenticated manifest supplied the lengths and hashes for 723 data files. The four shell files came from the public HTML, its script and stylesheet references, and the worker referenced by the script. These seven top-level or shell entries and 723 data files were sorted by path and serialized with the [project inventory format](../src/pipeline/recovery-types.ts). The resulting bytes matched the inventory size and SHA-256 in the preparation record before the full readback began.

The [project reconciliation function](../src/pipeline/reconcile-publication.ts) ran with Node 24.19.0 from 08:59:42 to 09:00:39 KST on December 11. It performed 731 successful HTTPS GETs, comparing each decoded body with the authenticated inventory. The extra GET checked the descriptor again after every other file had passed. Both descriptor reads were 793 bytes with SHA-256 `f776fb12db07d1a282e2052fb05ac8d06bd67b99f65f4742e0ee169f4420e33d`.

The operator retained the canonical inventory, recovered preparation and run binding, public verification receipt, request counts and timestamps outside Git.

## Original tar reproduction and local restore — December 11

The [deployed packaging code](https://github.com/internalforces/open-store-searcher/blob/492ac224d51846196d458f3816a726d65c7adbde/scripts/initial-import-support.mjs#L226-L243) archived the site with this command, substituting the site and archive paths at runtime.

```sh
tar --dereference --hard-dereference --directory SITE -cf ARTIFACT_TAR --exclude=.git --exclude=.github .
```

All 730 input files were rechecked against the authenticated inventory. A retained local site supplied 726 matching files. Four files were fetched from the public site and verified. The experiment ran the recorded arguments with [GNU tar 1.35](https://formulae.brew.sh/formula/gnu-tar) on macOS arm64, using local filesystem metadata. The hosted build used Ubuntu 24.04.

| Raw tar | Bytes | SHA-256 |
|---|---:|---|
| [November 7 preparation-only run](https://github.com/internalforces/open-store-searcher/actions/runs/42339827690/job/128304823184) | 691,834,880 | `4490ce1dd05e9311410f4b55d94bc7a96ac23c66519a978acf8b4277ef5c5185` |
| [November 7 deployed run](https://github.com/internalforces/open-store-searcher/actions/runs/42342079496/job/128311752375) | 691,834,880 | `40aeae77e3e1239b0edea68ce48a6f22d2d2da97af102076a4610f0ded685a5a` |
| December 11 local repack | 691,834,880 | `5c9ae43fcdb8d8e0f1dc75467ec99205344cd807b2a1d4cb7b6b4f21c9dce287` |

Both hosted run bindings record the same commit and inventory digest. The command takes member order from directory traversal and includes filesystem timestamps, modes and ownership in tar headers. The inventory records file paths, lengths and content digests. The retained evidence lacks the exact header bytes and member order from the deployed tar. These inputs are insufficient to reproduce its SHA-256.

An independent tar reader matched all 730 regular members by length and hash and counted two directories. The project's [archive creator and restorer](../src/pipeline/recovery-archive.ts) then compressed and restored the local tar. Full directory verification matched the deployed inventory and the preparation record's complete publication identity. The diagnostic gzip is 199,779,121 bytes with SHA-256 `228eabe38013dbff6c4e15a5e408b8cf215a115e4e8d0502bf821332be6ed064`. The operator retained the gzip and local restore receipt outside Git. Production backup registration and hosted restoration remain open.

## Recovery decision

On December 11 the project lead selected recovery using the exact original Pages tar.
Check any recovered archive against the deployed tar length and SHA-256 above.
The [active task](../tasks/active.md) tracks the backup, asset verification, registry
adoption and protected restore in execution order.

## Search for the original on the Windows desktop

The [November 7 upload log](https://github.com/internalforces/open-store-searcher/actions/runs/42342079496/job/128311752375) identifies two separately downloadable ZIPs. The candidate ZIP contains the raw Pages tar.

| Artifact | Bytes | SHA-256 of ZIP |
|---|---:|---|
| `github-pages.zip` (`13562073013`) | 199,765,487 | `e4b698dca306e92187dbfba8ab9d232257a0a19d58dfb13665bf97729cdeb545` |
| `initial-import-metadata.zip` (`13562776891`) | 56,465 | `07a0312f6953ac7f96323024bf96569b2a830c94a221885911454540bbcde6e0` |

Read-only checks of accessible local and synced folders, archive member lists and download records found no matching candidate ZIP, raw tar or saved path.

The next search needs a specific saved filename, enclosing folder, or additional backup location. Offline storage was outside the search.

## Remaining acceptance

The [backup contract](../publication/README.md#exact-local-operator-contract) requires the original tar. Its bytes remain unavailable in the locations checked. TASK-009 stays active for durable backup, redownload verification, registry adoption and separately approved hosted restoration under AC-009-5. TASK-010's actual 30-day operation interval remains pending.

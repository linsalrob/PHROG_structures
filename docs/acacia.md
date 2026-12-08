# Serving the gallery assets from Acacia

The gallery's images and structures are served from a public, read-only bucket on Pawsey's
Acacia object store. GitHub Pages serves only the front end: `index.html`, `manifest.json`,
`images/not_available.png` and the oligomer metrics summary in `metrics/` (see
[Oligomer prediction metrics](#oligomer-prediction-metrics)).
Without `metrics/` the front end is about 350 KB. Before this change,
GitHub Pages served the images from the repository, and production's Pages artifact was 3.56 GB.
That was enough for deploys to time out (production run
[42740727687](https://github.com/linsalrob/PHROG_structures/actions/runs/42740727687),
2026-11-10).

## Where things are

| | |
|---|---|
| Public bucket | `phrogstructures-public` (rclone remote `A18`) |
| Public URL | `https://projects.pawsey.org.au/phrogstructures-public/<key>` |
| Object keys | the repository paths, e.g. `png/phrog_005/phrog_00505.png`, `oligomer_pdb/phrog_005/phrog_00505.pdb.gz`, `montage/phrog_005_montage.png` |
| Checksums | `SHA256SUMS` at the bucket root |
| Index used by the site | `manifest.json` in this repository |
| Source bucket | `phrogstructures` (private, unchanged) |

The site builds every asset URL from `ASSET_BASE` in `index.html`, so moving the bucket
means changing that one line.

The bucket is publicly readable through a bucket policy (see below), not through `rclone link`
URLs, which expire after at most seven days.

## How the bucket was built and checked (2026-11-10)

The counts and checks below are also in [`audit-2026-11-10.json`](audit-2026-11-10.json).

The reference is the production branch `linsalrob/PHROG_structures@oligomers`, commit
`f450191`. Its file list (paths, sizes and git blob hashes) and its git-lfs pointers (SHA-256
OIDs and sizes) were read through the GitHub API and a partial clone of blobs under 1 KB. No
git-lfs content was downloaded from GitHub.

1. **Reconcile.** Every production asset was matched with an object in the private
   `phrogstructures` bucket by path and size. The oligomer folders there follow no single
   naming rule (`phrog_00011/`, `phrog_00100/` holding `phrog_01000`–`01009`, `phrog_3.2/`),
   but every oligomer filename is unique, so oligomers were matched by filename.
2. **Checksum.** All 130,362 matched objects were downloaded from Acacia and hashed: `.pdb.gz`
   files against their git-lfs SHA-256 OIDs, PNGs against their git blob SHA-1s. There were no
   mismatches.
3. **Copy.** Only verified objects were copied, server side, into `phrogstructures-public` at
   their production paths. Oligomer objects were regrouped into `phrog_NNN/` folders.
4. **Fill gaps.** Three directories were missing or out of date in `phrogstructures` and were
   uploaded from a hash-checked sparse checkout of production:
   - `montage/`: 389 files. The bucket held the version from commit `3e8fea0`; production
     replaced it in `23c33b6`.
   - `oligomer_montage/`: 389 files, missing.
   - `oligomer_thumbnails/`: 6,900 files, missing.
5. **Final check.** The bucket listing was compared with the expected file set, using each
   object's size and MD5 ETag. `SHA256SUMS` was written from the verified hashes.

Some objects in `phrogstructures` were not copied: `.git/` (a 6.6 GB copy of an old checkout,
including its git-lfs store), `cxc/` (ChimeraX scripts), `pngc/` (a duplicate of `png/`) and
the root files.

### Contents

| Directory | Files | Size |
|---|---:|---:|
| `pdb/` | 38,853 | 926 MB |
| `png/` | 38,853 | 1,796 MB |
| `thumbnails/` | 38,853 | 222 MB |
| `montage/` | 389 | 702 MB |
| `oligomer_pdb/` | 6,902 | 444 MB |
| `oligomer_png/` | 6,902 | 651 MB |
| `oligomer_thumbnails/` | 6,901 | 59 MB |
| `oligomer_montage/` | 389 | 190 MB |

### Exceptions

- **`phrog_00003` (oligomer).** In production its PNG is filed in a stray folder,
  `oligomer_png/phrog_3.2/`, and it has no thumbnail, so the gallery never showed it. The
  public bucket also has the PNG at `oligomer_png/phrog_000/phrog_00003.png`. A thumbnail
  was made with `magick <png> -resize 100x100 <thumbnail>`, the method in `DEVELOPER.md`.
  Rebuilding an existing thumbnail (`phrog_00006`) this way reproduced it exactly.
- **`phrog_25222` (oligomer).** It has a structure but no PNG or thumbnail, in production or on
  Acacia. The gallery says so and still offers the download.

## Public read access

The policy is the one in Pawsey's
[pshell and S3 remotes](https://pawsey.atlassian.net/wiki/spaces/US/pages/51926450/pshell%2Band%2BS3%2Bremotes)
guide (Example 4). It grants anonymous `s3:GetObject` and `s3:ListBucket` on this bucket only.
Writes and deletes still need the owner's keys. It was applied on 2026-11-10 and checked
anonymously with `curl`:

| Check | Result |
|---|---|
| GET of 10 sample objects (monomer and oligomer `.pdb.gz`, PNGs, thumbnails, montages, both `phrog_00003` fixes, `phrog_25222`) | 200; all match `SHA256SUMS` |
| Content types | `image/png`, `application/gzip` |
| PUT of a new key | 403 |
| DELETE of a key that does not exist | 403 |
| LIST of the bucket | 403. Acacia does not honour `s3:ListBucket` for anonymous users, so the README uses `SHA256SUMS` as the file list. |
| Source bucket `phrogstructures` | still 403 |

```
module load pshell/1.2.2
pshell
remote acacia s3 https://projects.pawsey.org.au
login                                    # Acacia access and secret key
policy phrogstructures-public +r *
info phrogstructures-public
```

To withdraw public access: `policy phrogstructures-public - *`.

Plain `<img>` tags and download links do not need CORS. The bucket sends no CORS headers, so the
site's scripted requests (`manifest.json` and `metrics/*.json`) are all for files on Pages, on the
same origin.

## Adding or changing assets

1. Upload new or changed files to `phrogstructures-public` at their repository paths, e.g.
   `rclone copy png/phrog_389 A18:phrogstructures-public/png/phrog_389`.
2. Regenerate the manifest and commit it:
   ```
   rclone lsf -R --files-only A18:phrogstructures-public > listing.txt
   scripts/build_manifest.py listing.txt > manifest.json
   ```
3. Add the new files' checksums to `SHA256SUMS` and upload it.
4. If the PHROG range grows past `phrog_388`, update `NGROUPS` and `MAX_PHROG` in `index.html`.
   Also update `NGROUPS` in `scripts/build_manifest.py`.

## Oligomer prediction metrics

Each PHROG's page shows the confidence metrics of its predicted oligomers: one row per
stoichiometry (2–10 subunits), from the rank 1 model, with the assigned stoichiometry highlighted.
A row expands to show ranks 2–5. PHROGs assigned as monomers have no oligomer structure, but
their metrics are still shown, as the evidence for that assignment.

The source is Susie Grigson's per-PHROG pickles (shared on Google Drive, 2026-11-15; 22,554
PHROGs, all 6,902 oligomers among them). `scripts/build_metrics.py` reads them with a restricted
unpickler that accepts only numpy floats. The assigned stoichiometry is the number of chains in
the PHROG's oligomer structure, and that structure is the rank 1 model of it; PHROGs with metrics
but no oligomer structure were assigned as monomers.

| Output | Where | Contents |
|---|---|---|
| `metrics/phrog_NNN.json` | this repository, deployed to Pages | rank 1: ipTM, pTM, pDockQ2 and avgif_pae (each averaged over chains), mean pLDDT |
| `metrics/ranks/phrog_NNN.json` | this repository, deployed to Pages | the same for ranks 2–5, fetched only when a row is expanded |
| `metrics/phrog_NNN/phrog_NNNNN.json` | `phrogstructures-public` | every metric for every rank, including per-chain values and contact counts, rounded to 4 decimal places; linked from each PHROG's page |

The summary files are served from Pages because the bucket sends no CORS headers. Max PAE is in
the full files only: it is about 31.4 Å for nearly every model.

`avgif_pae` is not a distance. It is the normalised interface PAE that pDockQ2 is built from: for
each chain, the mean of 1/(1+(PAE/10 Å)²) over residue pairs whose CA atoms are within 8 Å across
its interfaces, so it runs from 0 to 1 and higher is better. Susie computes it with
`calc_pdockq2` in [phlegm `src/metrics.py`](https://github.com/susiegriggo/phlegm/blob/main/src/metrics.py),
which is the Elofsson lab's [`pdockq2.py`](https://gitlab.com/ElofssonLab/afm-benchmark/-/blob/main/src/pdockq2.py)
reading ColabFold's score JSON instead of an AlphaFold pickle. Recomputing it that way from the
ColabFold outputs of the 2026-11-22 rerun reproduced every value in her pickles exactly. The site
shows it as "Interface PAE score".

To rebuild after new predictions:

```
rclone copy GoogleDrive: raw_pkl --drive-root-folder-id <folder id>
rclone copy A18:phrogstructures-public/oligomer_pdb oligomer_pdb
scripts/build_metrics.py raw_pkl oligomer_pdb --site metrics --full full
rclone copy full A18:phrogstructures-public/metrics
```

Then add the full files' checksums to `SHA256SUMS`, upload it, and commit `metrics/`.

**Dev builds a subset.** To keep its Pages deploy small, PHROG_structures_dev holds metrics for
four groups only, built with `--groups 0,5,100,252` (255 PHROGs: oligomers, monomer-assigned
PHROGs, PHROGs without metrics, and `phrog_25222`, which has no image); the site summary is
about 340 KB. On 2026-11-17 the full files for those 255 PHROGs were uploaded to `metrics/` in
the bucket and added to `SHA256SUMS` (now 138,297 lines). Production needs a build of every
group (about 6 MB of rank 1 and 24 MB of ranks 2–5 for Pages, and about 800 MB of full files for
the bucket) before its `metrics/` is pushed.

### Rerun of 7 PHROGs (2026-12-07)

Susie reran 7 PHROGs with ColabFold 1.6.1 (alphafold2_multimer_v3, 5 models, 3 recycles, seed
0) and shared the outputs as `colabfold_clean.zip`. Their rank 1 models replaced the earlier
ones: 1116 (now a 5-mer, was 4), 1194, 10081, 11184, 11343, 11379 (now a 6-mer, was 7) and
33291. The original runs of the 10081 7-mer and 11343 6-mer gave degenerate models (ipTM ≈ 1.0
with pDockQ2 ≈ 0.01) because of a bfloat16 numerical failure; they were rerun with bf16 off.

- **Images:** the new structures were rendered on Gadi with ChimeraX 1.7.1 using the recipe in
  `DEVELOPER.md`. A render of an unchanged oligomer (`phrog_01103`) matched the live image pixel
  for pixel.
- **Thumbnails:** made with ImageMagick as in `DEVELOPER.md`.
- **Montages:** the live montages' label font is not installed anywhere we have, so the 5
  affected group montages were rebuilt with `montage.slurm`'s command and the label rows copied
  from the old montage. Rebuilt from the old images, this reproduces all 5 live montages exactly.
- **Metrics:** the pickles were regenerated with phlegm's `extract_metrics.py` and
  `src/metrics.py` (commit `49e438d`, unmodified). Every value outside the two reruns matched
  Susie's pickles exactly.

The 33 changed objects were replaced in `phrogstructures-public` and `SHA256SUMS` updated. In
`phrogstructures`, only the public-layout copies (`oligomer_thumbnails/`, `oligomer_montage/`,
`metrics/`) were replaced. The source-layout `oligomer_pdb/` and `oligomer_png/` there were left
as they were. The new and replaced files, the clean zip and the regenerated pickles are kept
under `rerun_swap_2026-12-05/` and `metrics_pkl_clean_2026-12-05/`.

## GitHub Pages deployment

`.github/workflows/pages.yml` runs `npm test` and then `scripts/stage_site.sh`. The script
copies an allowlist of files into `_site/`. It fails if the result is larger than 40 MB, or
contains PNG, PDB or `.gz` files outside `images/`, or contains git-lfs pointers. On a push to
`main` (in both repositories), `_site/` is deployed with `actions/deploy-pages`. Pull requests run only the build and checks.

The checkout is sparse and blobless, so CI fetches only the front end even if a branch holds
data directories.

This requires **Settings → Pages → Source = GitHub Actions**. With "Deploy from a branch",
GitHub publishes the whole branch.

## git-lfs

PHROG_structures_dev no longer uses git-lfs. After the Acacia-backed site was checked in a
browser (2026-11-10: images load from `projects.pawsey.org.au`), its sample data directories
and `.gitattributes` rules were removed. Earlier commits still point at their LFS objects, so
this does not by itself reduce GitHub LFS storage; that needs the objects deleted on GitHub.
Two objects (73 KB, the `phrog_00101.pdb.gz` samples under `pdb/` and `oligomer_pdb/`) are
still stored. Only GitHub Support can delete them, short of deleting the repository.

## Production cutover (2026-11-10)

Production was moved over in two stages.

1. **Front end.** `index.html`, `manifest.json`, the tests, scripts, docs and
   `.github/workflows/pages.yml` (with `main` replaced by `oligomers`) were copied to
   `oligomers` with `scripts/push_to_branch.sh`, and Settings → Pages → Source was set to GitHub
   Actions. The first deploy published 349,782 bytes.
2. **Data and git-lfs removed.** GitHub frees LFS storage only when a repository is deleted, so:
   - the old repository was renamed to `linsalrob/PHROG_structures_archive` and archived
     (deleted on 2026-12-08, see below). It kept the full history, the data directories, every LFS object, the
     stars, the `Vini2` fork and the Zenodo webhook;
   - its history was rewritten with `git filter-repo --refs main..oligomers --invert-paths
     --prune-empty never` (paths `png/`, `thumbnails/`, `pdb/`, `montage/`, the four
     `oligomer_*` directories and `.gitattributes`). All 2,033 commits, authors, dates and
     messages are kept; `main` (`494c4e3`) and tag `v0.1` (`2656b5e`) are unchanged, with their
     signatures. The tip tree is identical to the archive's apart from the data. The repository
     is 1.7 MB instead of 6.7 GB plus about 1.4 GB of LFS objects;
   - `main`, `oligomers` and `v0.1` were pushed to a new `linsalrob/PHROG_structures`. The
     `v0.1` release was recreated, and Pages deploys from `oligomers` through the workflow
     (the `github-pages` environment allows `oligomers`).

On 2026-12-07 production `main` was fast-forwarded to `oligomers` (`c73f952`), the workflow
was switched to deploy from `main` (`9644e24`), and `oligomers` was deleted. Production's
`pages.yml` is now identical to this repository's.

The archive was deleted on 2026-12-08, after the Zenodo dataset below was published. That
removed its LFS objects; the monthly LFS figure resets on the first of the following month. The
Zenodo GitHub integration was enabled on the new repository for v0.2, which got a new concept DOI
(see `CITATION.cff`).

**No rollback.** With the archive deleted, the old site and earlier versions of files are gone.
The current data are in `phrogstructures-public`, the private `phrogstructures` bucket and the
Zenodo dataset below.

### Zenodo dataset (2026-12-07)

Before the archive was deleted, the whole public bucket was deposited on Zenodo as a dataset,
CC-BY-4.0: [doi:10.5281/zenodo.24912351](https://doi.org/10.5281/zenodo.24912351) (concept DOI
for all versions [10.5281/zenodo.24912350](https://doi.org/10.5281/zenodo.24912350)). It holds
one tarball per top-level directory (`pdb.tar`, `png.tar`, ..., `metrics.tar.gz`), the bucket's
`SHA256SUMS`, checksums of the tarballs and a README; 13 files, 5.29 GB. The tarballs were
built from a full copy of the bucket that was checked against `SHA256SUMS` (160,597 objects), and
each upload was checked against Zenodo's MD5. Zenodo accepted uploads at only about 200 KB/s per
connection, so the 5.3 GB took about 12 hours; upload several files in parallel next time. The
software record (this repository's releases) is
[10.5281/zenodo.24911906](https://doi.org/10.5281/zenodo.24911906). To add a new data version,
use "New version" on the dataset record, so it keeps the same concept DOI.

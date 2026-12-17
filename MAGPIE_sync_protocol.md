# MAGPIE – sync protocol between Claude sessions

*For the Claude Code session on lofar10 (data reduction) and the cloud session that keeps Notion up to date. Read it at the start of every MAGPIE session on lofar10.*

## Roles
- **lofar10 session (VS Code):** downloads, calibrates (MEPI), self-calibrates, images, runs QA and measurements. It reports what it did. It does not edit the Notion project pages.
- **Cloud session + daily sync task:** reads the reports and updates the Notion databases (Scheduling blocks, Galaxy groups) and the MAGPIE page. It does not touch data on lofar10.
- **Thomas** decides anything marked "Needs decision".

## Channel 1 – GitHub repo `TPasini/MAGPIE-status` (private)
Clone on lofar10, e.g. `/iranet/groups/ulu/t.pasini/MAGPIE/status-repo`.

```
STATUS.md            # short human summary, overwritten at each update
status/blocks.csv    # one row per scheduling block (pilot + MAGPIE)
status/groups.csv    # one row per (group, band)
log/YYYY-MM-DD.md    # what was done that day, appended
```

`status/blocks.csv` header:
```
block,band,sb_id,capture_block_id,obs_date,state,data_path,notes
```
- `block`: e.g. `MAGPIE_L_01` or `Pilot L_RA10`, exactly as in Notion.
- `state`: one of `Draft (OPT)`, `Submitted`, `Observed`, `Downloaded`, `Calibrated`, `Imaged`, `QA done`, `Failed / re-observe`.

`status/groups.csv` header:
```
group,band,status,rms_uJy_beam,central_agn,morphology,polarised,notes
```
- `group`: eRASS1 name, e.g. `J141834.6-27`.
- `band`: `L` or `UHF`.
- `status`: one of `Not observed`, `Observed`, `Calibrated`, `Imaged`, `Done`, `Problem`.
- `central_agn`: `TBD`, `Detected` or `Upper limit`.
- `morphology`: any of `Compact`, `Jets/lobes`, `Extended/diffuse`, `Remnant/filaments`, `Bent/head-tail`, separated by `;`.
- `polarised`: `TBD`, `Yes` or `No`.

**Rules**
- Commit and push at the end of every working chunk. The commit message is a one-line summary.
- **Never put rdb links or tokens, passwords, or data files in the repo.** Paths to data on lofar10 are fine.
- Numbers must come from files or measurements, never estimated. State the convention when relevant: S ∝ ν^α with α < 0; H0 = 70, Ωm = 0.3.

## Figures (one "who is who" image per group)
Every group gets at least one image in its Notion page, so it can be recognised at a glance.

Files go in `figures/` in the repo, named `<group>_<kind>.png` with `<group>` the eRASS1 name:
- `overlay` (**required** once a group is Imaged): radio emission on the DESI Legacy Survey optical image (DR10, or DSS where not covered), field ~2×LLS or at least 6′. Label the BGG and any other relevant galaxy, show the beam and a scale bar in kpc (H0 = 70, Ωm = 0.3).
- `UHF`, `L` or `UHF_L` (optional): the radio images alone, with rms and beam stated in the caption.
- `spix` (optional): spectral index map, S ∝ ν^α with α < 0, with its error map if available.
- `preselfcal_<BAND>` (**required** for every MAGPIE target once its MEPI per-target MS exists): Stokes I quick-look of the MEPI-calibrated MS, before any self-calibration.
- `selfcal_<BAND>` (**required** after facetselfcal): the same image made from the self-calibrated MS in `targets/<TARGET>/<BAND>band/`.
  The two must be made identically (same WSClean parameters, image size, cell, weighting, colour scale and stretch) so the improvement can be judged by eye; the caption gives rms, peak, dynamic range (peak/rms) and beam.
  Imaging (Thomas, 2026-12-17): WSClean with the parameters of the final facetselfcal image (config/facetselfcal_pilot_reference_full_config.txt: robust -0.5, multiscale, 12 channels-out, uv-min 80 lambda). PNG with two panels at the same colour scale: zoom on the group (~2xR500) and the full primary-beam field. On Notion they go side by side under `## Images` of the group page, pre-selfcal first.

Rules:
- PNG, ≤ 1 MB each (quantise or downsample if needed), made only from final images. These are quick-look figures, not data: never put FITS or tables in the repo.
- Each new figure is listed in `figures/index.csv`:
  ```
  group,file,caption,source,notion_uploaded_utc
  ```
  `source` is `lofar10 <date>` or the paper reference; `notion_uploaded_utc` is empty until it is on Notion.
- **Upload to Notion: the lofar10 session does it**, because the cloud workspace cannot reach the Notion file-upload endpoint. Use the Notion MCP `notion-create-file-upload`, POST the file with curl, then add it to the group's page (Galaxy groups DB) under a `## Images` heading, with the caption underneath. Then fill `notion_uploaded_utc` and push.
- The daily cloud sync lists in "Reduction status" every row of `figures/index.csv` whose `notion_uploaded_utc` is empty, and every Imaged/Done group that has no `overlay`.

## Channel 2 – Notion "MAGPIE log" database
Data source: `collection://42730d66-7091-81b9-92d5-000bcd9478d4`, under the page "MAGPIE · MeerKAT Large Programme 2026".

For each meaningful event, add one row (only if the Notion connector is available in this session):

| Property | Value |
|---|---|
| Entry | one-line title, e.g. "L_03 calibrated with MEPI" |
| Date | today |
| Source | `lofar10` |
| Step | Download, Calibration (MEPI), Self-cal, Imaging, QA, Polarisation, Science, Pipeline/code or Other |
| Status | Done, In progress, Problem or Needs decision |
| Blocks / Groups | relations to the Scheduling blocks / Galaxy groups rows, if you can resolve them; otherwise write the names in Details |
| Details | numbers (rms, fluxes, flags), problems, decisions needed |
| Files | paths on lofar10 |
| GitHub ref | commit hash of the matching push |
| Synced | leave **unchecked**: the daily sync checks it |

Other Notion IDs:
- Scheduling blocks: `collection://42430d66-7091-814a-aca1-000b4bbfa743`
- Galaxy groups: `collection://42430d66-7091-813a-8dc0-000b4583d208`

## Setup on lofar10 (once)
1. `git clone git@github.com:TPasini/MAGPIE-status.git` (or HTTPS with a fine-grained token limited to that repo).
2. Notion connector for Claude Code: `claude mcp add --transport http notion https://mcp.notion.com/mcp`, then `/mcp` inside Claude Code to authenticate. Open the URL it prints in a local browser.
3. Make Claude Code read this file at the start of MAGPIE sessions: put it in the repo and reference it from `CLAUDE.md` in the MAGPIE working directory.

If the Notion connector cannot be set up on lofar10, GitHub alone is enough: the daily sync reads the repo too.

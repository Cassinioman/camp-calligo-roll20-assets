# Camp Cryptid Merit Badge Asset Pack

This pack maps the **137 Merit Badges used by Camp Cryptid v128** to SVG artwork collected in the public `jbyerline/BSA-Meritbadge-SVGs` repository.

## Recommended destination

Upload the downloaded files to:

```text
assets/merit-badges/
```

The filenames intentionally use the **Camp Cryptid badge keys** (`american_business.svg`, `first_aid.svg`, etc.) instead of the source repository's mixed CamelCase filenames. This makes the Roll20 integration stable and predictable.

The current Camp Cryptid stylesheet already references assets hosted from `Cassinioman/camp-calligo-roll20-assets`, so that repository is a natural destination if that is the GitHub repo you intend to keep using.

## Easiest way to get all 137 images

### Windows
Run:

```powershell
./download_merit_badges.ps1
```

### Python
Run:

```bash
python download_merit_badges.py
```

### macOS/Linux
Run:

```bash
bash download_merit_badges.sh
```

All three place the actual SVG files into `assets/merit-badges/`.

## GitHub-only option

If you do not want to download them locally, upload these files to your repository root:

- `download_merit_badges.py`
- `.github/workflows/fetch-merit-badges.yml`

Then open **Actions → Fetch Camp Cryptid Merit Badge Assets → Run workflow**. The workflow downloads the 137 SVGs and commits `assets/merit-badges/` back into your repository.

## Mapping files

- `merit_badges_manifest.csv` — human-friendly list of all 137 badges, source files, destination filenames, and URLs.
- `merit_badges_manifest.json` — same mapping for code/tools.
- `badge_image_map.json` / `badge_image_map.js` — direct `badge_key → asset path` mapping for the Roll20 sheet.
- `badge_image_variables.css` — generated CSS custom-property list.
- `github_upload_list.txt` — exact 137 destination paths expected in GitHub.
- `preview.html` — visual local gallery after the SVGs have been fetched.

## Name mismatches handled

Camp Cryptid deliberately uses a few names that differ from the source artwork filenames. The manifest already resolves them:

- Archeology → `Archaeology.svg`
- Communication → `Communications.svg`
- Disability Awareness → `DisabilitiesAwareness.svg`
- Health Care Professions → `HealthcareProfessions.svg`
- Mammal Studies → `MammalStudy.svg`
- Railroad → `Railroading.svg`

Do **not** rename the source list by hand; the downloader saves everything to the correct Camp Cryptid key automatically.

## Artwork source / rights note

The source repository states that it collected the badge artwork from Scouting.org and that the repository maintainer does not own the artwork. These are Scouting America/BSA insignia designs, so keeping the source attribution and checking the terms that apply to your intended public redistribution is recommended.

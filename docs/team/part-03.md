# Part 3 — Destination Discovery & Maps

This is an assigned module package extracted from the existing BanglaVoyage source
snapshot at commit `01fb0ebb9ef3cab0359c361ec90b4a7bcebd2e24` (https://github.com/diprosayed/BanglaVoyage).
It is not a standalone app, and importing it is not evidence of original authorship.
Review and test the assigned code and make genuine improvements yourself before
committing; credit the original shared project and record your own contributions.

## Assigned scope
- Home page, destination search and filters, district and destination details
- Map page and Leaflet component
- Tourist spot data sources, picture update mappings, photo credits and destination photos

## Before pushing

- The team creates **one new empty GitHub repository** and the owner invites all
  four members as collaborators (Settings → Collaborators).
- Push the parts in order 1, 2, 3, 4 so the shared foundation exists first.
- Each member uses their own signed-in GitHub account and their own verified Git
  name/email. Do not share passwords or tokens. Run `gh auth status` if using
  GitHub CLI; authenticate yourself if necessary.
- Keep the ZIP file outside the repository (e.g. Downloads). These packages contain
  relative paths starting at the project root. They do not contain .git history,
  credentials, actual SQLite databases, or node_modules.

## Windows PowerShell

For the first member, clone the empty team repository. For subsequent members,
clone after the previous part has been merged. Replace the URL placeholder with
the team's new repo URL.

```powershell
git clone https://github.com/OWNER/NEW-REPOSITORY.git
cd NEW-REPOSITORY
git status
Expand-Archive -Path "$HOME\Downloads\BanglaVoyage_Part_03_Destination_Discovery.zip" -DestinationPath .
git status
```

If a folder already exists, pull main before extraction instead of cloning again.
No source file in your archive duplicates a source file in another part.
After checking the changes and performing your own work:

```powershell
git add -A
git diff --cached --stat
git commit -m "Import and review part 3: Destination Discovery & Maps"
git push origin main
```

Only use a commit message that describes what you actually performed. If main is
protected, create a feature branch, push it and open a pull request instead.
Use your own verified account and check your GitHub commit association.

## After ALL FOUR packages have been combined

Run these from the repository root:
```powershell
npm ci
Copy-Item .env.example .env
npm run db:setup
npm test
npm run build
npm run dev
```
Set the private JWT_SECRET and any optional demo account passwords locally in
.env. Never commit .env or the SQLite data file. Do not overwrite an existing
.env file. The application uses localhost:3000 by default.

## Original files included (329)

- `docs/photo-review.csv`
- `public/assets/aistudio/Bangladesh_Tourist_Places_4c5a2373.csv`
- `public/assets/aistudio/bangladesh_tourist_spots_be83de83.json`
- `public/images/admin-import/dest-16.webp`
- `public/images/admin-import/dest-54.webp`
- `public/images/admin-import/dest-csv-13.webp`
- `public/images/admin-import/dest-csv-148.webp`
- `public/images/admin-import/dest-csv-149.webp`
- `public/images/admin-import/dest-csv-15.webp`
- `public/images/admin-import/dest-csv-16.webp`
- `public/images/admin-import/dest-csv-162.webp`
- `public/images/admin-import/dest-csv-163.webp`
- `public/images/admin-import/dest-csv-164.webp`
- `public/images/admin-import/dest-csv-167.webp`
- `public/images/admin-import/dest-csv-168.webp`
- `public/images/admin-import/dest-csv-169.webp`
- `public/images/admin-import/dest-csv-17.webp`
- `public/images/admin-import/dest-csv-172.webp`
- `public/images/admin-import/dest-csv-173.webp`
- `public/images/admin-import/dest-csv-175.webp`
- `public/images/admin-import/dest-csv-176.webp`
- `public/images/admin-import/dest-csv-182.webp`
- `public/images/admin-import/dest-csv-194.webp`
- `public/images/admin-import/dest-csv-195.webp`
- `public/images/admin-import/dest-csv-198.webp`
- `public/images/admin-import/dest-csv-20.webp`
- `public/images/admin-import/dest-csv-204.webp`
- `public/images/admin-import/dest-csv-211.webp`
- `public/images/admin-import/dest-csv-212.webp`
- `public/images/admin-import/dest-csv-219.webp`
- `public/images/admin-import/dest-csv-22.webp`
- `public/images/admin-import/dest-csv-225.webp`
- `public/images/admin-import/dest-csv-227.webp`
- `public/images/admin-import/dest-csv-228.webp`
- `public/images/admin-import/dest-csv-23.webp`
- `public/images/admin-import/dest-csv-231.webp`
- `public/images/admin-import/dest-csv-233.webp`
- `public/images/admin-import/dest-csv-236.webp`
- `public/images/admin-import/dest-csv-237.webp`
- `public/images/admin-import/dest-csv-238.webp`
- `public/images/admin-import/dest-csv-24.webp`
- `public/images/admin-import/dest-csv-241.webp`
- `public/images/admin-import/dest-csv-242.webp`
- `public/images/admin-import/dest-csv-25.webp`
- `public/images/admin-import/dest-csv-29.webp`
- `public/images/admin-import/dest-csv-32.webp`
- `public/images/admin-import/dest-csv-33.webp`
- `public/images/admin-import/dest-csv-34.webp`
- `public/images/admin-import/dest-csv-35.webp`
- `public/images/admin-import/dest-csv-36.webp`
- `public/images/admin-import/dest-csv-38.webp`
- `public/images/admin-import/dest-csv-41.webp`
- `public/images/admin-import/dest-csv-61.webp`
- `public/images/admin-import/dest-csv-79.webp`
- `public/images/admin-import/dest-csv-80.webp`
- `public/images/admin-import/dest-csv-84.webp`
- `public/images/admin-import/dest-csv-87.webp`
- `public/images/admin-import/dest-csv-91.webp`
- `public/images/admin-import/dest-csv-92.webp`
- `public/images/admin-import/dest-csv-94.webp`
- `public/images/admin-import/dest-csv-95.webp`
- `public/images/admin-import/dest-csv-98.webp`
- `public/images/places/dest-1.webp`
- `public/images/places/dest-10.webp`
- `public/images/places/dest-11.webp`
- `public/images/places/dest-12.webp`
- `public/images/places/dest-13-ceramic.webp`
- `public/images/places/dest-14.webp`
- `public/images/places/dest-15.webp`
- `public/images/places/dest-16.webp`
- `public/images/places/dest-17.webp`
- `public/images/places/dest-18-chosen.webp`
- `public/images/places/dest-19.webp`
- `public/images/places/dest-2.webp`
- `public/images/places/dest-20.webp`
- `public/images/places/dest-21.webp`
- `public/images/places/dest-22.webp`
- `public/images/places/dest-23-chosen.webp`
- `public/images/places/dest-24.webp`
- `public/images/places/dest-25.webp`
- `public/images/places/dest-26.webp`
- `public/images/places/dest-27.webp`
- `public/images/places/dest-28.webp`
- `public/images/places/dest-29.webp`
- `public/images/places/dest-3.webp`
- `public/images/places/dest-30.webp`
- `public/images/places/dest-31.webp`
- `public/images/places/dest-32.webp`
- `public/images/places/dest-33.webp`
- `public/images/places/dest-34.webp`
- `public/images/places/dest-35.webp`
- `public/images/places/dest-36.webp`
- `public/images/places/dest-37.webp`
- `public/images/places/dest-38.webp`
- `public/images/places/dest-39.webp`
- `public/images/places/dest-4.webp`
- `public/images/places/dest-40.webp`
- `public/images/places/dest-41.webp`
- `public/images/places/dest-42.webp`
- `public/images/places/dest-43.webp`
- `public/images/places/dest-44.webp`
- `public/images/places/dest-45.webp`
- `public/images/places/dest-46.webp`
- `public/images/places/dest-47.webp`
- `public/images/places/dest-48.webp`
- `public/images/places/dest-49.webp`
- `public/images/places/dest-5.webp`
- `public/images/places/dest-50-chosen.webp`
- `public/images/places/dest-51.webp`
- `public/images/places/dest-52.webp`
- `public/images/places/dest-53.webp`
- `public/images/places/dest-6.webp`
- `public/images/places/dest-7.webp`
- `public/images/places/dest-8.webp`
- `public/images/places/dest-9.webp`
- `public/images/places/dest-csv-10.webp`
- `public/images/places/dest-csv-100-verified.webp`
- `public/images/places/dest-csv-102-updated.webp`
- `public/images/places/dest-csv-103.webp`
- `public/images/places/dest-csv-104.webp`
- `public/images/places/dest-csv-107.webp`
- `public/images/places/dest-csv-108.webp`
- `public/images/places/dest-csv-11.webp`
- `public/images/places/dest-csv-110.webp`
- `public/images/places/dest-csv-111.webp`
- `public/images/places/dest-csv-113.webp`
- `public/images/places/dest-csv-115.webp`
- `public/images/places/dest-csv-116.webp`
- `public/images/places/dest-csv-117.webp`
- `public/images/places/dest-csv-120.webp`
- `public/images/places/dest-csv-123.webp`
- `public/images/places/dest-csv-124.webp`
- `public/images/places/dest-csv-127.webp`
- `public/images/places/dest-csv-129.webp`
- `public/images/places/dest-csv-130.webp`
- `public/images/places/dest-csv-133.webp`
- `public/images/places/dest-csv-134.webp`
- `public/images/places/dest-csv-135-chosen.webp`
- `public/images/places/dest-csv-137.webp`
- `public/images/places/dest-csv-139-chosen.webp`
- `public/images/places/dest-csv-14.webp`
- `public/images/places/dest-csv-143.webp`
- `public/images/places/dest-csv-144.webp`
- `public/images/places/dest-csv-145.webp`
- `public/images/places/dest-csv-149-last.webp`
- `public/images/places/dest-csv-15.webp`
- `public/images/places/dest-csv-153-verified.webp`
- `public/images/places/dest-csv-155.webp`
- `public/images/places/dest-csv-156-last.webp`
- `public/images/places/dest-csv-157.webp`
- `public/images/places/dest-csv-158.webp`
- `public/images/places/dest-csv-159.webp`
- `public/images/places/dest-csv-16-updated.webp`
- `public/images/places/dest-csv-160-last.webp`
- `public/images/places/dest-csv-165.webp`
- `public/images/places/dest-csv-168.webp`
- `public/images/places/dest-csv-171.webp`
- `public/images/places/dest-csv-174-verified.webp`
- `public/images/places/dest-csv-181.webp`
- `public/images/places/dest-csv-183.webp`
- `public/images/places/dest-csv-184.webp`
- `public/images/places/dest-csv-188.webp`
- `public/images/places/dest-csv-189.webp`
- `public/images/places/dest-csv-19.webp`
- `public/images/places/dest-csv-191.webp`
- `public/images/places/dest-csv-192.webp`
- `public/images/places/dest-csv-193.webp`
- `public/images/places/dest-csv-199.webp`
- `public/images/places/dest-csv-20.webp`
- `public/images/places/dest-csv-200.webp`
- `public/images/places/dest-csv-202-verified.webp`
- `public/images/places/dest-csv-203.webp`
- `public/images/places/dest-csv-206.webp`
- `public/images/places/dest-csv-207.webp`
- `public/images/places/dest-csv-208.webp`
- `public/images/places/dest-csv-209.webp`
- `public/images/places/dest-csv-21.webp`
- `public/images/places/dest-csv-214.webp`
- `public/images/places/dest-csv-215.webp`
- `public/images/places/dest-csv-217.webp`
- `public/images/places/dest-csv-218.webp`
- `public/images/places/dest-csv-221.webp`
- `public/images/places/dest-csv-222.webp`
- `public/images/places/dest-csv-223-verified.webp`
- `public/images/places/dest-csv-224-last.webp`
- `public/images/places/dest-csv-226.webp`
- `public/images/places/dest-csv-23.webp`
- `public/images/places/dest-csv-230.webp`
- `public/images/places/dest-csv-232-verified.webp`
- `public/images/places/dest-csv-235.webp`
- `public/images/places/dest-csv-240.webp`
- `public/images/places/dest-csv-25-verified.webp`
- `public/images/places/dest-csv-26.webp`
- `public/images/places/dest-csv-27.webp`
- `public/images/places/dest-csv-28.webp`
- `public/images/places/dest-csv-30.webp`
- `public/images/places/dest-csv-31.webp`
- `public/images/places/dest-csv-32.webp`
- `public/images/places/dest-csv-35.webp`
- `public/images/places/dest-csv-39.webp`
- `public/images/places/dest-csv-4.webp`
- `public/images/places/dest-csv-40.webp`
- `public/images/places/dest-csv-42.webp`
- `public/images/places/dest-csv-43-last.webp`
- `public/images/places/dest-csv-44.webp`
- `public/images/places/dest-csv-45.webp`
- `public/images/places/dest-csv-46.webp`
- `public/images/places/dest-csv-49.webp`
- `public/images/places/dest-csv-5.webp`
- `public/images/places/dest-csv-50.webp`
- `public/images/places/dest-csv-51.webp`
- `public/images/places/dest-csv-54.webp`
- `public/images/places/dest-csv-56.webp`
- `public/images/places/dest-csv-6.webp`
- `public/images/places/dest-csv-60.webp`
- `public/images/places/dest-csv-62.webp`
- `public/images/places/dest-csv-64.webp`
- `public/images/places/dest-csv-65.webp`
- `public/images/places/dest-csv-66-last.webp`
- `public/images/places/dest-csv-7-last.webp`
- `public/images/places/dest-csv-70.webp`
- `public/images/places/dest-csv-72.webp`
- `public/images/places/dest-csv-75-last.webp`
- `public/images/places/dest-csv-76-last.webp`
- `public/images/places/dest-csv-8.webp`
- `public/images/places/dest-csv-81.webp`
- `public/images/places/dest-csv-82-updated.webp`
- `public/images/places/dest-csv-83.webp`
- `public/images/places/dest-csv-84-verified.webp`
- `public/images/places/dest-csv-85.webp`
- `public/images/places/dest-csv-86.webp`
- `public/images/places/dest-csv-90.webp`
- `public/images/places/dest-csv-93.webp`
- `public/images/places/dest-csv-96.webp`
- `public/images/places/dest-csv-97.webp`
- `public/images/places/dest-csv-99.webp`
- `public/images/places/dist-bagerhat.webp`
- `public/images/places/dist-bandarban.webp`
- `public/images/places/dist-barguna.webp`
- `public/images/places/dist-barishal.webp`
- `public/images/places/dist-bhola.webp`
- `public/images/places/dist-bogura.webp`
- `public/images/places/dist-brahmanbaria.webp`
- `public/images/places/dist-chandpur.webp`
- `public/images/places/dist-chapainawabganj.webp`
- `public/images/places/dist-chattogram.webp`
- `public/images/places/dist-chuadanga.webp`
- `public/images/places/dist-cox-s-bazar.webp`
- `public/images/places/dist-cumilla.webp`
- `public/images/places/dist-dhaka.webp`
- `public/images/places/dist-faridpur.webp`
- `public/images/places/dist-feni.webp`
- `public/images/places/dist-gaibandha.webp`
- `public/images/places/dist-gazipur.webp`
- `public/images/places/dist-habiganj.webp`
- `public/images/places/dist-jamalpur.webp`
- `public/images/places/dist-jashore.webp`
- `public/images/places/dist-jhalokati.webp`
- `public/images/places/dist-jhenaidah.webp`
- `public/images/places/dist-joypurhat.webp`
- `public/images/places/dist-khagrachhari.webp`
- `public/images/places/dist-kishoreganj.webp`
- `public/images/places/dist-kurigram.webp`
- `public/images/places/dist-kushtia.webp`
- `public/images/places/dist-lakshmipur.webp`
- `public/images/places/dist-lalmonirhat.webp`
- `public/images/places/dist-madaripur.webp`
- `public/images/places/dist-magura.webp`
- `public/images/places/dist-manikganj.webp`
- `public/images/places/dist-moulvibazar.webp`
- `public/images/places/dist-munshiganj.webp`
- `public/images/places/dist-mymensingh.webp`
- `public/images/places/dist-naogaon.webp`
- `public/images/places/dist-narayanganj.webp`
- `public/images/places/dist-narsingdi.webp`
- `public/images/places/dist-natore.webp`
- `public/images/places/dist-netrokona.webp`
- `public/images/places/dist-nilphamari.webp`
- `public/images/places/dist-noakhali.webp`
- `public/images/places/dist-pabna.webp`
- `public/images/places/dist-panchagarh.webp`
- `public/images/places/dist-patuakhali.webp`
- `public/images/places/dist-pirojpur.webp`
- `public/images/places/dist-rajbari.webp`
- `public/images/places/dist-rajshahi.webp`
- `public/images/places/dist-rangamati.webp`
- `public/images/places/dist-rangpur.webp`
- `public/images/places/dist-satkhira.webp`
- `public/images/places/dist-shariatpur.webp`
- `public/images/places/dist-sherpur.webp`
- `public/images/places/dist-sirajganj.webp`
- `public/images/places/dist-sunamganj.webp`
- `public/images/places/dist-sylhet.webp`
- `public/images/places/dist-tangail.webp`
- `public/images/places/dist-thakurgaon.webp`
- `public/images/real/coxs_bazar.jpg`
- `public/images/real/dest_coxs_bazar.jpg`
- `public/images/real/dest_floating_boats.jpg`
- `public/images/real/dest_fort_mughal.jpg`
- `public/images/real/dest_green_wetlands.jpg`
- `public/images/real/dest_heritage_brick.jpg`
- `public/images/real/dest_island_coral.jpg`
- `public/images/real/dest_lake_hills.jpg`
- `public/images/real/dest_mountain_peak.jpg`
- `public/images/real/dest_palace_pink.jpg`
- `public/images/real/dest_river_boat.jpg`
- `public/images/real/dest_sajek_valley.jpg`
- `public/images/real/dest_sundarbans.jpg`
- `public/images/real/dest_sunset_beach.jpg`
- `public/images/real/dest_swamp_forest.jpg`
- `public/images/real/dest_tea_estate.jpg`
- `public/images/real/dest_waterfall.jpg`
- `public/images/real/hero_bangladesh.jpg`
- `public/images/real/river_boat.jpg`
- `public/images/real/sundarbans.jpg`
- `public/licenses/GFDL-1.3.txt`
- `public/photo-credits.csv`
- `public/photo-credits.html`
- `server/data/datasetLoader.js`
- `server/data/place-images.json`
- `server/data/places-photo-import.json`
- `src/assets/images/hero_bangladesh_tea_1793971874592.jpg`
- `src/components/LeafletMap.jsx`
- `src/pages/DestinationDetailPage.jsx`
- `src/pages/DistrictDetailPage.jsx`
- `src/pages/ExplorePage.jsx`
- `src/pages/HomePage.jsx`
- `src/pages/MapsPage.jsx`
- `tests/place-photo-import.test.mjs`

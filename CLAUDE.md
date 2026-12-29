# Load Lore (formerly Cartridge Calculator)

Working notes for contributors and AI coding assistants: the rules the code follows and why.

Web only (Nov 2026, Zeke): the Windows / Linux desktop app (src/load_lore.py, Tkinter) was removed for v1.15
(its last releases were v1.14.x, which tell users the app lives at loadlore.net (Back up there, Restore on the
web: same my_handloads.csv format) and that there are no more desktop updates (has_desktop_files)). Its code is kept on the `desktop` branch (from v1.14.2). The
app is web/template.html. The Android app (Capacitor) was dropped too (Nov 19 2026, Zeke): its setup is kept
on the `android` branch (ANDROID.md says how to bring it back). The tables build_web.py hands the page as DATA (categories,
THEMES, GUN_LB, BARREL_*, PRODUCT_LINES, RENAMED_CARTRIDGES...) are in web/tables.py. Notes below still
name desktop functions or classes (LoadsView, App, snake_case names beside the web's camelCase ones):
that is history; only the web half exists now.

App name (Oct 2026): "In Like Flint - Load Lore" inside the app (APP_TITLE / web APP_TITLE, window
title, README heading); device menus show just "Load Lore" (issue #27: installer AppName and
shortcuts, .desktop Name, capacitor appName). File names were renamed too (Oct 2026): src/load_lore.py,
LoadLore.exe / LoadLore, install folders ...\Programs\Load Lore and ~/.local/share/load-lore (an
upgrade moves the old "Cartridge Calculator" / cartridge-calculator folder, user files included: the
.iss [Code] + external [Files], install.sh OLD_APPDIR). Kept on purpose:
Android appId com.cartridgecalc.app (android branch; changing it makes a new app: reinstall, handloads lost), the
Windows AppId, and the web's cartridge_calc_* localStorage keys (saved handloads/prices/settings).

Grades ammo S–F on velocity, energy, recoil, cost (plus Taylor KO and HITS;
default weights 3/3/1/3/3/3, Shotgun keeps Taylor KO and HITS at 0: no bullet diameter).
The app: web/template.html, built with web/tables.py and data/*.csv by `python3 web/build_web.py`
into web/www.

## Rules
- Data lives in data/*.csv. After editing any CSV, web/tables.py or the template, rebuild the web version.
- Two tools plus Handloads (Oct 2026; Compare Cartridges and "Add your own caliber" were removed): Load
  Dictionary (LoadsView / openLoads, the old Compare Loads, plus an S-F grades on/off switch kept
  in settings.json show_grades / localStorage, off by default (Oct 25 2026); a saved choice is kept) and Head to Head (HeadToHeadView / openH2H, 2-5
  loads side by side, from any category (Oct 2026): picks are (category, load) pairs, pick_key /
  pickKey include the category title, in App.h2h / H2H (one list), in memory only). Head to Head is
  one page (show_h2h / showH2H; no category picker, no sidebar sub-list, no weights panel): each
  load is graded with its own category's Load Dictionary weights (dict_weights / dictWeights),
  factors it lacks show "—", downrange steps come from the picked category with the largest step. Its downrange table (Oct 2026) looks like the dictionary's ballistic table: compact (sized to its figures, not stretched to the window), each load's cartridge in small grey type, then its name on one line (only a very long name wraps), weight in small grey type under it, over its own right-aligned Velocity (fps) and Energy (ft-lbs) columns, a thin line between loads, each column highlighting its own leader at that distance. Phones (<=600 px)
  get Head to Head as cards (one per load, one per factor with bars, downrange by distance chip),
  always naming loads, never numbering them. "+ Add a load" adds an empty row (no copied cartridge) and
  opens nothing (Oct 27 2026, Zeke). Head to Head load boxes are searches (issue #24:
  LoadSearch / searchBox, every typed word must be in the name); so are the cartridge boxes
  (Oct 2026): the dictionary's searches its category, Head to Head's searches every category
  (desktop rows "6.5 Creedmoor  ·  Centerfire Rifle", web list grouped under category headings).
  None of these boxes take typing (so their text is never selected): on touch screens (web,
  pointer: coarse) a tap opens a bottom sheet (pickSheet: title, search bar that opens the
  keyboard only when tapped, the list; back button / backdrop / × close it); with a mouse /
  keyboard (desktop LoadSearch, web pickSheet with an anchor) a click, Down, Enter or a typed
  letter opens a search pop-up under the box (desktop: a Frame placed inside the box's own window,
  not a window of its own, so it can't float over other apps after Alt+Tab; cursor in its search field, Up/Down + Enter, Esc
  or a click outside closes, so do moving / resizing / minimising the window or switching apps:
  App._window_moved, LoadSearch._focus_left; rounded field with a magnifier, accent highlight, ✓ on the current
  pick, thin MUTED scrollbar: drawn on a Canvas on desktop, scrollbar-color on web). Empty boxes
  show the web's placeholder on desktop too (LoadSearch hint: Cartridge / Load / Pick a cartridge first). A cartridge pick doesn't jump to the load box.
  On touch screens a long pick wraps onto more lines instead of being cut off (Oct 28 2026, Zeke:
  .lsearch.lwrap, a .lqv text layer over the input; box.sync re-reads the pick).
  Head to Head has no category box (Oct 2026): the cartridge box picks it; its pop-up lists
  every category's cartridges under category headings (LoadSearch head / searchBox head). The dictionary's brand / load
  filter sits right above the list (issue #26). Beside it, for cartridges that have +P / +P+ loads, a check box each
  (pressure_of / pressureOf reads the load name; Train+Protect and +Peak aren't +P) hides those
  loads from the list without changing any grade; ticked by default, kept per category while the
  app is open (snapshot / shared), not in settings.json.
- Favorite loads (Nov 7 2026, Zeke): a star on every Load Dictionary load (web: outline / filled SVG
  .fav at the right of a phone card, after the name in the PC table, empty stars only on hover there;
  desktop: a narrow "★" column after Load, click the cell; its heading sorts favorites first). Kept by
  pick_key / pickKey text ("category|cartridge|label", a handload by its id): web localStorage
  cartridge_calc_favs_v1, desktop settings.json "favorites" (renamed / moved cartridges follow like
  prices). My Bench's Favorite loads card opens the Favorite loads page (web #favs,
  showFavs; desktop FavoritesView / show_favs): starred loads grouped by cartridge with their dictionary
  figures; a click opens that load's figures in place (Zeke, Nov 7 2026: favDetail / FavoritesView._details:
  the dictionary panel's facts line and tiles, About these figures, ballistic table, + Head to Head), and its
  "Open in Load Dictionary ›" opens it there (goFav / FavoritesView._open); the star removes it.
- Ammo on hand (Nov 16 2026) was removed (Zeke, Nov 17 2026): no On hand box, tags, page or My Bench card.
  Old counts stay in localStorage cartridge_calc_inventory_v1 (left alone, nothing reads it); a sync copy's
  "inv" part is passed through unchanged (syncMerge keeps parts it doesn't use), so older apps keep theirs.
- Sharing (Nov 17 2026, Zeke; web only): a "Share" button on an opened Load Dictionary load and on an
  opened handload (Handloads tab), "Share this comparison" under Head to Head's results. The link is
  SITE (DATA.site) + "#share/" + base64url JSON (shareURL; load {t:"l",c,k,n,d,b,w,g,r}, H2H {t:"c",p,d,r}, ladder test {t:"t",x},
  range log entry {t:"r",x}; Zeke, Nov 19 2026: "Share" on the ladder test page and in a range entry's edit form),
  nothing uploaded. Phone browsers: navigator.share; PC a dialog with Copy link.
  openShared (start-up and popstate) opens it with the sender's distance / firearm setup and replaces the
  #share entry. A shared ladder test / range entry opens its page with a dialog (summary or rangeCard,
  "Save to my ladder tests / range log", same id; one you already have just opens). A shared handload goes in VIEW_HAND (memory only; syncHand marks it .peek: "Shared handload"
  chip, no star, "Save to my handloads" keeps it with the same id); the Handloads tab skips .peek.
- Handgun is a drop-down (Oct 28 2026, Zeke): Category.group="Handgun" on two categories, Handgun
  (menu "Pistol / Revolver", title kept so saved data matches) and Pistol Caliber Carbine; the picker
  card and the sidebar entry open / close them (menu_entries / menuEntries, open_groups / OPEN_GROUPS,
  GROUP_BLURBS; cat_name / catName for menus, page titles and cartridge-list headings). A cartridge in
  two categories reads "9mm Luger  ·  Carbine" (CAT_TAGS) in the handload form's box; lists under
  category headings show just the cartridge.
- Pistol Caliber Carbine: data/loads_pcc.csv, every row's source in research/pcc_sources.tsv.
  Maker-published carbine / lever-gun figures first (Buffalo Bore Marlin 1894 18-20", Hammerdown,
  Syntech PCC, Winchester rifle-barrel loads), then reviewer chronograph tests (source "tested"), then
  an estimate for every other handgun load of its cartridges (source "estimate", name ends " (est.)",
  SOURCE_NOTES + the category note say so): v16 = v x (16 / test barrel)^n, n fitted from loads
  printed at both lengths (auto 0.057, magnum revolver 0.221, standard revolver 0.132). Loads made
  for lever guns / carbines (Hammerdown, Syntech PCC, Gold Dot Carbine, LEVERevolution, American
  Lever Range) are PCC only, never in loads_handgun.csv. .357 / .44 Magnum left Centerfire Rifle
  (Zeke): MOVED_CATEGORIES moves saved handloads and prices. .22 LR / .22 WMR stay in Handgun.
- .410 handgun loads (Nov 19 2026, Zeke): cartridge ".410 Bore" in Pistol / Revolver (loads_handgun.csv; Zeke
  first had them as their own ".410 Handgun" drop-down entry, then wanted them in the Pistol / Revolver cartridge
  list). ONLY shells their makers sell for .410 handguns (Judge / Governor), with the makers' handgun velocities:
  Federal Personal Defense .410 Handgun (moved out of Shotgun: handgun figures), Winchester Defender PDX1, Hornady
  Critical Defense Triple Defense; names give shell length, shot and pellets, bullet_gr = payload. Field / target /
  general defense .410 shells (Remington Ultimate Defense, Winchester Super-X Buffered: shotgun-barrel figures) stay
  in Shotgun. A shotshell cartridge (SHOT_CART: "Gauge" / "Bore") has no bullet diameter, so computeStats gives
  Taylor KO / HITS null (left out of the grade, "—" in tables, no tiles) and handCarts leaves it out (no handloads).
  Barrel math uses the standard revolver exponent (STANDARD_REVOLVERS), longest barrel 6.5 in (Judge), 2.5 lb gun.
  MOVED_LOADS (old "category|cartridge|label" -> new key; movedLoad in the web) carries saved favorites, prices and
  shared links of the moved Federal loads.
- Settings (Oct 2026, issue #17): theme, text size and the S-F grades switch live on one Settings
  page (show_settings / showSettings), reached from the bottom-left of the sidebar (a tab on phones),
  in two boxes, Display and About (rows split by thin lines, not one box each). About has a small
  GitHub logo that opens REPO_PAGE (GITHUB_MARK; web gets the URL as DATA.repo).
  The app name is drawn as a small "In Like Flint" over a larger "Load Lore" (issue #18).
- Empty cartridge boxes (Oct 29 2026, Zeke): the dictionary's cartridge / gauge box and every Head to Head
  row start empty ("Choose a cartridge / gauge to see..."), never the cartridge with the most loads; a
  cartridge picked earlier while the app is open comes back (carry / shared), new Head to Head rows don't
  copy one.
- Default distance (Oct 28 2026, Zeke): 0 yd (the muzzle) in every category and in Head to Head
  (Category default_distance, H2H_DISTANCE), so the figures match the box; the field stays editable.
- Firearm setup (Oct 29 2026, Zeke; first named "Your firearm"; replaced the barrel On / Off switch and the two Head to Head links):
  the dictionary's settings card has DISTANCE and a FIREARM SETUP box that looks like a drop-down
  (summary "Manufacturer data  ·  8 lb gun" while unchanged, else "Estimate  ·  16 in barrel  ·  1:8 twist  ·  8 lb", firearm_text / firearmText); it opens gun weight, BARREL (IN)
  and TWIST (1 IN … IN) boxes (shotgun: gun weight only), a note (firearm_note, web DATA.fire_notes:
  listed velocity / energy are the makers' figures, PCC "(est.)" loads ours; your own barrel or twist
  makes them estimates) and "Reset to maker's figures" (shotgun: "Reset to the usual gun weight"). Blank barrel / twist = listed. Kept per category
  while the app is open (snapshot / shared: fire_open, barrel, twist), not in settings.json.
  Head to Head has one "Firearm setup for each load" link: under each load a Gun / Barrel / Twist line
  (fire_open / fireOpen; guns, barrels, twists by row position; blank = usual gun / listed).
  at_firearm / atFirearm = at_barrel then the twist check; h2h_rows / h2hRows take barrels and twists.
  Oct 30 2026 (Zeke): the summary box takes two thirds of its row and wraps, never cut off. A line over
  the dictionary's table (source_line / sourceLine; web .srcl, phones over the cards) says where the
  figures come from (maker data, PCC's tested / (est.) figures, handloads) or "Estimated figures for your
  firearm setup (...)". With your own barrel the Barrel column shows that length for every load, the
  opened load's facts line says "figures for your X in barrel (estimate)" instead of the test barrel, and
  its note starts with fire_source_note / fireSourceNote (test barrel -> your barrel, twist) then
  "Listed figures: " + the SOURCE_NOTES text. Oct 31 2026 (Zeke): on a factory load that note sits in a collapsed
  "About these figures" drop-down (web details.srcd, L.srcOpen; desktop src_toggle / _draw_source,
  source_open); a handload's disclaimer stays in view. PC web (Zeke, Oct 31 2026): the link (.srcb) follows
  the HITS tile, the opened note fills the space right of the price row (.det grid), the facts line is
  muted semi-bold without the purpose ("estimated figures for your 20 in barrel"), bigger tiles, even
  spacing. The desktop app (Oct 31 2026, Zeke): the same layout: HITS's game class in small grey
  type, the link after HITS (gaps shrink with the panel; if it still won't fit it sits beside "Ballistic
  table": LoadsView._fit_detail), the note right of the price row / Head to Head button (under them
  when too narrow), "Your price $" with "Use estimate" only once a price is set. Phones unchanged.
- Barrel length: at_barrel / atBarrel copy each load (.base = the listed load, .at_in = the length) with
  v x (length / test barrel)^n. Test barrel = the load's barrel_in, else its cartridge's usual one
  (usual_test_barrels -> TEST_BARRELS, web cat.test_barrels: the length most of its loads list, e.g.
  .300 Blackout 16, 5.56 NATO 20, 10mm Auto 5; Oct 29 2026: assuming 24 read .300 BLK 100+ fps slow),
  else Category.barrel_in. barrel_exponent / barrelExp: handgun auto 0.057, standard revolver 0.132,
  magnum 0.221 (the PCC fits), .22s 0.07, rifles 0.10 + 0.25 x powder/bullet clamped 0.10-0.25 (checked
  Oct 29 2026 against Lucky Gunner's 7.5 / 10.5 / 16.5 in .300 BLK chrono test: within ~10 fps). S&B's
  .300 BLK loads are 16 in (their 147 FMJ printed 2077, chronographed 2088 from 16.5 in), not 24.
  Everything (grades, recoil, ballistic table) follows the new speed; marked "(estimate)".
  The box takes BARREL_MIN 1 in up to barrel_max / barrelMax: the cartridge's longest factory barrel
  (BARREL_MAX_IN, Zeke Oct 29 2026, e.g. .300 BLK 20, 9mm handgun 6, .460 S&W 14, .50 BMG 36; else
  BARREL_MAX_CAT), or its makers' longest listed test barrel if longer (LONGEST_TEST, web cat.test_max:
  makers test 7.62x39mm / .350 Legend in 24 in barrels). A new cartridge needs a BARREL_MAX_IN entry.
- Twist rate: no speed change. stability / stability: Miller's Sg (sea-level air) with the bullet
  length estimated by bullet_length_in / bulletLength (weight, diameter, lead 10.7 or copper 8.9 g/cc
  from the name, nose shape factor 1.25-1.45); Sg < 1.5 cuts the BC 3% per 0.1 (Litz, stability_bc),
  < 1.0 "won't stabilise" (a ⚠ chip / red row; grades unchanged). Open load, Head to Head "Spin
  stability" row and a red line under the load's name show it. The same load can be picked in two or
  more Head to Head rows to compare setups; columns get an accent line naming what differs
  ("10.5 in barrel  ·  1:8 twist  ·  5 lb gun", h2h_setups / h2hSetups).
- Ballistic table (dictionary, per load, collapsed by default): ballistic_table / ballisticTable,
  point-mass G1 path (trajectory / _fly, fly in web: drag along the path + gravity, RK2 0.5 m
  steps, bore tilted to cross the sight line at zero_yd) + 10 mph drift by Didion's lag rule,
  zero_yd / sight_in per category. Checked Oct 2026 against the Hornady 2026 ballistics pages:
  velocity and path match to ~0.1-0.3 in median error out to 500 yd (the old flat-fire t^2 drop
  read 10-15% too much drop at 400-500 yd). An estimate, not a full solver.
- Back button (Oct 28 2026, Zeke): every web page change is a history entry (navigate -> navRecord:
  pushState with #loads/<category>, #h2h, #hand, #settings; Home has no hash), so the browser's back
  arrow and the phone's back button go to the previous in-app page; a reload or #address link opens
  that page (navFrom). Back with a dialog / pop-up open closes it and stays (popstate re-pushes).
- data/loads_*.csv: every load name starts with its brand (Federal, Hornady, SIG Sauer...).
  data/ammo_*.csv: generic loads, no brand names; now only the cartridge list (handload-only
  cartridges, handload dialog).
  Generic rows never go in loads_*.csv, branded rows never in ammo_*.csv.
  ammo_*.csv names are bullet types only (Soft Point, Polymer Tip, Match BTHP, FMJ, JHP, Solid,
  Copper (lead-free)...), no product lines; it covers the common bases per cartridge, not every load.
- Grades are relative to the same cartridge and purpose (median/MAD, centre 70; shotshells
  within their load type): score_loads / scoreLoads. Head to Head shows each load's Load
  Dictionary grade (purpose All), never grades the picked loads against each other.
- Shot size sort (Oct 27 2026, Zeke): shotgun only, web "Sort: shot size" in the dictionary's sort
  menu, desktop a "Shot" column (click its heading). shot_size / shotSize read the load name's
  largest shot (slugs first, then 000-4 Buck, T/BBB/BB/B, #1-#9 as (17-n)/100 in), then most
  pellets, then heaviest payload.
- Brand sort (Oct 31 2026, Zeke): brand_of / brandOf = the load name's first word (no two brands share
  one), then bullet weight / payload lightest first, then the name (brand_sort_key / brandCmp). Web
  "Sort: brand" (#ls brand) and the PC table's Load heading; desktop the Load heading. With grades off a brand
  sort is the dictionary's default order (desktop "#" key, web DEFAULT_SORT) and "Sort: best value" is gone;
  the "Scoring weights" link is hidden too, and a bad weight entry falls back to the category default
  (_weights / GRADES check) instead of blanking the list.
  Two brand sorts (Oct 31 2026, Zeke): "Sort: brand (grain weight)" (#ls brand) and "Sort: brand (product
  line)" (#ls brandl: product_line / productLine from PRODUCT_LINES, web DATA.lines = LINE_PREFIXES, longest
  prefix wins, "A=B" aliases; unlined loads after the lines, then lightest first; line_sort_key / lineCmp).
  With grades off the default is brand (product line) (Zeke, Oct 31 2026; listed first in the menu).
  The Load heading (desktop, PC web) cycles brand (grain) -> brand (product line) -> default; with grades
  off it switches between the two brand sorts. A new product
  line in the data needs a PRODUCT_LINES entry or it sorts with its brand's unlined loads.
- Grain weight sort (Oct 28 2026, Zeke): bullet categories (rifle, rimfire, handgun). Web sort menu
  "Sort: heaviest bullet" / "Sort: lightest bullet" (#ls grain / grainl); PC tables (desktop LoadsView, web
  >=900 px) have a Grains column whose heading sorts heaviest first, click again for lightest, so the
  Load cell there shows just the name (cards and labels keep "· 150 gr").
- Load labels read "Load  ·  150 gr" (make_label / makeLabel). Saved prices are keyed by label;
  keys from the old weight-first format are converted on read (_rename_price_key / readPrices).
- Handloads: localStorage (my_handloads.csv was the desktop app's file; Restore still reads it).
- Handloads tab (Oct 2026: HandloadsView / show_hand, showHand in web): every handload of every
  bullet category; adding / editing / duplicating / deleting happen ONLY there (Zeke's call; the
  dictionary has a "Your handloads ›" link and "Edit in Handloads ›" on an open handload). The form
  (open_handload_dialog / handDialog) takes any category: the cartridge picks it (handload_cartridges
  / handCarts; a cartridge in two categories reads ".44 Magnum (Handgun)"). Cards show the
  dictionary grade via h2h_rows / h2hRows at the dictionary's distance.
  The safety line (tab, form, open handload) is HANDLOAD_NOTE, Zeke's LEGAL.md disclaimer verbatim
  (web gets it as DATA.hand_note), under a bold "DISCLAIMER" heading in the tab and form (disclaimer() /
  .dis). PC (desktop, web >=900 px) shows it right under the list; phones pin it to the bottom of
  the page, centred (.hpage flex column, .hnote margin-top:auto), or under the list once that is taller. Back up / Restore (Settings > Data; Zeke, Nov 19 2026)
  use one Load Lore backup file, load_lore_backup_<date>.json {app, v:1, saved, hand, ladders, range} (backupData);
  Restore (restoreText) takes it or a my_handloads.csv (older backups, the old desktop app: mergeHand -> mergeHandRows),
  same id replaced, new added (mergeList for ladder tests / range log); Save file or Copy.
  An opened handload (Handloads tab; Zeke, Dec 8 2026) is a summary (.hdet.hsum): bullet + weight, powder + charge, primer,
  C.O.L., velocity, purpose, cost a round, notes, grade; label / value pairs two to a row on PC. Diameter, BC and the cost
  breakdown are only in All details (Zeke: give All details a purpose). Too many buttons (Zeke, Dec 8 2026), so it shows Edit, All details and a "More ▾" menu
  (.hmenu, fixed to the window so the PC table doesn't cut it off; hideHandMenus) with Print box label, Share, Duplicate, Open in Load
  Dictionary, Head to Head, Start ladder test, Add to range log and Delete (red, last). Its "Start ladder test" (Zeke, Nov 17 2026): a new ladder test
  filled in from it like the ladder form's "Copy from a handload" (ladderDialog(..., from); no charge copied).
  The form's cost parts sit in a drop-down (Zeke, Nov 2 2026: web details.hcd, now "More details";
  desktop cost_toggle / show_cost), closed unless the handload already has a cost.
  Form order (Zeke, Nov 16 2026): LOAD NAME (OPTIONAL) first, then cartridge. C.O.L. (cartridge overall
  length, in; optional, col_in, the last HANDLOAD_FIELDS column, shown to 3 decimals) sits beside powder and
  charge; the ladder form has one too, and "Copy from a handload" / "Make handload" carry it. Powder boxes
  (handload + ladder forms: powderSelect / powderBox) are a <select> with a .selcover like the cartridge box:
  search pop-up with a mouse, bottom sheet on touch, powders under maker headings (POWDER_BRANDS in
  load_lore.py, web DATA.powder_brands; POWDERS = brands A-Z), a last row 'Use "typed"' keeps an unlisted powder.
  Primer (Zeke, Nov 17 2026): optional "primer" (a HANDLOAD_FIELDS column, text) in the "Powder, primer, brass
  and seating" section, label "PRIMER (optional)", a box like the powder box (listSelect / listBox: PRIMER_BRANDS
  in load_lore.py, web DATA.primer_brands; names hold maker + number + size, e.g. "CCI 400 Small Rifle"; another can
  be typed). Shown in the opened handload, searched, on the ladder form (copied both ways), carried by backups, sync
  and share (they use HAND_FIELDS / whole rows). The desktop form has no box but keeps col_in / primer on save.
  Brass (Zeke, Dec 29 2026): optional "brass" (last HANDLOAD_FIELDS column, text) beside the primer (under it on phones, so
  long names fit), for the maker or source: brassSelect / brassBox list BRASS_BRANDS (web/tables.py: makers, then Once-fired / Range pickup / Mixed
  headstamps); anything else can be typed ("Lapua, once-fired"). Goes everywhere the primer does, ladder tests included.
  No charge range (Zeke, Dec 8 2026: a Dec 5 min / max charge section was removed; a ladder test takes its own charges).
  "All details" (Zeke, Dec 5 2026: handInfo) is a
  button after Edit on an opened handload: a dialog (full screen on phones) with every saved field in the form's sections
  (Figures at the dictionary distance, Bullet, Powder primer and seating, Velocity, More details; empty boxes left out), Edit / Close.
  The Handloads page has a "Sync" button beside "+ New handload" (Zeke, Nov 17 2026), the same syncDialog as
  Settings > Data, with "Synced 5 min ago" beside it once this device syncs.
  Tidy form (Zeke, Nov 16 2026, web): Load name, Cartridge, then sections (.hsec, small heading + thin line):
  Bullet (Maker #hbmk + Bullet #hbs search boxes, Zeke asked for two: Maker lists makers with a fitting library
  bullet, Bullet that maker's fitting bullets, or every maker's under headings while no maker is picked; picking
  fills weight / diameter / BC; each list ends with "Other" (Zeke), which opens an optional name box under it
  (#hbmo / #hbno, makerNow / bulletNow); an Other maker's bullet is Other too, its Bullet box greyed out and opening nothing (Zeke, Dec 8 2026); replaced Bullet maker /
  library / Other maker / Bullet name),
  Powder and seating (powder, charge, C.O.L.), Velocity (velocity, barrel, with grey .fhint notes "from manual or
  chrono" / "manual's test barrel or yours"), then a "More details (purpose, cost, notes)" drop-down (details.hcd; its Cost part is a .hsec heading like the others),
  open when the handload has a cost, notes or a purpose other than Hunting. Optional boxes show "optional".
  A "Clear" button after Save / Cancel (Zeke, Nov 8 2026: web #hclear -> fill({}), desktop clear())
  empties every box after a yes / no confirmation and keeps the form open (an edited handload keeps
  its id, so Save changes still replaces it).
  Velocity is optional (Zeke, Dec 8 2026: save a load before it's fired; "leave empty if untested"; a first try with
  manual min / max velocity boxes was dropped the same day). handItem picks the speed: the typed Velocity, else the
  newest range log entry with shots for that handload (vsrc "range", its barrel; velSrc says so), else none
  (it.recipe: an "Untested" chip, no figures or grade; withFigs keeps it out of the dictionary, Head to Head and
  favorites, but the Handloads tab, range log and ladder tests list it; no Share / Open in Load Dictionary). A range
  entry for a handload whose speed comes from the range log isn't compared with a listed speed (listedOf).
  The cost is optional (Zeke, Nov 7 2026): a handload saved without one keeps cost 0 / blank, shows
  "—" for price (money / money()), sorts after priced loads, and is graded without the cost factor
  (relative_scores / relativeScores leave a None / null factor out of that load's weighted average;
  other loads' grades are unchanged). Head to Head leaves cost out of its keys ("no cost given").
  On touch screens the form's pickers (cartridge, bullet, powder, purpose) open
  pickSheet too (sheetSelect puts a clear button over a <select>; powder: powderBox); pickSheet over a dialog hands the back button back to the dialog when it closes.
- Dialogs and messages (Dec 29 2026, Zeke): no browser alert() / confirm(). modal(inner, "full form") is a form: a click
  outside, Esc or the back button asks "Discard what you typed?" when something was typed; Cancel and Save close it.
  Questions go through ask(text, yes) (a promise), messages through tell(text), a form's mistakes through
  showErr(m, fieldErr(text, box id)): a red line under the box's row. modal() also names the dialog, keeps Tab inside,
  gives the focus back, and ties each label.l to its box (linkLabels; nameBoxes for the boxes that open a list), so a new
  form box needs only the label before it. Dictionary and handload rows open with Enter / Space (ROWBTN, rowKeys).
- Filled accent areas (buttons, active tab, chips) use --fill / --fill-h (a theme's optional "fill" / "fill_hover", else its
  accent): Classic's are darker than its accent so white text reads (4.9:1). Links and outlines keep --accent.
- Long lists (Dec 29 2026): 12 Gauge has 685 loads. The dictionary's filter redraws 120 ms after the last letter; phone
  cards off screen aren't laid out (content-visibility); use fmt0 (one shared Intl formatter), not toLocaleString per figure.
- Hornady Precision Hunter ELD-X and Winchester Super-X Power-Point .22 LR are purpose Hunting (were Match / Target).
- Box labels (Dec 8 2026, Zeke): an opened handload's More menu has "Print box label" first (Zeke, Dec 8 2026: moved there from All details) (labelDialog / boxLabel): a label to
  tape on an ammo box: cartridge, load name, bullet, powder, primer, C.O.L., velocity (or Untested), write-in Date /
  Qty lines (Large adds purpose, notes and Brass: the saved brass, or a write-in line when it has none); an untested load gets a write-in Velocity line. Small 3.5 x 2 in or Large 3.75 x 3 in (two across Letter and A4 at
  @page .35 in). One dialog prints any number (Zeke, Dec 29 2026: save paper): tick handloads, 1-10 copies each, all on
  one sheet (10 small / 6 large a page); opened from the More menu with that handload ticked, or from the Handloads page's
  "Print labels" button with none ticked. Printing puts #printsheet in body and body.printing hides everything else in @media print.
  The label is black on white (paper), the one place colours are fixed.
- Sync between devices (Nov 16 2026, Zeke; web only): Settings > Data > "Sync" (syncDialog)
  links devices with a 12-character code (no 0/O, 1/I/L, U; shown XXXX-XXXX-XXXX), no accounts.
  The dialog (Zeke, Nov 18 2026; a one-time link, so worded as linking) offers two cards: "Start syncing on this device" (one
  device only: gives the code) and "Link this device with a code" (other devices: loads combined, nothing deleted; Zeke,
  Dec 17 2026: say which device starts), then "Linked devices stay in sync on their own". sync/worker.js
  (Cloudflare Worker + D1, address sync.loadlore.net, deployed with wrangler from sync/) keeps one copy per code, stored
  under the code's SHA-256; 1 MB cap, rate limits, copies unused 2 years removed. The copy holds handloads,
  ladder tests, range log, favorites and saved prices (SYNC_PARTS; not theme / text size / grades switch). The web keeps cartridge_calc_sync_v1
  {code, rev, base, at, err}: base = the copy it last agreed on; syncMerge is a 3-way merge per handload id /
  favorite / price key (one side changed: take it; both: this device's; a delete loses to an edit). writeHand,
  writePrices and toggleFav call syncSoon (1.5 s later); also at start, on visibilitychange and online. PUT sends
  the rev it merged with; a 409 hands back the newer copy to merge again. A 404 (copy deleted elsewhere) unlinks.
  The address is SYNC in build_web.py (DATA.sync_url; LOADLORE_SYNC overrides, empty turns sync off).
- Ladder tests (Nov 16 2026, Zeke; web only): My Bench's Ladder tests card opens
  #ladder (showLadder / ladderList / ladderPage; an open test is #ladder/<id>, NAV.sub; its own sidebar row on PC, the My Bench tab on phones). A test: cartridge (handCarts list or a typed one), bullet, weight, powder, barrel, date, notes, and
  charges {gr, shots (typed velocities), group, pressure}; kept in localStorage cartridge_calc_ladder_v1 (its own
  key, so sync can carry it). ladderAnalysis: per charge n / mean / SD / ES (two rows of one charge pooled); a
  charge with "Pressure signs" and every charge above it are left out of the picks; flattest spot = the three
  neighbouring charges with the least fps per grain, only if at most half the ladder's overall fps per grain
  (else "No clear flat spot"), its middle charge picked; most consistent = lowest SD of charges with 3+ shots;
  smallest group. SVG chart (mean line, slowest-fastest bars, flat spot shaded). "Make handload" opens
  handDialog prefilled with the chosen charge and its average speed. The test form's "Copy from a handload ›" (only when there are handloads) fills cartridge, bullet, weight, powder and barrel from one, never a charge. LADDER_NOTE: your own results, not load data; the app does not check pressure (the Pressure signs box only records what the user saw, worded "You marked...").
- Range log (Nov 19 2026, Zeke; web only): My Bench's Range log card opens #range (showRange; no sub-pages:
  a click on an entry opens rangeDialog to edit / delete it). An entry: cartridge (handCarts or typed), load (a Load
  Dictionary load or handload of that cartridge, stored as key = pickKey plus its label in "load", or a typed name with
  key ""), date, distance (yd), firearm, barrel (in), shots (typed velocities, shotStats), groups (typed inches,
  parseGroups), group_shots (shots per group, optional; Zeke, Nov 19 2026: shown as "5-shot groups"), notes. Kept in localStorage cartridge_calc_range_v1, synced as SYNC_PARTS "range" (old sync copies
  without it just get an empty part). rangeStats compares the average with the load's listed muzzle speed (atBarrel
  when a barrel is given: "(estimate)"); groups shown in MOA when a distance is given. The page groups entries by load
  (most recent first) with a summary line (average fps off listed over all shots, best group). Entry points: "+ New
  entry", the dictionary's opened load ("Add to range log", bullet categories, not on shared handloads; carries the
  Firearm setup barrel) and an opened handload's "Add to range log ›" link. In Back up / Restore and share
  links like ladder tests. Entry cards show the figures as labeled tiles (rangeTile / rangeCard).
- Tab order (Oct 2026, Zeke): phones (NAVS) Home, Head to Head, Load Dictionary (the main tool, in the
  middle), My Bench, Settings; the PC sidebar has the Load Dictionary above Head to Head. Web Home (Zeke, Nov 17 2026)
  is two big cards matching the sidebar groups (HOME_GROUPS: Loads = Load Dictionary + Head to Head; My Bench =
  Handloads, Ladder tests, Favorite loads with counts; its heading opens #bench). Desktop Home keeps TOOLS.
- Favorite loads moved from My Bench to Loads (Nov 19 2026, Zeke): PC sidebar under LOADS after Head to Head
  (NAVS "pc" row), Home's Loads card (HOME_GROUPS, with its count), no longer in BENCH / BENCH_MODES / the My
  Bench page; no "‹ My Bench" link on its page; phones light the Dictionary tab there (.phon).
- Phone polish (Nov 19 2026, Zeke): phones (<900 px) show the app name as one slim line (hidden on Home,
  body[data-mode]); the dictionary title is just the category on phones (h2 .ttl); compact category cards;
  purpose chips (#lp) one sideways-scrolling row on phones; closed phone load cards carry a muted
  "fps · ft-lbs · price" line (.mfig); velocity / energy use fmt0 (commas) everywhere; handload, ladder and
  range forms fill the phone screen with Save / Cancel pinned (modal(inner,"full")); My Bench counts sit on
  the title line like Home's. Head to Head's Share button: picker card on PC, after the results on phones.
- Menu clean-up (Nov 16 2026, Zeke; web): each page is reached from one place.
  My Bench (#bench, showBench; BENCH list, BENCH_MODES) holds Handloads, Ladder tests, Range log and Favorite loads
  as cards with counts (benchCounts); their pages have "‹ My Bench" back links and the phone's My Bench
  tab stays lit on them. The PC sidebar lists every page in NAVS order under two headings (.nh): LOADS (Load
  Dictionary with its category sub-list, Head to Head) and MY BENCH (the heading opens the My Bench page, then
  the three pages as .pc rows); phones show only the five tabs (.ph row = My Bench), ordered by CSS order.
  Sync, Back up and Restore live only in Settings > Data (between Display and About). No links to Favorite
  loads under the category cards, no Ladder tests / Sync / Back up links on the Handloads tab.
- PC web load list (Oct 27 2026, Zeke): at >=900 px the dictionary's load list (#lres) is one table like
  the desktop app's (.lhead / .trow on a CSS subgrid, columns fit their figures, same columns as LoadsView;
  sortable headers set the #ls sort; clicking the sorted header again goes back to the default order, Grains goes heaviest -> lightest -> default, desktop _sort_by the same; Zeke, Oct 28 2026). Phones / <900 px keep the cards (.top); .lhead / .trow stay hidden there.
  At >=1500 px the dictionary page (.wrap.dict) fills the window: settings card, filter and sort in a
  left column (380 px beside the table; wider, 400-620 px with the window, while no cartridge is picked: Zeke,
  Oct 31 2026), the table beside it; Head to Head (.wrap.h2hp) likewise puts the load picker in a left
  column (cartridge box over load box) beside the results; that column grows with the window (520 px at
  1500 px wide up to 720 px, so long load names fit; Zeke, Oct 28 2026), a load box's title shows the full name. An opened dictionary load names its cartridge (Oct 30 2026, Zeke): phones a small grey line over the
  load name (.lc .nm .ct), PC web first in the facts line, desktop in the panel title after the load's name
  ("Hornady Superformance SST  ·  .308 Winchester  ·  165 gr", 14 pt, Zeke Oct 31 2026; its facts
  line, 10.5 pt and in brackets, leaves the bullet weight out since the title has it). An opened load on PC web shows a facts line
  and a tile per factor (.pdet, desktop panel style) instead of the phone's figure rows (.fr).
  Handloads (>=900 px): each cartridge group is a table too (Handload, Bullet, Powder, Velocity, Energy,
  Price, Grade; shares the #lres table CSS via :is(#lres,#hlist .lgrid)); the page keeps the 1040 px width of the other pages even at >=1500 px (Zeke, Oct 31 2026: it used to fill the window).
  The web handload form's cartridge box is a <select> (cartridges in an <optgroup> per category) with a
  .selcover button over it: with a mouse it opens the search pop-up (pickSheet with an anchor), on touch the
  bottom sheet, both with category headings (Zeke, Oct 28 2026; he tried the plain drop-down and preferred the pop-up).
- Before the public web launch (Oct 28 2026, Zeke): no "Development Build" text anywhere (version_text /
  VERSION_TEXT read "v1.10", or "dev" from source); Home ends with "Figures are estimates. Nothing you see
  here is reloading data. Disclaimer in Settings ›" (the Home line says "over 3,800 commercially available
  rounds": 3,880 factory loads in Dec 2026, not counting PCC "(est.)" rows; 3,685 in Oct 2026; update it if the count changes a lot) (desktop + web); the web page has a meta description and link-preview
  (og:) tags whose address is SITE in build_web.py (https://loadlore.net/, Zeke's custom domain for Pages), an apple-touch-icon and a
  manifest with display "browser" (a plain home-screen shortcut, no install prompt; Zeke wanted it
  unobtrusive). make_icons.py draws those icons into assets/web/; build_web.py copies them into www.
  Search results (Nov 7 2026, Zeke: Google ran the Home cards together, "Load DictionaryEvery load..."): the Home
  cards, the Home note and the sidebar carry data-nosnippet so Google uses the meta description or the hero line;
  a canonical link, JSON-LD (WebSite name "Load Lore" + WebApplication) and, on the live build only, robots.txt +
  sitemap.xml (build_web.py). Keep the description free of grading talk (grades are optional).
- PC Home, category list and Settings (Oct 25 2026, Zeke): top left, compact cards in one column (icon beside the text), zoomed
  with the window up to 1.15x (desktop App._menu_layout / _zoomed, re-laid out on resize; web
  fitMenu sets CSS zoom at >=900 px). Phones keep their centred layout.
- Your own cartridges (Nov 2 2026, Zeke: older / obsolete ones): the handload form's cartridge list
  ends with "+ Add a cartridge that isn't listed" (typed text: 'Add "..." as a new cartridge'; desktop
  LoadSearch add=, web pickSheet o.add). It asks NEW CARTRIDGE NAME, TYPE (a bullet category: gun weight,
  sight-in, barrel math) and BULLET DIAMETER (IN). Nothing stores the cartridge itself: it lives in its
  handloads' category / cartridge / diameter_in (so backups and old data are unchanged) and goes away
  with its last handload. own_diameter / ownDiameter gives its diameter to later handloads;
  new_cartridge / newCartridge reuse a listed name of that type and refuse one listed under another.
- Handload bullets go by diameter, not cartridge (one .257 bullet fits .250 Savage, .25-06, .257
  Roberts): the form lists only makers with a bullets.csv bullet of the cartridge's DIAMETERS
  size, then that maker's bullets; any other maker can be typed (web:
  "Other maker" opens a text box; desktop: the form's pickers and the Settings theme box are
  LoadSearch pop-ups too, maker / bullet / powder with own=True, a last row 'Use "typed text"'). Oct 2026: 61 bullets added for the diameters that had none
  (.257, .311/.312, .321, .323, .348, .365, .366, .410, .416, .475, .500, .510, .251), sources in
  research/added_bullets_sources.tsv (Nosler 2024 and Speer charts, Sierra pages, or the BC printed
  for the factory load with the same bullet). 5.45x39mm (.221) has Hornady's .2215 V-MAX.
  Nov 2026 (Zeke): the Sierra, Speer, Barnes, Berger, Nosler, Hornady and Swift bullets are their catalogs' full lists (Sierra 2026
  Bullet Guide, Speer 2026 catalog, Barnes 2026 bullet poster, Berger 2024 catalog, Nosler 2026 Product Guide,
  Hornady 2026 catalog pp. 72-101, swiftbullets.com product pages (Swift has no part numbers: names are the line);
  1,347 rows, named line + style + part number, e.g. "MatchKing HPBT-CN #1742"; bulk boxes counted once,
  muzzleloader / sabot bullets and round balls left out). Their older rows were replaced
  (research/replaced_bullets_2026-11.tsv); each row's source, and the BCs a catalog didn't print (scaled by
  weight from the same line), in research/bullet_catalog_sources.tsv. Ten older Hornady rows not in the 2026
  catalog (e.g. .25 ACP / 9x18 XTPs, .348 / .375 FTX) were kept. Diameter match (Nov 7 2026): within 0.0015 in
  (a .311 bullet is not listed for .308, .357 not for 9mm), lead / plated bullets (LEAD_BULLET: "Lead" or
  "Plated" in the name, handgun / both use only: a .311 plated 7.62x39mm bullet is not listed for .308) up to 0.0035 over (sized .358 for 9mm, Speer's .360 wadcutter for .357), .44-40
  (.427) up to .4305 and .350 Legend (.355) up to .3575 (FIT_SPAN, by cartridge: Uberti / Marlin .44-40 barrels
  shoot .429-.430; Hornady sells its .357 Sub-X for .350 Legend). The .30 Carbine bullets (Sierra #2100, Speer
  #1846) are "both", so 7.62x25mm Tokarev lists them. Federal and Winchester (Zeke, Dec 17 2026): their 2026 catalogs' component bullet pages (Federal p. 64: Terminal Ascent,
  Fusion, Trophy Bonded Tip / Bear Claw / Sledgehammer Solid; Winchester p. 42: rifle and handgun bullets incl. BC Max; 93 rows,
  bulk boxes counted once). Winchester prints no handgun BCs: estimated from the median form factor of library handgun bullets
  of the same nose shape; Federal's two new Terminal Ascents scaled from the same line (research/bullet_catalog_sources.tsv).
  Federal prints Fusion FB350F1 ("350 Legend") as .358, so it is listed at .358. Berry's (Zeke, Dec 4 2026): every bullet on berrysmfg.com's store (78 rows, "Superior Plated FP" /
  "Plated Hybrid Hollow Point" / "Superior Jacketed FMJ-BT"; no part numbers; same name + weight + diameter counted once,
  muzzleloader left out). Berry's prints a BC only for its two .224 FMJ-BTs; the others are estimated from the median
  form factor of the same nose shape in bullets.csv (research/berrys_bullets_sources.tsv). MAX_BULLET_GR caps a cartridge's bullet weight: 5.7x28mm lists only .224 bullets of
  55 gr or less (Zeke, Nov 7 2026: 5.7 loads are light, nothing over 55 gr).
  bullets.csv "use" column (rifle / handgun / both; Zeke, Nov 7 2026): handgun cartridges (Category.group
  Handgun: Pistol / Revolver and PCC, or a new cartridge of that type) skip rifle bullets unless no handgun
  bullet of that size exists (5.7x28mm lists .224 rifle bullets): bullet_fits / bulletFits. A new bullet row
  needs its use set (handgun lines: XTP, Gold Dot, Sports Master, XPB, TAC-XP, ASP...; "both" for lever /
  handgun bullets like FTX .44/.45 Colt and Barnes Buster .44/.45/.500).
- Optional form boxes (Nov 17 2026, Zeke): no "optional" placeholder inside the box; the label ends with a
  small grey lowercase "(optional)" (web span.opt, desktop label text "... (optional)"). Placeholders that
  give an example stay ("e.g. Deer load", "e.g. 5"). A new optional field gets the tag too. Form rows
  (.g2 / .g3 cells are subgrids) keep their boxes level. Labels stay on one line (Zeke): on phones (<=600 px) .g3 rows
  are two boxes a row (Powder full width), and a group of optional boxes gets one heading tag instead
  (ladder "Charges (optional)", h4.fsub; handload "Cost (optional)").
- bullets.csv BCs are approximate; load figures are estimates; no safety validation of reloads.
- Recoil (recoil_ftlbs / recoil): standard free recoil, bullet + powder gas at GAS_FPS 4000, gas counted
  once (a 1.75x gas factor read 40-60% high; fixed Oct 2026 against Chuck Hawks' recoil table).
- Gun weight (Oct 2026): GUN_LB / typical_gun_lb (gun_lb, typicalGun in web) gives a typical gun per
  category + cartridge (.44 Magnum is in both rifle and handgun) where the category default is far off (.50 BMG 30 lb read 379 ft-lbs at 8 lb). The
  dictionary's gun field follows the cartridge unless the user typed their own (_gun_auto / L.gunAuto);
  Head to Head's gun weights are hidden by default ("Gun weight for each load" link: gun_open /
  gunOpen); opened, each load row gets its own box, blank = that cartridge's usual gun, and hiding
  them puts every load back in its usual gun (h2h_rows / h2hRows take a gun per load, in memory
  only, not shared with the dictionary). Limit GUN_LB_MAX 60 lb.
- .223 Remington, 5.56x45mm NATO, .308 Winchester and 7.62x51mm NATO are four separate cartridges
  (issue #28; they were two shared lists before). A NATO load says 5.56 / M193 / M855 or
  7.62x51 / M80 in its name; Hornady 5.56 NATO loads are the 20" barrel ones (checked against the
  2026 catalogs). Old saved data under the shared names goes through SPLIT_CARTRIDGES: handloads
  to the commercial cartridge, saved prices to both.
- Metric cartridges are named with "mm" (7.62x51mm NATO, 7.62x54mmR). When renaming a
  cartridge, add old -> new to RENAMED_CARTRIDGES so users' saved files keep matching.
- Colour themes live in THEMES (web/tables.py); build_web.py passes the table to
  the web version. Classic is the default and the original look. Use the palette globals
  (BG, SURFACE, TEXT, ACCENT, ON_ACCENT, DANGER, HAND_FG...) / CSS variables, never hard-coded colours.
  Head to Head winners use BEST / --best (a theme's optional "best" colour, else its accent). Graphite's
  is gold (Zeke Oct 31 2026: its grey accent read like plain text; he chose gold text, no cell tint).
- App icon: scripts/make_icons.py (needs Pillow) draws assets/icon.png (web tab icon), assets/web
  (home-screen icons). (The Android launcher icons it used to draw are on the android branch.)

## Release
- Desktop end of life (Nov 2026, Zeke): Windows / Linux builds ended with v1.14.x; v1.15 on is web only. The `desktop` branch (made from v1.14.2) keeps the desktop app, its installer and the old
  release.yml with the Windows / Linux jobs, so it can be relaunched from there.
- Build artifacts (the files on an Actions run page) are kept 7 days (retention-days); releases
  keep their own copies. Old private Load-Lore-old artifacts counted against the 500 MB free quota.
- Tags are vX.Y.Z, optionally with a suffix for a test build (v1.7.2-dev). Don't mark a release
  "pre-release": the old desktop copies' updater reads the latest release (since v1.14 it only says
  there are no more desktop updates when that release has no LoadLore-*-Setup.exe / -Linux.tar.gz).
git tag vX.Y.Z && git push origin vX.Y.Z  → GitHub Actions runs the web check (check.yml), publishes the
release with no files, then pages.yml deploys the site.
Pull main first so the tag lands on the latest commit.
- Android dropped (Zeke, Nov 19 2026): no APK build or download; package.json, capacitor.config.json,
  assets/android and the Android-only code (Capacitor back button, Share plugin, copy-only backup) are on the
  `android` branch (ANDROID.md). Releases up to then may have an APK attached; they keep it.
- APP_VERSION in web/tables.py stays "dev" in the repo; CI sets it from the tag.
- Web version on GitHub Pages (Oct 27 2026, .github/workflows/pages.yml): a successful v* release build
  (workflow_run after "Build and release") or a manual run (Actions tab) builds main with build_web.py and
  deploys web/www (version = newest v* tag). A plain push to main does not deploy (Zeke, Oct 28 2026). Needs Settings > Pages > Source: GitHub
  Actions. A custom domain is set in Settings > Pages (no CNAME file with an Actions deploy).
- Beta web site (Oct 29 2026, Zeke): Cloudflare Pages (Zeke's Cloudflare account, no workflow in this repo)
  builds next on every push: build command `python3 web/build_web.py`, output web/www, env var
  LOADLORE_BETA=https://beta.loadlore.net/, served at https://beta.loadlore.net/. With LOADLORE_BETA set,
  build_web.py points og: tags there, titles the tab "In Like Flint - Load Lore (beta)", adds noindex (meta tag + a _headers file:
  X-Robots-Tag on every file) and makes the version
  "beta <commit>" (CF_PAGES_COMMIT_SHA). Its own address, so its localStorage is separate from the live site.
  (A first try pushed to a second repo, Load-Lore-beta; Zeke preferred no extra repo.)
- Versioning: small fix releases bump the last number (v1.5.1, v1.5.2); the maintainer saves
  the middle number (v1.6) for bigger releases.

## Testing
- PR check (Nov 19 2026, replaced the Android build as the check before merging): .github/workflows/check.yml
  (Web check) builds the page and runs scripts/check_web.mjs (Playwright, PC + phone size: every page, every
  category, a load opened in each, fails on any JS error). Runs on pull requests, by hand, and before releases.
  Locally: `python3 web/build_web.py && node scripts/check_web.mjs` (playwright must resolve: e.g. a
  node_modules symlink to /opt/node-tools/node_modules; node_modules/ is gitignored).
- Web: Playwright from /opt/node-tools/node_modules against web/www/index.html.
- build_web.py's output should only change where you meant it to: diff web/www/index.html before / after.

## Data notes
- No loads were ever deleted (checked against the user's older load files, Oct 2026). The
  cartridges added with the reorganize commit (e84117b) came almost entirely from Hornady's
  catalogue.
- Oct 2026: 241 loads added for those cartridges from the 2026 Federal, Winchester, Remington,
  Fiocchi, PMC and CCI catalogs (the maintainer's PDFs, not in the repo), plus a few Barnes, Nosler,
  Buffalo Bore, Sellier & Bellot and PPU loads from retailer listings. Every added row and its
  source is in research/added_loads_sources.tsv. Missing BCs were scaled from the nearest-weight
  published load of the same cartridge (source=partial); price was estimated by brand tier
  (re-set from retail Oct 24, see below).
- 10 and 16 Gauge (Oct 2026): 41 loads from the 2026 Federal, Winchester, Remington and Fiocchi
  catalogs (rows in research/added_loads_sources.tsv). BC is set by shot size like the other gauges;
  price is the same line's 12 ga price x1.25 (16 ga) or x1.6 (10 ga).
- Full catalog check (Oct 2026): every load in the 2026 Hornady (ballistics pages), Fiocchi, CCI/Blazer,
  PMC, ELEY, Remington, Winchester and Federal catalogs was matched against the data; the 47 missing
  ones were added (in research/added_loads_sources.tsv). Left out on purpose: cartridges the app doesn't
  have (Hornady Dangerous Game / Marlin Express etc., Nitro Express, WSSMs, Fiocchi Heritage oddities), rimfire/handgun
  shotshells, less-lethal rounds, loads printed without ballistics, Remington bucket packs, and loads
  with no payload given (Hornady #4 Buck / Heavy Magnum Coyote / .410 Triple Defense, Winchester PDX1).
  Catalog misprints fixed from the energy column: Winchester S308M2 "652 gr" = 168 gr,
  Federal P40HSD1 "100 fps" = 1050 fps.
- Web-sourced loads (Oct 2026): 646 loads from maker websites, not the catalogs: SIG Sauer (sigsauer.com),
  Black Hills incl. Gold and HoneyBadger (black-hills.com), Norma (normausa.com; its spec tables are
  sometimes copied from another product, so the headline velocity is used), Nosler Trophy Grade
  and Defense (nosler.com), Federal Subsonic and Federal/Speer loads released after the 2026 catalog
  (federalpremium.com), Lapua (lapua.com), Sellier & Bellot (sellierbellot.us; m/s converted to fps),
  PPU (PPU's 2023 catalog PDF, its newest; 8x57 IS rows stand for 8x57mm Mauser, PPU's US-pressure
  "8mm Mauser" and "7mm Mauser" loads left out), Underwood (core handgun loads), Buffalo Bore
  (buffalobore.com), and IMI (retailer listings; IMI is mostly out of stock in the US). Missing BCs come
  from bullets.csv when the bullet is named, else are scaled from the nearest same-type load
  (source=partial); missing prices are the cartridge/purpose median x a brand factor (S&B and PPU
  further adjusted toward their real budget prices). Rows and URLs are in
  research/added_loads_sources.tsv. Black Hills 5.56mm loads carry "5.56mm" in the name because the
  same bullets are also sold as .223 Rem at different velocities. Barnes VOR-TX is not in: its site
  loads the specs by script.
- BC sweep (Oct 2026): each load's form factor (sectional density / BC) was compared with same-cartridge
  loads of similar weight. Catalog misprints fixed from the catalog's own downrange velocities (Fiocchi
  22-250 55 PSP 0.453 -> 0.239, Fiocchi 30-06 165 HPBT GK 0.224 -> 0.370, Remington .224 Valkyrie 90 OTM
  0.274 -> 0.572); bad scaled (partial) BCs on PPU HPBT and a few others set to the bullet's published BC.
  Hornady's Frontier line is in under "Hornady Frontier ..." (same ballistics as some Hornady loads).
- One shot size per load (Oct 27 2026): shotshell rows that listed every size a product is sold in
  ("3½" T/BBB/BB/2/3/4 Steel") were split into one row per size, same velocity, payload and price
  (the catalogs print one velocity per product), BC from the size and shot material (lead, steel,
  bismuth, TSS/tungsten; Winchester Last Call TSS and Longbeard Tungsten now use TSS BCs too).
  Shells holding two sizes stay one row: Federal Ultra Steel and Heavyweight TSS 7/9 read
  "BB x #2" / "#7 x #9", Winchester blends "BB+1.5". Where two speeds of the same line, size and
  payload met, both got "(1250 fps)". Old -> new names in research/split_shot_sizes.tsv.
- Packaging variants are one load: bulk / pour pack / bucket / value or range pack / round-count
  boxes of the same product were merged (Oct 2026). Don't add them back as separate rows.
- Data check (Oct 24 2026): bullets.csv Hornady ELD Match / ELD-X BCs set to hornady.com/bc (G1 at
  Mach 2.25; 6.5 147 gr is ELD Match, 6mm 103 gr is ELD-X, there is no .277 162 ELD-X), Nosler 30 cal
  150 BT 0.435. Slug BCs (were a flat 0.09 / 0.079) taken from the Remington and Winchester catalogs'
  own BC column, or fitted to Federal's downrange velocities. ELEY .22 LR prices from retail box
  prices (Lucky Gunner / KY Gun Co, Oct 2026).
- Retail prices (Oct 24 2026): every default_cost re-set from Lucky Gunner's category pages (PSA and
  MidwayUSA load prices by script, so they can't be read; Ammunition Depot has no round counts). A
  load matched to a listing (same brand, grain or payload, product line; smallest box listed) gets
  that per-round price (about 1,230 loads). The rest are scaled from the old brand-tier price by the
  matched loads of the same product line, else the same brand + old price in that cartridge, else a
  fitted cartridge x brand ratio (0.33-3x). ELEY kept. Each load's old/new price and method is in
  research/price_sources.tsv. Shotshells match by brand, line, length, payload / buck size.
- Oct 27 2026 gap fill: Buffalo Bore read cartridge by cartridge from buffalobore.com's category pages
  (index.php?l=product_list&c=N; c=146 handgun / c=147 rifle list them): 170+ loads, every cartridge the app has
  (the Sniper .223 loads are left out: their velocities are only in chart images). Federal's two .22 Creedmoor
  loads, Federal +Peak Barnes LRX, Winchester American Lever Range, Remington and Barnes subsonics. New cartridge
  4.6x30mm (Handgun category next to 5.7x28mm, 0.183 in, GUN_LB 4.5 lb for the MP7): Hornady BLACK V-MAX and
  Fiocchi FMJ / JSP / Hyperformance. bullets.csv has no .183 bullet. Rows and sources in added_loads_sources.tsv.
- Defensive rimfire (Oct 28 2026, Zeke): a defense load goes in each list it has published figures for, Handgun for a
  handgun-barrel velocity, Rimfire Rifle for a rifle one. Silvertip .22 LR / .22 WMR, Federal Punch, CCI Uppercut and
  Hornady Critical Defense .22 WMR print handgun figures only (Winchester marks Silvertip "handgun only"), so they are
  Handgun-only, purpose Defense. Winchester Defender .22 WMR has only the catalog's rifle figure (1910 fps), so it stays in
  Rimfire Rifle (purpose Hunting: a lone Defense load there would have nothing to be graded against).
- Nov 1 2026 new-release check (Zeke): SHOT 2026 lists compared with the data; most were in. Added 21 rifle
  loads: Federal Training (Federal's own name for bulk American Eagle loads, same speed, slightly lower BC;
  Zeke wanted them as their own rows), Winchester Supreme Long Range .308 / .30-06, Barnes Harvest Collection
  (velocities from retailer listings: barnesbullets.com loads specs by script), Nosler Whitetail Country
  (BC from nosler.com, velocity from retailer listings: nosler.com shows none), Black Hills 6mm ARC MKX.
  Not added then (no published velocity found; most came in Dec 5 2026, below): Remington Hard Cast / Core-Lokt 2026 loads, Barnes Harvest .223 and
  2026 additions, Black Hills 6.5 / .308 MKX, other Nosler Whitetail Country loads, rest of Hornady Backcountry
  Defense. .400 Legend was added Nov 18 2026 (below).
  List: /mnt/project-files/catalogs/new-loads-2026-11-01.md (not in the repo).
- Nov 7 2026 (Zeke): .300 Norma Magnum (5 loads: Norma Golden Target, Berger Hybrid Target / Hybrid OTM
  Tactical, Federal Gold Medal, Hornady Match) and .338 Norma Magnum (3: Norma, Black Hills, Berger), all
  Match, from maker pages and retailer listings (none in the 2026 catalogs; the Federal and Hornady .300 NM
  loads may be discontinued). Typical guns 13 / 15 lb (precision rifles). Sources in added_loads_sources.tsv.
  Later that day Zeke had the possibly discontinued Federal Gold Medal (GM300NMBH1) and Hornady Match (82176) .300 NM
  loads removed (rows kept in research/removed_loads.tsv).
- Nov 8 2026 (Zeke): Federal AutoMatch .22 LR (AM22, 40 gr solid, 1200 fps) was in the data as "Federal
  Champion Solid (1200 fps)" (the 2026 catalog prints it in the Champion table); renamed "Federal AutoMatch
  Solid" (own product line), the 1240 fps one is now plain "Federal Champion Solid". Every other Federal
  rimfire load in the 2026 catalog is in (the 716 bird-shot load has no ballistics).
- Nov 18 2026 (Zeke): .360 Buckhammer (.358 bullets; 9 loads: Remington Core-Lokt SP 180 / 200, Core-Lokt Tipped
  180, Core-Lokt Copper 160, Subsonic 250 BHP; Federal Power-Shok 180 / 200, HammerDown 220; Fiocchi Field Dynamics 200)
  and .400 Legend (.400 bullets; 6 loads: Winchester Deer Season XP 190, Power-Point 215, Super Suppressed 300;
  Remington Core-Lokt 210; Hornady American Whitetail 210; Nosler Whitetail Country 215), from the 2026 catalogs.
  Federal's catalog misprints 360BHBS as "1,197" fps: 2200 (Lucky Gunner listing, 100 yd figure). Hornady 82461 BC fitted
  to the catalog's downrange speeds; Remington's subsonic (1030 fps) from its launch note, BC scaled. Powder charges
  estimated (60 ft-lbs per grain), most prices estimated. Barrel limit 22 in for both. Left out: Barnes .400 Legend
  (no published velocity). Sources in added_loads_sources.tsv.
- Nov 18 2026 (Zeke, same evening): 7x57mm Mauser (6 loads), .32 Winchester Special (5), .338 Federal (4),
  30 Super Carry (8, Handgun) and .45 GAP (2, Handgun) from the 2026 Federal, Remington, Winchester, Hornady, Nosler,
  CCI and Speer catalogs. BCs the catalogs don't print fitted to their downrange speeds (Federal / Remington handgun
  tables step 25 yd, CCI / Speer 50 yd). New Nosler line "E-Tip" (Nosler E-Tip Lead-Free). No 30 Super Carry / .45 GAP
  PCC rows (no carbines). Remington UMC .357 Magnum 125 SJHP R23970 (the catalog misprints it JSP) also added.
- Nov 18 2026 (Zeke, later): 17 more cartridges, 53 loads from the 2026 catalogs (Nosler Product Guide, Hornady,
  Federal, Remington, Winchester): .17 Hornet, .17 Remington, .22 Nosler, .25-20 / .32-20 / .38-40 Winchester,
  .257 / .270 Weatherby Magnum, .264 Winchester Magnum, 6.5-284 Norma, .280 Ackley Improved, 7mm Backcountry,
  .300 H&H Magnum, 8mm Remington Magnum, .405 Winchester, .450 Marlin (rifle) and .38 S&W (Handgun). Nosler's guide
  prints no BC: fitted to its 100 yd steps; Nosler NCA / TGA rows with the same bullet and speed are one load. New
  Nosler lines Ballistic Tip and Varmageddon. Not added (no catalog figures): 7mm Weatherby Magnum, 6.5 Weatherby
  RPM, and Weatherby's own loads (weatherby.com).
- Dec 5 2026 (Zeke: "check for new loads/products"): 75 loads. Nosler ASP (the old Match Grade handgun JHPs
  renamed, plus the 2026 revolver loads; nosler.com product pages, BCs from the ASP bullets; the 9mm 115 and .40 180
  pages are gone, so those two are out), Remington Core-Lokt Handgun (5, remington.com, now readable) and 7mm Backcountry
  (Core-Lokt PSP, Core-Lokt Tipped, Premier Long Range Speer Impact), Barnes Harvest Collection 2026 additions (6mm ARC,
  7mm-08, 7mm PRC, .223, the straight-wall Sierra Pro-Hunter loads, Big Woods Bucks .308 / .30-06 180 RN; velocities from
  retailer listings, BCs from the Sierra bullets), Federal Subsonic Fusion Tipped 6.5 Creedmoor, Buffalo Bore for the
  thin cartridges (.32-20, .38-40, .405, .450 Marlin), Fiocchi Cowboy Action .38 S&W (Fiocchi calls it "38 S&W Short").
  Weatherby Select / Select Plus from Weatherby's ballistic chart (weatherby.com, 9/30/20 price list: the newest
  one published; 26 in barrels; price = its list price x1.3, an estimate) for .257 / .270 / .300 Wby and three new
  cartridges, 7mm Weatherby Magnum, 6.5 Weatherby RPM and 6.5-300 Weatherby Magnum (Weatherby-only so far). PCC
  "(est.)" rows for the new handgun loads of carbine cartridges. Product lines: Nosler ASP, Remington Core-Lokt
  Handgun / Premier Long Range, Weatherby Select / Select Plus. Sierra #2755 (155 gr FN Pro-Hunter) is .355, not .358.
  Not added: Winchester Supreme Long Range 7mm PRC 180 and Remington Hard Cast .357 / .44 / 9mm (no published
  velocity found), Weatherby's other cartridges (.240, .30-378, .340, .378, .416, .460, .224 Wby) and Fiocchi
  Heritage 7.62x25mm Tokarev / .30 Luger (not app cartridges).
- Still Hornady-only (no other maker in the catalogs): .22 ARC, .25 Creedmoor, .30 T/C, .338 ARC,
  7mm STW. .480 Ruger could use Buffalo Bore data.

## Known to-dos
- The generic "typical" rows (7.62x54mmR, 5.45x39mm, 7.62x25mm Tokarev, .38 Super, .32 S&W Long)
  were taken out of Compare Loads (Oct 2026); with Compare Cartridges gone they are only in
  ammo_*.csv. They could come back as branded loads from steel-case import data (Wolf, Tula, PPU).
- The Load Dictionary (rifle/handgun) also lists every ammo_*.csv cartridge that has no factory
  loads (with_handload_only / withHandloadOnly), e.g. .32-40 Winchester, so it can hold handloads.

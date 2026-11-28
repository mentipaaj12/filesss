# Dhawath menu: designer and printer handover

The menu is designed and the prices are final, including the cover. **Your job is to:**

1. add the food photos;
2. fit the menu to the real card size;
3. print it.

Don't change the logo, colours, fonts, wording or prices without the owner's approval.

## 1. Which folder to use

| Folder | Size |
|---|---|
| `A5/` | 148 × 210 mm trim, 3 mm bleed (document 154 × 216 mm) |
| `A4/` | 210 × 297 mm trim, 3 mm bleed (document 216 × 303 mm) |

- **Measure the card that goes into the menu folder,** then use the folder that matches.
- **If the card is another size,** see section 5.
- **Both folders hold the same 14 pages**, in the same order with the same content. A4 has larger text.

## 2. What is in each folder

| File | What it is for |
|---|---|
| `dhawath-menu-*-all-pages.pdf` | **The master.** The cover and all 13 inner pages, exactly as they should print. If anything you see differs from this PDF, the PDF is right. |
| `svg/` | **Editable files**, one per page plus the cover. All text is live. The logo and fonts are embedded, so the files open correctly anywhere. |
| `dhawath-menu-cover-*-print.pdf` | The cover alone, for printing it on card stock. |
| `previews/` | PNG images of every page. **Only for viewing**, e.g. on WhatsApp. Never print from these. |
| `dhawath-menu-*-overview.png` | Every page on one sheet. |

### "The SVG looks different from the PNG": why, and the fix

- **In a web browser** (Chrome or Edge), an SVG looks exactly like the PNG and the PDF.
- **In Illustrator, CorelDRAW or Inkscape**, the text uses fonts installed on the computer. If the two fonts aren't installed, the text appears in a substitute font, so spacing and the dotted lines look wrong. **Nothing is broken.** Install the two fonts below, then reopen the file.
  - **DM Serif Display** (headings and prices)
  - **Instrument Sans** (dish names)

  Both are free on fonts.google.com under the SIL Open Font License.
- **Earlier copies** that were moved into other folders lost their font and logo links. That is fixed: the files in `svg/` now carry everything inside them.

## 3. Page order

| # | Page |
|---|---|
| 0 | Cover |
| 1 | Veg Starters |
| 2 | Chicken Starters |
| 3 | Egg Starters + Egg Curries |
| 4 | Kabab (Half / Full) + Prawns Starters |
| 5 | Fish + Fish & Prawn Curries |
| 6 | Veg Curries |
| 7 | Chicken Curries |
| 8 | Mutton Starters + Mutton Curries |
| 9 | Dum Biryani (Plate / Handi) |
| 10 | Family Packs Only Rice |
| 11 | Fried Rice + Rotis |
| 12 | Family Pack With Roti |
| 13 | Biryani Jumbo Packs + Beverages + Thank you |

The old printout fitted the menu into 11 pages with small text. This design uses 13 inner pages so that the dish names stay at 12 pt or larger (14 pt on A4). **Don't squeeze it back into 11 pages by shrinking the text.**

## 4. Adding the photos (the main task)

Each gold-ringed circle marked "PHOTO" is a slot. Use only real photos of Dhawath's own food. Never use stock images.

**Method A, simplest: no text editing.**

1. Open `dhawath-menu-*-all-pages.pdf` in Illustrator or CorelDRAW.
2. Place each photo, make a circle the same size as the beige disc, and use it as a clipping mask (PowerClip in CorelDRAW).
3. Put the photo above the beige disc and below the gold ring.
4. Type the dish's name over "Dish name" under the circle. On page 12, the dish name is already there.
5. Export the print PDF.

**Method B: in the SVG.** Each photo group in `svg/*.svg` contains a comment with the exact `<image …>` line to paste in. It already has the right position, size and circular clip. Then delete the beige disc and the "PHOTO" label.

**Rules:**

- **Keep every circle the same size on a page**, and keep the gold ring and the thin outer line.
- **If you don't have a photo for a circle, delete the whole circle** and its caption. Don't leave an empty slot.
- **The caption must name the dish actually shown.**

## 5. Fitting a different card size

**Same shape as A4/A5** (for example B5, 176 × 250 mm):

1. Start from the A5 file.
2. Set the artboard to the trim size plus 3 mm on every side.
3. Scale everything except the burgundy background and frame, from the page centre.
4. Redraw the background and frame to the new edge: burgundy to the bleed, and the ivory panel 3–4 mm inside the trim (A5 uses 3 mm, A4 4 mm).

**Other shapes:** start from the A4 files and re-space the rows.

**Always keep these minimum sizes:**

| Text | Minimum |
|---|---|
| Dish names | 12 pt |
| Prices | 12 pt |
| Category headings | 24 pt |
| Small notes and captions | 9 pt |

If a page doesn't fit, move dishes to another page. Never shrink the text.

## 6. Printing

- **Bleed:** 3 mm on every side is already in the files. Add crop marks when exporting.
- **Colour:** the files are RGB. Convert to the press's CMYK profile and **get one paper proof** before the full run. Check:
  - the burgundy, which can turn muddy;
  - the gold, which prints as warm ochre unless you use foil;
  - the green and brown veg/non-veg marks.
- **Read the proof at 100% size** under the restaurant's evening lighting.
- **Finish:** a matt or soft-touch lamination keeps the burgundy rich and resists stains. Gloss shows glare under restaurant lights.

## 7. Owner to confirm before the print run

1. **Fish Biryani:** the printout says Plate **350**, Handi **340**. A handi is cheaper than a plate nowhere else on the menu, so this is probably a typing error. It has been printed as given; please confirm.
2. **Spelling corrections** made from the printout. Undo any you don't want:
   - Chilili Egg → **Chilli Egg**
   - Fry Peices Biryani → **Fry Pieces Biryani**
   - Kheem Biryani Family Pack → **Kheema Biryani Family Pack**
   - Mushroom Birani Family Pack → **Mushroom Biryani Family Pack**
   - Egg Msala → **Egg Masala**
   - Chicken Mejestic → **Chicken Majestic**
   - Chicken Kolapur → **Chicken Kolapuri**
   - CB/MB/Veg./Paneer Biryani **Hundi → Handi**, matching the Dum Biryani page
   - Roti's → **Rotis**
3. **Spellings kept as the restaurant writes them:** Moglai, Afgani, Kolapuri, Omlet, Burji, Burani, Pulka, Zeera and Bone Less. Kheema and Keema are both used. Change these only if the owner wants to.
4. **Footer:** most printout pages say "Any order minimum 15 minutes", and the last two say "Any Order Taken 15 minutes". Every page now uses **"Any order minimum 15 minutes"**.
5. **Price style:** prices are plain numbers (250), without "/-". Add a "₹" or a line such as "All prices in ₹" only if the owner wants one.
6. **Veg/non-veg marks:**
   - green = veg, brown = non-veg (egg counts as non-veg);
   - Plain Biryani is marked veg;
   - Beverages have no mark.

   Confirm whether FSSAI requires the marks for this licence:
   - **If yes**, replace them with the official FSSAI artwork.
   - **If no**, they may be deleted. Move the names 5 mm left.

## 8. Rebuilding (optional)

All the dishes and prices are in `../tools/menu-content.cjs`. `../tools/menu-final.cjs` regenerates every page in both sizes, with the dotted lines refitted. It needs Chrome and the `playwright-core` package:

- `node menu-final.cjs A5 ../final/A5`
- `node menu-final.cjs A4 ../final/A4`

Rebuilding replaces the SVGs, so add the photos **after** any rebuild.

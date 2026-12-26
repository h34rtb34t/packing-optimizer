# Packing Optimizer — User manual

Version 2.3.2

The program helps you arrange pieces inside wooden crates, on pallets and on trucks. It works on this computer: your data are not sent to anyone. The internet is used only to look for updates.
Sizes are always in **millimetres**, weights in **kilograms**. The list at the top changes the language: Italian, English, French, Spanish or Arabic. Arabic is read from the right; the drawings stay as they are. Names you typed yourself are not translated.

## Simple mode (warehouse)

The program opens in simple mode. Four steps:

1. **Pieces**: with + and − choose how many pieces to ship.
2. **Crate**: **Best Fit** (the program chooses it), **From library** or **Made to measure**.
3. **Check**: drag the pieces in the top view, side view or in 3D. Below: Rotate, Lay down, Flip, Lock, Remove. **Arrange** puts everything in order again.
4. **Print**: loading plan as PDF.

The shipment saves itself when you go to step 3. **ADVANCED** opens the full program, **SIMPLE** goes back.

## My company

It opens by itself at the first start; later from the **My company** button on the start page. Type name, contacts, text at the top, text at the bottom, currency and colour, and choose the logo. On the right you see how the printed page will look.

These data appear on screen, in the PDF and in the Excel files. Everything is optional: without them the pages stay neutral. **Save company file…** and **Open company file…** carry the same data to another PC.

The box **Packing list** holds what only the packing lists use: a letterhead picture and a footer picture as wide as the page (PNG or JPG), the place written before the date, and the shipper. Without the pictures the packing list prints name, contacts and the line at the bottom.

## Add from vendor

Brings many objects into the library at once, from the official files downloaded from the vendor's website. It opens from the start page or from the Object Library.

1. Type the **vendor name**. You may add a text in front of the codes and a category.
2. Choose the file:
   - **Excel or CSV**: check above each column what it contains, then the units and the decimal sign. Next time it is ready.
   - **PDF catalogue**: find the page, drag the mouse around the table with its headings, press **Read table**. If the table goes on in the same place type the pages, for example 12-15. Scanned pages cannot be read.
   - **Folder of STEP files**: sizes and shape come from the models, you type the weight.
3. **Check the rows**. New and changed ones are already ticked. **To check** means that a figure looks wrong: look at it before you tick it. **To complete** means that something is missing: type it in the row.
4. **Save the ticked rows**. A backup is made first.

An object already in the library keeps its rules (stacking, turning); name, sizes, weight and notes change.

**Library packs**: one category in a single `.popack` file, to open on another PC.

## Crate prices

**Crate prices** (start page or Crate step): type the price of each crate or pallet, without VAT, in the currency of the **My company** page, and press Enter. It is saved at once, with the date. **History** shows the earlier prices. An empty field means "no price".

If the market changes type the **Change %** (5 raises, -3 lowers), press **Work out for all** or **Work out for the ticked ones**, check the new prices and then **Save new prices**.

**Best Fit** takes the cheapest crate among those that hold everything, but only if all of them have a price. If some price is missing it takes the smallest one and says which prices are missing. Crates are compared with crates and pallets with pallets.

Prices stay in the program: they do not appear in PDF and Excel files.

## Shipments with trucks and Excel

**Starting from the load list**

1. **Load from Excel**. The first time choose the file; then the program remembers it. The file is only read, even while it is open in Excel.
2. Choose the sheet (the first one is the newest). You see the trucks by colour, the packages, the floor needed and what is missing.
3. **Load this sheet**.

**Starting from nothing**: **New truck shipment**, then **+ Truck** and **+ Package**.

**1 Packages and trucks**: check the size of each truck. The one proposed is a usual size: **confirm it with the carrier**. If the floor is too short the row turns red.

For a different truck choose **Custom…** at the end of the list of sizes, type the numbers, give it a name and press **Save size**: it stays in the list for the next shipments. **Remove size from the list** deletes it; trucks that use it keep their numbers.

**2 Check**: one tab per truck, cab on the left and doors on the right. The outline of the truck (or of the container on its chassis) only helps you to see the direction: it is generic and is not part of the checks. Drag the packages, or press **Arrange**. With a package selected:

- **Can carry others**: only then may the program put others on top. At first no package carries others.
- **Truck**: moves the package to another truck.
- **Remove**: leaves it on the ground.

Orange notices are about doors, balance and missing weights. If weights are missing, total weight and balance are not certain.

**3 Print and Excel**: one PDF per truck, and **Export Excel** writes a new list with the same columns, colours and formulas. It never overwrites a file. The headings are in the language of the program; lists with headings in any of these languages can be loaded.

**Packing lists**: **Create packing lists (PDF and Excel)** writes one packing list for each truck that carries packages: "PACKING LIST 1" for the first truck, "2" for the second, and so on. Each one is a PDF and an Excel file with the same content, and the PDF opens by itself.

1. Press **Packing list data…** and type what the office adds: consignee, final destination, customs code, country of origin, documentary credit, Incoterms, carrier, invoice, delivery details for each truck, and the rows of orders, invoices or delivery notes. An empty field prints "N/A". **Save and close** keeps the data with the shipment.
2. For a list in English, French or Spanish, press **Descriptions…** and type the text to print for each line (see below).
3. Choose the **Page**: landscape or portrait. The **Text (pt)** starts at 12 in landscape and 15 in portrait; change it from 8 to 18 when a list must be larger or smaller.
4. Press **Create packing lists (PDF and Excel)**.

What the list takes from the packages:

- Number, kind, sizes in centimetres and weights. A package without a number becomes "U1", "U2"…; without a kind it is "Unpacked" and its first line is its description.
- The lines of a package are numbered 21.1, 21.2…; a line typed one column to the right in Excel is inside the line above it (21.1.1).
- Tags in brackets at the end of a line, such as "(HV-201, HV-202)", go in the column **Tag no.**
- A missing net or gross weight or size prints "n/d", with a note under the table. The totals add up what is there; a missing tare counts as 0.
- With a customs code the table of orders and invoices is printed; without it, or with **Domestic shipment**, the table of delivery notes.

The words of the packing list follow the language of the program in English, Italian, French and Spanish. With Arabic the packing list is in English.

**Descriptions in the language of the list**: the program does not translate. **Descriptions…** shows each description line of the load list once, and beside it a box for the text to print on the packing list in English, French or Spanish.

1. Type the text beside the lines you want, and press **Save and close**.
2. From then on such a line prints with your text, in this shipment and in every later one. Capitals, accents and spacing do not matter; the quantity and the tags are not part of the line.
3. Under an empty box the program may show **Similar, to check:** with the text you saved for a line that is nearly the same, for example the same machine with another model number, and the line it comes from. **Use** puts that text in the box: correct it there. It is never printed unless you use it.
4. If you empty a box that had a text, the program shows **Saved in the glossary:** with that text under the box. **Use** puts it back. A box left empty is saved as empty: **Save and close** then removes that text from the glossary.
5. **Close without saving** closes the descriptions and keeps the glossary as it was.
6. A line left empty prints as written. After the lists are made, the program says how many lines are still like that.

With the program in Italian the list prints the descriptions as written. The texts stay in a file on this PC. **Export glossary…** writes a copy to carry to another PC. **Import glossary…** takes the lines of a copy: it adds what is missing and never replaces a text typed here.

**Packages collected from another place**: when the load list marks packages with the colour of a pickup place, the packing list prints them after the others, under a title with the name of the place ("LOADING IN: …"). To keep one table in the order of the truck, untick **Packages collected from another place under a title with the name of the place** in **Packing list data…**.

**Copy with prices**: in **Packing list data…**, type the **Value of the goods** of a truck beside its delivery details, such as 12500.00 or 12.500,00. The program then writes a second packing list for that truck, "… (with prices)". It has one more column, **Value**, left empty beside each package, and the value of the list in the row "TOTAL PL1:" under the total. The currency is the one of **My company**. A value that cannot be read is reported, and no copy is made.

If the sheet changes in Excel after loading, a notice shows the differences: the update takes them and leaves the packages where they are.

**Files and folders** (start page): load list, output folder, second copy of the backups (network or USB), update folder.

**Save file** / **Open from file…**: carries a shipment to another PC. **Create problem report** prepares a zip file to attach to an e-mail; it also contains the open shipment.

## 1. Installation

1. Double-click `PackingOptimizer_Setup_v2.3.2.exe`. No administrator rights are needed.
2. If Windows warns that the publisher is unknown, choose **More info → Run anyway**.
3. Follow the questions and open the program from the Start menu.

If you uninstall the program your data **stay** in `%LOCALAPPDATA%\PackingOptimizer`.

## 2. The usual round in advanced mode

1. **Crate Library** → New → type inside sizes, tare and payload → **Save**.
2. **Object Library** → New → sizes, weight, rules → **Save**.
3. **New Shipment** → choose the crate, add the pieces → **Save**.
4. Press **Optimise**, choose a solution, check it with **Open in 3D**.
5. Press **Export PDF** and print the loading plan.

## 3. Crate Library

- **Inside** is the usable space. The outside sizes are worked out from the thicknesses.
- **Clearance** is the space to leave free along each wall.
- Payload and maximum gross weight are never exceeded.

## 4. Object Library

- **Orientation**: if the piece must stand, leave "Keep upright".
- **Support**: how much of the base must be supported. "Only on the crate floor" never puts it on other pieces.
- **Maximum load on top**: empty means no limit.
- **Duplicate** makes a copy to change. **Attach photo...** links a reference photo.
- An object still to be reviewed is not used by the calculation.

## 5. 3D Builder

For pieces made of several parts: **Add shape**, type sizes and position, turn by 90° or **Align** to another shape, then **Save**. The object goes to the Object Library, where you can complete the rules.

## 6. Import from CAD

In the 3D Builder press **Import from CAD**. Formats: STEP (`.stp`, `.step`), STL, OBJ.

1. Choose the file. With STL and OBJ also choose the unit.
2. Check the overall size. If the piece lies on its side choose **Y up**.
3. Type name and weight, then **Save to library**.

Inventor files must be exported to STEP first: see [Exporting from Inventor](CAD_EXPORT_EN.md).

## 7. Photo → 3D

1. Photograph the piece from the front, the side or above on a plain background.
2. Type **one known size** and press **Analyse**.
3. Check every size. The label says where it comes from: **Measured**, **Entered** (typed by you), **Estimated** (approximate), **Unknown** (you must type it).
4. Tick "I have checked the sizes" and press **Approve and save**, or **Save for review**.

Sizes taken from photos are estimates: measure the piece before you close a tight crate.

## 8. Optimisation

The program tries many arrangements and shows the best ones. **The optimum is not guaranteed.** If some piece stays out, the reason is written below. **Cancel calculation** stops the search.

In the 3D view: drag to turn, wheel to zoom, click to choose a piece, **Isolate** to see only that one.

## 9. Loading plan in PDF

It contains the crate data, the list of pieces, weight and centre of gravity, the numbered loading sequence and the views. Your company data, the logo and the page number are printed on every page. Load in the order of the numbers. If the file is already open, close it before you save it again.

## 10. Projects

**Projects** shows the saved shipments: find them, open them again, duplicate them and work them out again.

## 11. Settings and backups

In **Settings** you set the tolerances and make a backup. Backups are in `%LOCALAPPDATA%\PackingOptimizer\backups`.

### Settings password

At first there is no password. To set one:

1. Open **Settings**, box **Settings password**.
2. Type the password twice (at least 4 characters) and press **Set password**.

From then on the program asks for it every time you open **Settings**, or **Files and folders** on the start screen. You change or remove it in the same box.

The password prevents changes made by mistake; it does not stop somebody who knows how to open the files of the program.

**Forgotten password:** close the program, open `%LOCALAPPDATA%\PackingOptimizer\config\settings.json` with Notepad, delete the text between the quotes after `"settingsPassword":` (`""` must remain), save and open the program again.

### Light and dark theme

The **Dark theme** / **Light theme** button at the top right changes the colours at once.

### Updates

At start the program looks for a new version and tells you; it installs nothing by itself. You can switch this off in **Settings**.

1. In **Settings**, box **Updates**, press **Check for updates**. If there is a new version, the program asks you to confirm.
2. If you confirm, it makes a backup, downloads the installer, checks its signature, closes, updates itself and opens again.
3. If there are only new objects for the library, it shows them for review: no new installation is needed.

Saved data are not touched. A file without the signature of the publisher is refused.

## 12. What the program does NOT do

It does not check the strength of the crate, the lashing of the load, transport shocks or lifting equipment.
The operator stays responsible for the load.

## 13. If something goes wrong

- The 3D view does not start: update the driver of the graphics card. The rest of the program works.
- A piece is not loaded: read the reason in the optimisation window.
- Unexpected error: close, open again and look at the files in `%LOCALAPPDATA%\PackingOptimizer\logs`.

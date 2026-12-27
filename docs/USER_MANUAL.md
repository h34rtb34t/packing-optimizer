# Packing Optimizer — User manual

Version 2.6.0

The program helps you arrange pieces inside wooden crates, on pallets and on trucks. It works on this computer: your data are not sent to anyone. The internet is used only to look for updates.
Sizes are always in **millimetres**, weights in **kilograms**. The language is chosen in **Tools** (in the full program, at the top): Italian, English, French, Spanish, German or Arabic. Arabic is read from the right; the drawings stay as they are. Names you typed yourself are not translated.

## Simple mode (warehouse)

The program opens in simple mode. The start page asks **What do you want to load?**

- **From Excel list**: the packages are read from your loading list.
- **New shipment**: choose **Into a crate** (pieces from the library) or **Onto a vehicle** (you type the packages).
- **Recent shipments**: click a line to open it. The three dots beside it hold **Save file** and **Delete**.

After that there are always the same four steps, shown at the top. Press **Next** to go on, or click a step to go straight to it.

| | Crate | Vehicle |
|---|---|---|
| **1 What?** | Press + beside each piece you want to load. | Type each package: contents, size, gross weight. |
| **2 In what?** | **Best Fit**, **From library** or **Made to measure**. | Pick the picture of the vehicle, then its size. |
| **3 Check** | See the arrangement and correct it by hand. | The same. |
| **4 Finish** | Print the loading plan as PDF. | Tick what you need, then press **Create**. |

The shipment saves itself. **Start** goes back to the start page, **Tools** opens language, theme, prices, company, updates and folders, **Advanced** opens the full program. What is needed less often is behind **More** at the bottom and **Details** at the top. **Esc** closes what is open at the side.

### Moving the load by hand

The coloured line at the top of **Check** says how things stand: green, everything fits; orange, something to know; red, something to correct.

Drag a package in the drawing from above, in the one from the side, or in **3D**. It works the same way everywhere:

1. Near a wall or another package it goes flush by itself. Hold **Ctrl** to place it freely.
2. It stops against the side of another package.
3. If you keep pushing, it climbs on top, but only when the package below may carry others and there is enough height. Otherwise it stays beside it and the line at the top says why.
4. Dragged outside, it waits beside the load. **Put back** at the bottom brings it in again.
5. A package with another one on top stays where it is: move the upper one first.

In 3D, drag an empty place to turn the view and use the wheel to zoom.

Click a package to see its buttons: **Rotate**, **Lock**, **Remove** and **More**. **Lock** keeps it where it is: it cannot be dragged and **Arrange** does not move it. It shows a small padlock, and the button reads **Unlock** until you press it again. **Undo** (Ctrl+Z) takes back the last change. **More → Arrange** at the bottom puts everything in order again.

## My company

It opens by itself at the first start; later from **Tools → My company**. Type name, contacts, text at the top, text at the bottom, currency and colour, and choose the logo. On the right you see how the printed page will look.

These data appear on screen, in the PDF and in the Excel files. Everything is optional: without them the pages stay neutral. **Save company file…** and **Open company file…** carry the same data to another PC.

The box **Packing list** holds what only the packing lists use: a letterhead picture and a footer picture as wide as the page (PNG or JPG), the place written before the date, and the shipper. Without the pictures the packing list prints name, contacts and the line at the bottom.

## Add from vendor

Brings many objects into the library at once, from the official files downloaded from the vendor's website. It opens from **Tools** or from the Object Library.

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

**Crate prices** (in **Tools**): type the price of each crate or pallet, without VAT, in the currency of the **My company** page, and press Enter. It is saved at once, with the date. **History** shows the earlier prices. An empty field means "no price".

If the market changes type the **Change %** (5 raises, -3 lowers), press **Work out for all** or **Work out for the ticked ones**, check the new prices and then **Save new prices**.

**Best Fit** takes the cheapest crate among those that hold everything, but only if all of them have a price. If some price is missing it takes the smallest one and says which prices are missing. Crates are compared with crates and pallets with pallets.

Prices stay in the program: they do not appear in PDF and Excel files.

## Shipments with vehicles and Excel

**Starting from the load list**

1. **From Excel list**. The first time choose the file; then the program remembers it. The file is only read, even while it is open in Excel.
2. Choose the sheet (the newest one is already chosen). You see the vehicles by colour, the packages, the floor needed and what is missing.
3. **Load this sheet**.

**Starting from nothing**: **New shipment**, then **Onto a vehicle**.

A new shipment is saved after the first change: one opened by mistake and left as it was does not stay in the list.

**1 What?** One line for each package. **Add a package** adds a line. A field that is still needed is coloured, and the line under the title says what is missing. The three dots beside a line open the rest: all the contents, number, kind, tare, net weight, **Can carry others**, and copy or remove.

**More than one vehicle in a shipment.** Above the list there is a button for each vehicle, in the colour of the Excel list; the small square beside each package has the same colour.

- **Press** a button: the packages are grouped vehicle by vehicle. **Order of the list** goes back to the order before.
- **Drag** a button to change the order. The first is PACKING LIST 1, the second PACKING LIST 2. A vehicle without packages does not count.
- **Three dots** on the button: **Select** shows the packages of that vehicle only, **Hide** takes them off the screen without deleting anything (the button stays grey: press it to see them again), **Delete** deletes the vehicle with all its packages at once. **Undo** brings it back as it was, for as long as the shipment stays open.
- **Three dots** on a package: pick a colour and the package goes to that vehicle.

The order and the hidden vehicles are saved with the shipment. If the Excel sheet is changed later and you press **Update**, vehicles and packages deleted here but still in the sheet come back.

There the contents are a table with the same columns as the packing list: **Qty**, **Description**, **Tags**. There is always an empty line at the end for the next entry; **Enter** goes to the next line. Separate several tags with a comma. You can paste a whole list, from Excel too: each line becomes an entry. A line written in full, such as "5 valves (V-101, V-102)" or "- 2 brackets", goes to its columns by itself.

**2 In what?** Pick the picture, then the size. The figures are usual or published ones: **confirm them with the carrier or on the vehicle**. If the floor is too short the program says so.

Under **More**:

- **Name**, **Date** and **Hour** of the trip.
- The sizes, for a vehicle that is not in the list. Type them, give them a name and press **Save size**: they stay under **My sizes** for the next shipments. **Remove size from the list** deletes them; shipments that use them keep their numbers.
- **Wheel arches**: the width of the floor between them, in mm. Empty when there are none. The program tells you which packages are too wide to pass between them, and which stand against a wall, where the arches may be in the way.
- **Limit kg**: how much the vehicle may carry. Two sizes, Daily 17.5 and 19.6 m³, have none: type it from the registration document. Until then the program says that it is missing and does not check the weight.
- **Another vehicle**: for a load that needs more than one. Each package can then choose its own in step 1.

Sizes marked **(typical)** are common bodies of small trucks. Their door is not known: the program uses the inside size and says **Door not checked** until you type the door.

**3 Check.** Cab on the left and doors on the right. The outline of the vehicle only helps you to see the direction: it is generic and is not part of the checks. With more than one vehicle, its button under the drawings shows it. Moving the packages is explained in [Moving the load by hand](#moving-the-load-by-hand). In the menu **More** of a package:

- **Can carry others**: only then may another package go on top. At first no package carries others.
- **Move to…**: puts the package on another vehicle.

**Show the loading**: in the **3D** view, the button at the bottom shows the load one package at a time, in the order of the loading plan. The package that comes in is orange. With the bar you go back, pause, go forward and go faster; **✕** closes it. Meanwhile you can turn the view, but not move the packages. It works the same way for crates, with the pieces coming down from above.

The orange line is about doors, wheel arches, balance, a missing load limit and missing weights. If weights are missing, total weight and balance are not certain.

**4 Finish.** Tick what you need and press **Create**:

- **Loading plan**: one PDF per vehicle.
- **Packing list**: one for each vehicle, as PDF and Excel (see below).
- **Excel list**: a new load list with the same columns, colours and formulas. It never overwrites a file. The headings are in the language of the program; lists with headings in any of these languages can be loaded.
- **Label**: one PDF per vehicle with a sheet A4 landscape for each package: large number, consignee, contents, weights and sizes. **Two copies per package** prints two and stays chosen for the next time. **Hide the contents** leaves the contents out of the sheet and out of the code; it is always off at first.
- **Tablet view**: it is there only when you turn it on in **Settings** (see below).

With more than one vehicle, under **For which vehicles?** each one has its own tick: documents are made only for those ticked. A vehicle hidden in step 1 starts without a tick; you can put it by hand. The numbers of the packing lists do not change if you leave one out.

The files open by themselves, and **Open folder** shows where they are.

**Labels**:

- The number is that of the package, as in the Excel list. A package without a number becomes "U1", "U2"… as on the packing list, and the program says so before it creates the file: that number changes when you change the list. For a fixed number, type it in step 1.
- A missing weight or size leaves a line to fill in with a pen.
- When there are many contents the text gets smaller; what does not fit is counted, with "see packing list".
- The square code is read with the camera of a phone, without internet: it holds the same text as the label.
- The words follow the language of the packing list.

**Tablet view**: in the full program open **Settings**, tick **Show 'Tablet view' in the last step of a vehicle** and press **Save Settings**. **Create** then writes one `.html` file per vehicle, to copy to the tablet and open in its browser, without internet. It shows one package at a time in loading order, with its place in the drawing. Press **Loaded** to go to the next one. The ticks stay on that tablet and do not come back to the program. Some tablets do not open these files or do not remember the ticks: try it before you rely on it.

**Packing lists**: with **Packing list** ticked, **Create** writes one packing list for each vehicle that carries packages: "PACKING LIST 1" for the first one, "2" for the second, and so on. Each one is a PDF and an Excel file with the same content.

1. Under **For the packing list** type what the office adds: consignee, final destination, carrier, country of origin, Incoterms, invoice number. **All data** opens the rest: customs code, documentary credit, delivery details for each vehicle, and the rows of orders, invoices or delivery notes. An empty field prints "N/A". The data stay with the shipment.
2. For a list in English, French, Spanish or German, press **Descriptions** and type the text to print for each line (see below).
3. Under **More** choose the **Page**: landscape or portrait. The **Text (pt)** starts at 12 in landscape and 15 in portrait; change it from 8 to 18 when a list must be larger or smaller.
4. There you also choose the **Columns**: **Usual**, or a set of your own (see below).
5. Press **Create**.

What the list takes from the packages:

- Number, kind, sizes in centimetres and weights. A package without a number becomes "U1", "U2"…; without a kind it is "Unpacked" and its first line is its description.
- The lines of a package are numbered 21.1, 21.2…; a line typed one column to the right in Excel is inside the line above it (21.1.1).
- Tags typed in the column **Tags** of the package go in the column **Tag no.** as they are. So do tags in brackets at the end of a line of the Excel list, such as "(HV-201, HV-202)".
- A missing net or gross weight or size prints "n/d", with a note under the table. The totals add up what is there; a missing tare counts as 0.
- With a customs code the table of orders and invoices is printed; without it, or with **Domestic shipment**, the table of delivery notes.

The words of the packing list follow the language of the program in English, Italian, French, Spanish and German. With Arabic the packing list is in English.

**Columns of the packing list**: **More → Choose columns…** shows the columns of the list.

1. Untick the columns not to print. The descriptions always stay, and at least four columns must remain.
2. Move a column with the arrows: the first line is the first column on the left.
3. Type another title where you need one. It applies to the language of the list shown there; an empty box keeps the usual title.
4. Give the columns a name and press **Save and close**. The next packing lists use them until you choose others. **Delete** takes them off the list.

Without the column **Tag no.** the tags are printed in brackets after the description. The column with the value stays last. The usual columns cannot be changed, so you can always go back to them.

**Descriptions in the language of the list**: the program does not translate. **Descriptions** shows each description line of the load list once, and beside it a box for the text to print on the packing list in English, French, Spanish or German.

1. Type the text beside the lines you want, and press **Save and close**.
2. From then on such a line prints with your text, in this shipment and in every later one. Capitals, accents and spacing do not matter; the quantity and the tags are not part of the line.
3. Under an empty box the program may show **Similar, to check:** with the text you saved for a line that is nearly the same, for example the same machine with another model number, and the line it comes from. **Use** puts that text in the box: correct it there. It is never printed unless you use it.
4. If you empty a box that had a text, the program shows **Saved in the glossary:** with that text under the box. **Use** puts it back. A box left empty is saved as empty: **Save and close** then removes that text from the glossary.
5. **Close without saving** closes the descriptions and keeps the glossary as it was.
6. A line left empty prints as written. After the lists are made, the program says how many lines are still like that.

With the program in Italian the list prints the descriptions as written. The texts stay in a file on this PC. **Export glossary…** writes a copy to carry to another PC. **Import glossary…** takes the lines of a copy: it adds what is missing and never replaces a text typed here.

**Packages collected from another place**: when the load list marks packages with the colour of a pickup place, the packing list prints them after the others, under a title with the name of the place ("LOADING IN: …"). To keep one table in the order of the truck, untick **Packages collected from another place under a title with the name of the place** in **All data**.

**Copy with prices**: in **All data**, type the **Value of the goods** of a truck beside its delivery details, such as 12500.00 or 12.500,00. The program then writes a second packing list for that truck, "… (with prices)". It has one more column, **Value**, left empty beside each package, and the value of the list in the row "TOTAL PL1:" under the total. The currency is the one of **My company**. A value that cannot be read is reported, and no copy is made.

If the sheet changes in Excel after loading, a notice shows the differences: the update takes them and leaves the packages where they are.

**Files and folders** (in **Tools**): load list, output folder, second copy of the backups (network or USB), update folder.

**Save file** (three dots beside a recent shipment) and **Tools → Open from file…** carry a shipment to another PC. **Tools → Create problem report** prepares a zip file to attach to an e-mail; it also contains the open shipment.

## 1. Installation

1. Double-click `PackingOptimizer_Setup_v2.6.0.exe`. No administrator rights are needed.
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

From then on the program asks for it every time you open **Settings**, or **Files and folders** in **Tools**. You change or remove it in the same box.

The password prevents changes made by mistake; it does not stop somebody who knows how to open the files of the program.

**Forgotten password:** close the program, open `%LOCALAPPDATA%\PackingOptimizer\config\settings.json` with Notepad, delete the text between the quotes after `"settingsPassword":` (`""` must remain), save and open the program again.

### Themes and colours

Choose the theme in **Tools** (in the full program, from the list at the top right): **Light**, **Dark**, **Ocean**, **Forest**, **Sand**, **Graphite** or **High contrast**. The colours change at once and the choice is kept.

For colours of your own, press **Tools → Themes and add-ons**:

1. Choose the theme to start from.
2. Under **My colours** choose background, panels, text, side strip and main buttons: click a sample or type the six digits of a colour, such as 1F5FA8. The program shows them while you choose.
3. Press **Save**. They are in the list of themes as **My colours**. **Undo** goes back to the theme in use.

A text that could not be read on the colours chosen is made lighter or darker by itself. The colour of **My company** goes on the buttons of the themes of the program, except **High contrast**. **My colours** and the themes of add-ons keep their own.

### Add-ons

An add-on is a file, `.poaddon`, that adds things to the program: themes, truck sizes, objects, crates, packing list columns and languages. It holds only data, never programs. The add-ons are kept with your data and an update does not touch them.

- **Import file…** in **Themes and add-ons** reads the file, shows what is in it and asks before adding it. A file with a mistake is refused, and the program says where the mistake is. An add-on with the same name replaces the one before.
- **Switch off** takes its things away without deleting the add-on; **Switch on** brings them back. **Remove** deletes it from this PC.
- Objects and crates you already have are never replaced. When an add-on is switched off or removed, the objects and crates you changed stay, and so do the crates that a shipment uses or that have a price.
- **Make an add-on**: type a name, tick what to put in it (your colours, your truck sizes, your packing list columns, a category of objects or crates) and press **Save add-on…**. Import the file on another PC.
- **File for a new language…** writes a file with every text of the program in Italian and in English. Change the English texts into the new language, the name and the code of the language (`"culture"`), and import it. A text left out stays in English. Leave the parts in curly brackets, such as `{0}`, as they are.

### Updates

At start the program looks for a new version and tells you; it installs nothing by itself. You can switch this off in **Settings**.

1. Press **Tools → Check for updates** (in the full program: **Settings**, box **Updates**). If there is a new version, the program asks you to confirm.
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

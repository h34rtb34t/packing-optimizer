<p align="center">
  <img src="images/banner.png" alt="Packing Optimizer: loading plans for crates, pallets, trucks and containers" width="100%">
</p>

<p align="center">
  <a href="https://github.com/h34rtb34t/packing-optimizer/releases/latest"><img src="https://img.shields.io/github/v/release/h34rtb34t/packing-optimizer?label=Download&style=for-the-badge&color=d9822b" alt="Download the latest version"></a>
  <img src="https://img.shields.io/badge/Windows%2011-64%20bit-1f5fa8?style=for-the-badge" alt="Windows 11, 64 bit">
  <img src="https://img.shields.io/badge/Administrator-not%20needed-2e7d32?style=for-the-badge" alt="No administrator rights needed">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#start">Start</a> ·
  <a href="#pack-a-crate-in-four-steps">Pack a crate</a> ·
  <a href="#load-a-truck-from-an-excel-list">Load a truck</a> ·
  <a href="#load-a-van">Load a van</a> ·
  <a href="#packing-lists">Packing lists</a> ·
  <a href="#try-it-with-the-sample-files">Sample files</a> ·
  <a href="docs/USER_MANUAL.md">Manual</a> ·
  <a href="docs/MANUALE_UTENTE.md">Manuale in italiano</a>
</p>

**Packing Optimizer works out how to load your goods and prints the plan for the people who load them.** Choose the pieces, let the program find the crate and the arrangement, correct it by hand if you wish, and print a loading plan with your own logo.

## What it does

| You need | The program |
|---|---|
| **Crates and pallets** | Finds the smallest crate that holds everything, or the cheapest one once you have entered your prices. |
| **Vans, trucks and containers** | Arranges the packages of a whole shipment, vehicle by vehicle, and shows weight, balance and free floor. 39 usual sizes to choose from, and your own. |
| **Four steps** | What? – In what? – Check – Finish. One main button in each step, for a crate as for a vehicle. |
| **Move by hand** | Drag a piece in the drawings or in 3D. It goes flush with walls and neighbours, stops against them, and climbs on top only where that is allowed. |
| **Checks while you work** | Overlaps, support, weight, doors and balance are checked every time you move a piece. |
| **Excel in, Excel out** | Reads a load list from Excel and writes a new one with the same columns and colours. |
| **Packing lists** | One packing list for each truck, as PDF and as Excel, with consignee, customs code, Incoterms, orders and invoices. Your own descriptions in the language of the list, and a copy with prices. |
| **Labels** | An A4 label for each package: large number, consignee, contents, weights and a code to scan with a phone. |
| **Vehicles by colour** | A coloured button for each vehicle: group the packages, drag to set the order, select, hide or delete. Documents only for the vehicles you tick. |
| **See the loading** | The load is put in place in 3D, one package at a time, in the order of the plan. |
| **Printed loading plans** | PDF with views from above and from the side, the loading order and the position of every piece. |
| **Six languages** | English, French, Spanish, German, Italian and Arabic, on screen, in PDF and in Excel. The manual is in English and Italian. |
| **Your company** | Your logo, texts and colour on screen, in PDF and in Excel. Seven themes, or your own colours. |
| **Library included** | 40 crates and pallets, and more than 1,500 parts: pumps, burners, fans, motors, valves and others. |
| **Vendor catalogues** | Adds new parts from Excel or CSV price lists, tables in PDF catalogues and folders of STEP models. |

### In six languages

Choose the language in **Tools**. Arabic is read from the right; the drawings stay as they are.

<img src="images/languages.png" alt="The list of pieces in French and the crate check in Arabic" width="100%">

## Install

1. **[Download the latest version](https://github.com/h34rtb34t/packing-optimizer/releases/latest)**: under *Assets*, take the file `PackingOptimizer_Setup_v….exe`.
2. Double-click it. No administrator rights are needed.
3. Windows may show **Windows protected your PC**, because the installer has no paid certificate. Choose **More info**, then **Run anyway**.
4. At the first start, enter your company data or skip the page. You can change it later with **Tools → My company**.

> [!NOTE]
> On a company PC the IT department may allow only approved programs. If Windows offers no **Run anyway**, ask them.

## Start

The start page asks what you want to load. Choose **From Excel list** if you have a load list, or **New shipment** to type it. Your last shipments are below: click one to go on with it.

<img src="images/start.png" alt="Start page with the choices From Excel list and New shipment, and three recent shipments" width="100%">

A new shipment goes into a crate or onto a vehicle:

<img src="images/crate-or-vehicle.png" alt="The two choices Into a crate and Onto a vehicle" width="100%">

After that there are always the same four steps, shown at the top: **What? – In what? – Check – Finish**. **Next** goes on, a click on a step goes straight to it. What is needed less often is behind **More**, **Details** and **Tools**.

## Pack a crate in four steps

**Example:** two pumps with motors, seven valves, spare parts and small boxes. 19 pieces, 579 kg.

### 1. What?

Search by code or name and press **+** for each piece to ship.

<img src="images/pieces.png" alt="List of valves with codes, sizes, weights and plus and minus buttons" width="100%">

### 2. In what?

**Best Fit** lets the program choose. You can also take a crate **From library**, or type the inside sizes with **Made to measure**.

### 3. Check

The program chose a wooden crate of 1500 × 1200 × 1200 mm and arranged all 19 pieces. The line at the top says how things stand: green, everything fits; orange, something to know; red, something to correct.

<img src="images/check-crate.png" alt="Crate seen from above and from the front, with the message Everything fits and the buttons Rotate, Lock, Remove and More beside the chosen piece" width="100%">

Click a piece to turn, lock or remove it. To move it, see [Move the load by hand](#move-the-load-by-hand). **More → Arrange** puts everything in order again.

### 4. Finish

Press **Print**. The PDF lists the pieces, the loading order, the position of each piece and the centre of gravity, with drawings from every side.

<img src="images/crate-plan.png" alt="Three pages of a loading plan: lists, top and front view, side and overall view" width="100%">

## Load a truck from an Excel list

**Example:** 13 packages for one customer, on a truck and in a 20-foot container.

### 1. Start from your list

Each colour in the list is one vehicle. Every row has the package, its sizes and its weights.

<p align="center"><img src="images/load-list.png" alt="Excel load list with 13 packages in two colours" width="80%"></p>

### 2. Load it

Press **From Excel list**, choose the file and the sheet. You see at once how many packages each vehicle carries, how much floor they need and what is missing. Your file is only read, never changed.

<img src="images/excel-import.png" alt="The sheet read by the program: one truck and one container" width="100%">

Press **Load this sheet**. A coloured button for each vehicle now stands above the packages:

- **Press** it to bring the packages together vehicle by vehicle. **Drag** it to put the vehicles in the order you want.
- The three dots on it open **Select**, to see only that vehicle, **Hide** and **Delete**. A deleted vehicle comes back with **Undo**.
- The colours are the ones of your list. To move a package to another vehicle, choose the vehicle in its row, or its colour under the three dots.

<img src="images/vehicles.png" alt="List of packages with a coloured button for the container and one for the truck above it, grouped by vehicle" width="100%">

### 3. Check every vehicle

Cab on the left, doors on the right. In this example the truck carries 8,980 kg of the 24,000 allowed. The buttons below the drawing change from one vehicle to the other.

<img src="images/truck-check.png" alt="Truck seen from above and from the side with nine packages" width="100%">

#### See how it is loaded

In **3D**, press **Show the loading**. The packages come in from the doors one at a time, in the order of the printed plan. Pause, go back, go forward or faster with the bar at the bottom.

<img src="images/loading-show.png" alt="Truck in 3D while it is loaded: package 8 comes in from the doors, a bar below shows 7 of 9" width="100%">

#### Move the load by hand

Drag a package in the drawing from above, in the one from the side, or in **3D**. It works the same way everywhere:

- Near a wall or another package it goes flush by itself. Hold **Ctrl** to place it freely.
- It stops against the side of another package. Keep pushing and it climbs on top, if the one below may carry it and there is enough height. Otherwise the program says why.
- Dragged outside, it waits beside the load until you put it back.
- A package with another one on top stays where it is: move the upper one first.

In 3D, drag an empty place to turn the view and use the wheel to zoom.

<img src="images/truck-3d.png" alt="Truck load in 3D" width="100%">

### 4. Finish

Tick what you need and press **Create**: a loading plan for each vehicle, the packing lists, and the Excel list with the changes you made. With more than one vehicle, tick those you want documents for.

Tick **Label** for one A4 sheet per package, to stick on it. A missing weight leaves a line for the pen. **Two copies per package** and **Hide the contents** are beside it.

<img src="images/truck-finish.png" alt="Last step with the choices Loading plan, Packing list, Excel list and Label, the two vehicles to tick and the message with the files saved" width="100%">

One label, printed on A4:

<p align="center"><img src="images/label.png" alt="Label of a package: logo, shipment, large number, consignee, contents, weights, size and a code to scan" width="70%"></p>

The loading plan shows the packages in the order in which they are loaded:

<p align="center"><img src="images/truck-plan.png" alt="Printed truck loading plan" width="70%"></p>

> [!NOTE]
> The list has 39 sizes: vans, small trucks, large trucks and containers. The figures are usual or published ones; names of vehicles only say which size it is. Confirm the real sizes with the carrier.

### Packing lists

One packing list for each truck: "PACKING LIST 1" for the first, "2" for the second. Each one is a PDF and an Excel file with the same content.

1. In **4 Finish**, tick **Packing list**. Type there what the office adds: consignee, destination, carrier, country of origin, Incoterms and invoice. **All data** opens the rest: customs code, delivery details, and the rows of orders and invoices. An empty field prints "N/A". The data stay with the shipment. For a copy with prices, type the **Value of the goods** of the truck beside its delivery details.

<img src="images/packing-list-data.png" alt="Form with the data of the packing lists: consignee, final destination, customs code, Incoterms, carrier, invoice and delivery details" width="100%">

2. When the load list is written in another language than the packing list, press **Descriptions**. Each description line is shown once: type beside it the text to print, and press **Save and close**. The program does not translate. It remembers what you type, for this shipment and for the next ones; a line left empty prints as written. For a line that is nearly one you saved before, for example the same machine with another model number, the saved text is offered under the box as **Similar, to check**: press **Use** and correct it. If you empty a box by mistake, its text is shown under it as **Saved in the glossary** and **Use** puts it back; **Close without saving** leaves everything as it was.

<img src="images/packing-list-descriptions.png" alt="Descriptions panel: on the left the lines as written in the load list, on the right the text typed for the packing list; under one emptied box its saved text is offered again, under another empty box a similar saved text, each with the button Use; at the top the buttons Import glossary, Export glossary, Close without saving, Save and close" width="100%">

3. Under **More** you choose the page, landscape or portrait, the text size and the columns.
4. Press **Create**.

<img src="images/packing-list-print.png" alt="Step Finish with Loading plan and Packing list ticked, the data for the packing list and the message with the files saved" width="100%">

The list takes number, kind, sizes, weights and contents from the packages:

<img src="images/packing-list.png" alt="Two pages of a packing list: letterhead, consignee and shipper, table of orders, table of packages with sizes and weights, totals" width="100%">

- The lines of a package are numbered 2.1, 2.2… A line typed one column to the right in Excel is inside the line above it (2.1.1).
- Tags typed in the column **Tags** of a package go in the column **Tag no.** So do tags in brackets at the end of a line of the Excel list, such as "(HV-201, HV-202)".
- A missing weight or size prints "n/d", with a note under the table.
- The packing list is in English, Italian, French, Spanish or German, as the program is. With Arabic it is in English.
- The typed descriptions are your **glossary**. It is kept on your PC, for English, French, Spanish and German lists. **Export glossary…** and **Import glossary…** carry it to another PC; an import never replaces a text typed there. See [Your glossary](#your-glossary).
- Packages that the load list marks as collected from another place are printed under a title with the name of the place.

**Copy with prices**: for a truck with a value of the goods, the program also writes "… (with prices)". It has one more column for the values and the value of the list under the total.

<img src="images/packing-list-prices.png" alt="Last page of a packing list with prices: packages collected from another place under the title LOADING IN, the column Value and the row TOTAL PL1 under the total" width="100%">

## Load a van

**Example:** four packages, 800 kg, in a large van. No Excel list is needed.

1. Press **New shipment**, then **Onto a vehicle**. Type the packages, one on each line: contents, sizes and weight. A field that is still needed is coloured.

<img src="images/van-packages.png" alt="List of four packages with contents, length, width, height and gross weight" width="100%">

   The three dots beside a package open **More data**. Its contents are a table with the columns of the packing list: quantity, description and tags. You can paste a whole list, from Excel too.

<img src="images/package-contents.png" alt="Panel of one package: a table with quantity, description and tags, four entries and an empty line, below it number, type, tare and net weight" width="100%">

2. In **In what?** click the picture of the vehicle, then its size. The program says at once if the floor is too short for the load.

<img src="images/van-size.png" alt="Pictures of van, small truck, large truck and container, and the sizes of vans below them" width="100%">

3. In **Check** the program has arranged the packages. It names those that are too wide to pass between the wheel arches, and those that stand against a wall, where the arches may be in the way. Drag a package where you want it and press **Lock** to keep it there: the package shows a small padlock.

<img src="images/van-check.png" alt="Van seen from above and from the side: one package is locked and shows a padlock, the button Unlock is lit" width="100%">

<details>
<summary><b>The 34 vans and small trucks in the list</b></summary>

| Vehicle | Inside L × W × H, mm | Between wheel arches, mm | Door W × H, mm | Load limit, kg |
|---|---|---|---|---|
| Doblò / Berlingo / Partner short | 1,817 × 1,527 × 1,200 | 1,229 | 1,241 × 1,196 | 982 |
| Doblò / Berlingo / Partner long | 2,167 × 1,527 × 1,243 | 1,229 | 1,241 × 1,196 | 927 |
| Kangoo short | 1,806 × 1,570 × 1,215 | 1,248 | 1,256 × 1,115 | 677 |
| Kangoo long | 2,230 × 1,570 × 1,215 | 1,248 | 1,256 × 1,115 | 975 |
| Caddy / Transit Connect short | 1,797 × 1,556 × 1,272 | 1,230 | 1,234 × 1,122 | 722 |
| Caddy / Transit Connect long | 2,150 × 1,556 × 1,272 | 1,230 | 1,234 × 1,122 | 734 |
| Scudo / Expert / Jumpy standard | 2,512 × 1,628 × 1,397 | 1,258 | 1,220 × 1,220 | 1,109 |
| Scudo / Expert / Jumpy long | 2,862 × 1,628 × 1,397 | 1,258 | 1,220 × 1,220 | 1,121 |
| Trafic L1H1 | 2,537 × 1,662 × 1,387 | 1,268 | 1,255 × 1,320 | 881 |
| Trafic L2H1 | 2,937 × 1,662 × 1,387 | 1,268 | 1,255 × 1,320 | 1,065 |
| Vito L2 | 2,813 × 1,685 × 1,252 | 1,270 | 1,391 × 1,252 | 819 |
| Vito L3 | 3,016 × 1,685 × 1,252 | 1,270 | 1,391 × 1,252 | 792 |
| Transporter / Transit Custom L1 | 2,602 × 1,777 × 1,267 | 1,392 | 1,335 × 1,267 | 767 |
| Transporter / Transit Custom L2 | 3,002 × 1,777 × 1,267 | 1,392 | 1,335 × 1,267 | 767 |
| Ducato L2H2 | 3,120 × 1,870 × 1,932 | 1,422 | 1,562 × 1,790 | 1,050 |
| Ducato L3H2 | 3,705 × 1,870 × 1,932 | 1,422 | 1,562 × 1,790 | 1,115 |
| Ducato L4H2 | 4,070 × 1,870 × 1,932 | 1,422 | 1,562 × 1,790 | 1,065 |
| Daily 12 m³ | 3,540 × 1,740 × 1,900 | 1,317 | 1,530 × 1,800 | 1,162 |
| Daily 16 m³ | 4,680 × 1,740 × 1,900 | 1,317 | 1,530 × 1,800 | 1,024 |
| Daily 17.5 m³ | 5,125 × 1,740 × 1,900 | 1,317 | 1,530 × 1,800 | — |
| Daily 19.6 m³ | 5,125 × 1,740 × 2,100 | 1,317 | 1,530 × 2,000 | — |
| Sprinter L2H2 | 3,272 × 1,787 × 2,009 | 1,350 | 1,555 × 1,846 | 946 |
| Sprinter L3H2 | 4,410 × 1,787 × 2,009 | 1,350 | 1,555 × 1,846 | 946 |
| Transit L2H2 | 3,044 × 1,784 × 1,786 | 1,392 | 1,565 × 1,648 | 1,027 |
| Transit L3H2 | 3,494 × 1,784 × 1,786 | 1,392 | 1,565 × 1,648 | 1,027 |
| Master L2H2 (until 2024) | 3,030 × 1,765 × 1,894 | 1,380 | 1,580 × 1,820 | 1,206 |
| Master L3H2 (until 2024) | 3,680 × 1,765 × 1,894 | 1,380 | 1,580 × 1,820 | 1,111 |
| Crafter medium, high roof | 3,201 × 1,832 × 1,861 | 1,380 | 1,522 × 1,740 | 881 |
| Crafter long, high roof | 4,051 × 1,832 × 1,861 | 1,380 | 1,522 × 1,740 | 881 |
| 3.5 t box, tail lift (typical) | 4,200 × 2,100 × 2,200 | — | — | 750 |
| 3.5 t tarpaulin, 8 pallets (typical) | 4,200 × 2,200 × 2,300 | — | — | 900 |
| 3.5 t tarpaulin, 10 pallets (typical) | 4,900 × 2,200 × 2,300 | — | — | 900 |
| 7.5 t box, tail lift (typical) | 6,050 × 2,480 × 2,330 | — | — | 2,140 |
| 12 t box, tail lift (typical) | 7,200 × 2,440 × 2,400 | — | — | 4,890 |

Published figures; where two sources differ, the smaller one. A dash means not known: the program says so and lets you type it. "Typical" sizes are common bodies, not one model. Check your own vehicle before loading.

</details>

## Make it yours

All of this is behind **Tools**, at the top right.

**My company**: choose your logo, texts and colour. The preview shows the printed page. The box **Packing list** takes a letterhead and a footer picture as wide as the page, the place written before the date, and the shipper.

<img src="images/company.png" alt="Company page with logo, texts, colour and a preview of the printed page" width="100%">

**Add from vendor**: open the price list of a vendor and check the rows before they enter the library. Here one weight is missing, and the program says so.

<img src="images/vendor.png" alt="Rows read from a price list, one of them marked To complete" width="100%">

**Crate prices**: type the price of each crate, and **Best Fit** takes the cheapest one that holds everything. Prices never appear in PDF or Excel files.

<img src="images/prices.png" alt="Price list of crates" width="100%">

**Themes and colours**: choose one of seven themes, or make one with the colours of your company. Every theme keeps its texts easy to read.

<img src="images/themes.png" alt="Page Themes and add-ons in the theme Sand, with the colours to choose and an add-on" width="100%">

**Columns of the packing list**: print only the columns you need, in the order you want and with your own titles.

<img src="images/packing-list-columns.png" alt="List of the columns with tick boxes, arrows and a box for another title" width="100%">

**Add-ons**: a file can bring themes, truck sizes, objects, crates, packing list columns or a new language. Make one on a PC and import it on the others. An add-on holds only data, never programs, and you can switch it off or remove it at any time.

## Try it with the sample files

Every name and figure in these files is invented.

| File | What to do with it |
|---|---|
| [sample-load-list.xls](examples/sample-load-list.xls) | On the start page press **From Excel list** and choose it. |
| [sample-price-list.csv](examples/sample-price-list.csv) | Press **Tools → Add from vendor**, then the Excel or CSV choice. |
| [sample-add-on.poaddon](examples/sample-add-on.poaddon) | Press **Tools → Themes and add-ons**, then **Import file…**. Open it with Notepad to see how an add-on is written. |
| [sample-crate-loading-plan.pdf](examples/sample-crate-loading-plan.pdf) | See what the program prints for a crate. |
| [sample-truck-loading-plan.pdf](examples/sample-truck-loading-plan.pdf) | See what the program prints for a truck. |
| [sample-packing-list.pdf](examples/sample-packing-list.pdf) | See the packing list of the first truck of the sample load list. |
| [sample-packing-list.xlsx](examples/sample-packing-list.xlsx) | The same packing list in Excel. |
| [sample-labels.pdf](examples/sample-labels.pdf) | See the labels of the same truck, one page for each package. |

To save a file, open it here and press **Download raw file**.

## Updates

The program looks here for a new version when it starts and tells you. It installs one only when you confirm, and only if the file carries the signature of the publisher. Your data are kept. To look at once, press **Tools → Check for updates**. You can switch the check at the start off in **Advanced**, page **Settings**.

## Your data

Shipments, prices and company data stay on your PC, in `%LOCALAPPDATA%\PackingOptimizer`. The program uses the internet only to look for updates.

## Your glossary

The glossary is the list of your description lines with the text you chose to print for each of them on the packing list.

- **It starts empty.** The program comes without any description text and does not translate. You fill the glossary as you work, in **Descriptions**.
- **It is yours and it stays on your PC**, in the file `%LOCALAPPDATA%\PackingOptimizer\data\glossary.json`. It is not sent anywhere.
- **An update never replaces it or empties it.** It also stays when you uninstall the program.
- **A copy is one file.** **Export glossary…** writes it, for a backup or for another PC; **Import glossary…** adds the lines of a copy and never replaces a text typed on that PC.
- **A text leaves the glossary only when you say so**: empty its box and press **Save and close**. Before you save, the emptied box shows the saved text and **Use** puts it back.

## Limits

> [!WARNING]
> The program is a help for planning. It does not check the strength of crates, lashing, axle loads, transport shocks or lifting equipment, and it does not promise the best possible arrangement. Check sizes and weights against the piece in front of you. The operator stays responsible for the load.

Sizes and weights in the library come partly from makers' catalogues and are partly typical values: confirm them before use.

## Manuals

- [User manual](docs/USER_MANUAL.md) · [Manuale utente](docs/MANUALE_UTENTE.md)
- [Preparing STEP files](docs/CAD_EXPORT_EN.md) · [Preparare i file STEP](docs/CAD_EXPORT.md)
- [What changed in each version](CHANGELOG.md)

## Licence

Free to use, also at work. See [LICENSE.txt](LICENSE.txt). Third-party components are listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). Trade names in the library belong to their owners and only identify the parts.

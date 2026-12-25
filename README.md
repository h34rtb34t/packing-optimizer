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
  <a href="#pack-a-crate-in-four-steps">Pack a crate</a> ·
  <a href="#load-a-truck-from-an-excel-list">Load a truck</a> ·
  <a href="#5-create-the-packing-lists">Packing lists</a> ·
  <a href="#try-it-with-the-sample-files">Sample files</a> ·
  <a href="docs/USER_MANUAL.md">Manual</a> ·
  <a href="docs/MANUALE_UTENTE.md">Manuale in italiano</a>
</p>

**Packing Optimizer works out how to load your goods and prints the plan for the people who load them.** Choose the pieces, let the program find the crate and the arrangement, correct it by hand if you wish, and print a loading plan with your own logo.

## What it does

| You need | The program |
|---|---|
| **Crates and pallets** | Finds the smallest crate that holds everything, or the cheapest one once you have entered your prices. |
| **Trucks and containers** | Arranges the packages of a whole shipment, truck by truck, and shows weight, balance and free floor. |
| **Checks while you work** | Overlaps, support, weight, doors and balance are checked every time you move a piece. |
| **Excel in, Excel out** | Reads a load list from Excel and writes a new one with the same columns and colours. |
| **Packing lists** | One packing list for each truck, as PDF and as Excel, with consignee, customs code, Incoterms, orders and invoices. |
| **Printed loading plans** | PDF with views from above and from the side, the loading order and the position of every piece. |
| **Five languages** | English, French, Spanish, Italian and Arabic, on screen, in PDF and in Excel. The manual is in English and Italian. |
| **Your company** | Your logo, texts and colour on screen, in PDF and in Excel. |
| **Library included** | 40 crates and pallets, and more than 1,500 parts: pumps, burners, fans, motors, valves and others. |
| **Vendor catalogues** | Adds new parts from Excel or CSV price lists, tables in PDF catalogues and folders of STEP models. |

### In five languages

Choose the language from the list at the top. Arabic is read from the right; the drawings stay as they are.

<img src="images/languages.png" alt="The list of pieces in French and the crate check in Arabic" width="100%">

## Install

1. **[Download the latest version](https://github.com/h34rtb34t/packing-optimizer/releases/latest)**: under *Assets*, take the file `PackingOptimizer_Setup_v….exe`.
2. Double-click it. No administrator rights are needed.
3. Windows may show **Windows protected your PC**, because the installer has no paid certificate. Choose **More info**, then **Run anyway**.
4. At the first start, enter your company data or skip the page. You can change it later with **My company**.

> [!NOTE]
> On a company PC the IT department may allow only approved programs. If Windows offers no **Run anyway**, ask them.

## Pack a crate in four steps

**Example:** two pumps with motors, seven valves, spare parts and small boxes. 19 pieces, 579 kg.

### 1. Choose the pieces

Search by code or name and press **+** for each piece to ship.

<img src="images/pieces.png" alt="List of valves with codes, sizes, weights and plus and minus buttons" width="100%">

### 2. Choose the crate

**Best Fit** lets the program choose. You can also take a crate **From library**, or type the inside sizes with **Made to measure**.

### 3. Check the arrangement

The program chose a wooden crate of 1500 × 1200 × 1200 mm and arranged all 19 pieces. Drag a piece to move it, or select it to turn it, lay it down or lock it. **Arrange** puts everything in order again.

<img src="images/check-crate.png" alt="Crate seen from above and from the front, with the message Layout is correct" width="100%">

### 4. Print the loading plan

The PDF lists the pieces, the loading order, the position of each piece and the centre of gravity, with drawings from every side.

<img src="images/crate-plan.png" alt="Three pages of a loading plan: lists, top and front view, side and overall view" width="100%">

## Load a truck from an Excel list

**Example:** 13 packages for one customer, on a truck and in a 20-foot container.

### 1. Start from your list

Each colour in the list is one vehicle. Every row has the package, its sizes and its weights.

<p align="center"><img src="images/load-list.png" alt="Excel load list with 13 packages in two colours" width="80%"></p>

### 2. Load it

Press **Load from Excel**, choose the file and the sheet. You see at once how many packages each vehicle carries, how much floor they need and what is missing. Your file is only read, never changed.

<img src="images/excel-import.png" alt="The sheet read by the program: one truck and one container" width="100%">

### 3. Check every vehicle

Cab on the left, doors on the right. In this example the truck carries 8,980 kg of the 24,000 allowed, the weight is balanced 55 % to 45 %, and 1.42 m of floor stay free.

<img src="images/truck-check.png" alt="Truck seen from above and from the side with nine packages" width="100%">

The same load in 3D:

<img src="images/truck-3d.png" alt="Truck load in 3D" width="100%">

### 4. Print, or export to Excel

One loading plan for each vehicle, with the packages in the order in which they are loaded.

<p align="center"><img src="images/truck-plan.png" alt="Printed truck loading plan" width="70%"></p>

> [!NOTE]
> The truck sizes offered by the program are usual ones. Confirm the real sizes with the carrier.

### 5. Create the packing lists

One packing list for each truck: "PACKING LIST 1" for the first, "2" for the second. Each one is a PDF and an Excel file with the same content.

1. Press **Packing list data…** and type what the office adds: consignee, final destination, customs code, country of origin, Incoterms, carrier, invoice, delivery details, and the rows of orders and invoices. An empty field prints "N/A". The data stay with the shipment.

<img src="images/packing-list-data.png" alt="Form with the data of the packing lists: consignee, final destination, customs code, Incoterms, carrier, invoice and delivery details" width="100%">

2. Choose the **Page**, landscape or portrait, and the **Text (pt)** size.
3. Press **Create packing lists (PDF and Excel)**.

<img src="images/packing-list-print.png" alt="Step 3 with the buttons for loading plans, Excel and packing lists" width="100%">

The list takes number, kind, sizes, weights and contents from the packages:

<img src="images/packing-list.png" alt="Two pages of a packing list: letterhead, consignee and shipper, table of orders, table of packages with sizes and weights, totals" width="100%">

- The lines of a package are numbered 2.1, 2.2… A line typed one column to the right in Excel is inside the line above it (2.1.1).
- Tags in brackets at the end of a line, such as "(HV-201, HV-202)", go in the column **Tag no.**
- A missing weight or size prints "n/d", with a note under the table.
- The packing list is in English, Italian, French or Spanish, as the program is. With Arabic it is in English.

## Make it yours

**My company**: choose your logo, texts and colour. The preview shows the printed page. The box **Packing list** takes a letterhead and a footer picture as wide as the page, the place written before the date, and the shipper.

<img src="images/company.png" alt="Company page with logo, texts, colour and a preview of the printed page" width="100%">

**Add from vendor**: open the price list of a vendor and check the rows before they enter the library. Here one weight is missing, and the program says so.

<img src="images/vendor.png" alt="Rows read from a price list, one of them marked To complete" width="100%">

**Crate prices**: type the price of each crate, and **Best Fit** takes the cheapest one that holds everything. Prices never appear in PDF or Excel files.

<img src="images/prices.png" alt="Price list of crates" width="100%">

## Try it with the sample files

Every name and figure in these files is invented.

| File | What to do with it |
|---|---|
| [sample-load-list.xls](examples/sample-load-list.xls) | On the start page press **Load from Excel** and choose it. |
| [sample-price-list.csv](examples/sample-price-list.csv) | On the start page press **Add from vendor**, then the Excel or CSV choice. |
| [sample-crate-loading-plan.pdf](examples/sample-crate-loading-plan.pdf) | See what the program prints for a crate. |
| [sample-truck-loading-plan.pdf](examples/sample-truck-loading-plan.pdf) | See what the program prints for a truck. |
| [sample-packing-list.pdf](examples/sample-packing-list.pdf) | See the packing list of the first truck of the sample load list. |
| [sample-packing-list.xlsx](examples/sample-packing-list.xlsx) | The same packing list in Excel. |

To save a file, open it here and press **Download raw file**.

## Updates

The program looks here for a new version when it starts and tells you. It installs one only when you confirm, and only if the file carries the signature of the publisher. Your data are kept. You can switch the check off in **Settings**.

## Your data

Shipments, prices and company data stay on your PC, in `%LOCALAPPDATA%\PackingOptimizer`. The program uses the internet only to look for updates.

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

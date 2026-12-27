# Changelog

## 2.6.0

- **Labels.** A fourth choice in the last step of a vehicle: one A4 sheet per package with a large number, consignee, contents, weights, sizes and a code to scan with a phone. Two copies per package and hidden contents if you wish.
- **Show the loading.** In 3D the packages come in one at a time, in the order of the loading plan. For crates too.
- **Tablet view**, to turn on in **Settings**: a file for the browser of a tablet that shows one package at a time with its place, to tick when it is loaded.
- **Vehicles by colour.** With more than one vehicle, a coloured button for each one stands above the packages: press it to group the list, drag it to change the order, or select, hide or delete the vehicle. Change the colour of a package to move it to another vehicle. In the last step, tick the vehicles you want documents for.
- After an update from the Excel sheet, delivery details and value of the goods stay as typed.
- **German** on screen, in PDF and in Excel.

## 2.5.1

- **The contents of a package are a table**: quantity, description and tags, the same columns as on the packing list. Before, tags had to be written in brackets and nothing on the screen said so.
- A tag of any form is accepted in its column, for example V-1.
- Paste a whole list, from Excel too: each line becomes an entry. A dash in front of a line no longer hides its quantity.

## 2.5.0

- **A new simple mode.** The start page asks what you want to load. Then there are always the same four steps, for a crate and for a vehicle: **What? – In what? – Check – Finish**. Each step has one main button. What is needed less often is behind **More**, **Details** and **Tools**.
- **The vehicle by picture**: van, small truck, large truck or container, then the size. The program says at once if the floor is too short.
- **Packages in one list**: contents, size and weight on one line. A field that is still needed is coloured.
- **Packages snap and stop.** While you drag, a package goes flush with walls and neighbours and stops against the side of another one. Keep pushing and it climbs on top, if the one below may carry it and there is enough height; otherwise the program says why. Hold **Ctrl** to place it freely.
- **Dragging in 3D** works the same way as in the drawings from above and from the side.
- **Create** makes the loading plan, the packing list and the Excel list together: tick what you need.
- The full program, **Advanced**, is as before.

## 2.4.1

- Themes. The list at the top right now has **Light**, **Dark**, **Ocean**, **Forest**, **Sand**, **Graphite** and **High contrast**. In **Themes and add-ons** you make a theme with your own colours. A text that could not be read is made lighter or darker by itself.
- Columns of the packing list. **Choose columns…** in **3 Print and Excel**: leave out the columns you do not need, change their order and their titles, and save them with a name. The usual columns stay as they were.
- Add-ons. A file with themes, truck sizes, objects, crates, packing list columns or a new language, to import, switch off, remove, or make on one PC and use on another. It holds only data, never programs. Your own objects and crates are never replaced, and an update does not touch the add-ons.
- 34 more vehicles in the list of truck sizes: vans and small trucks, under headings. Two of them have no load limit: the program says so until you type it.
- **Wheel arches**: a new field for the width between them. The program names the packages that are too wide to pass, and those against a wall.
- **Lock** stays lit and reads **Unlock** while the selected package is locked, and every locked package shows a small padlock, in 2D and in 3D.
- **Delete** beside each line of **Recent shipments**, after a question. A new truck shipment is saved only after a change.
- Correction: saving the **Settings** page no longer brings the page and the text size of the packing list back to the starting ones.

## 2.3.2

- Descriptions in the language of the packing list. In **3 Print and Excel**, **Descriptions…** shows each description line of the load list and a box for the text to print in English, French or Spanish. The program does not translate: it remembers what you type, for this shipment and the next ones.
- **Similar, to check**: under an empty box the program offers the text you saved for a line that is nearly the same, for example the same machine with another model number, and shows the line it comes from. **Use** puts it in the box to be corrected. It is never printed unless you use it.
- An emptied box shows the text saved for its line, **Saved in the glossary**, and **Use** puts it back. **Close without saving** leaves the glossary as it was.
- The glossary starts empty and stays on your PC, in `%LOCALAPPDATA%\PackingOptimizer\data\glossary.json`. An update never replaces it.
- **Import glossary…** and **Export glossary…** carry the typed texts from one PC to another. An import adds what is missing and never replaces a text typed here.
- Packages collected from another place are printed under a title with the name of the place ("LOADING IN: …"). This can be switched off in **Packing list data…**.
- Copy with prices. With a **Value of the goods** typed for a truck, the program also writes "… (with prices)": one more column, and the value of the list under the total.

## 2.2.0

- Packing lists. In **3 Print and Excel**, **Create packing lists (PDF and Excel)** writes one packing list for each truck: "PACKING LIST 1", "2"… Each one is a PDF and an Excel file with the same content.
- **Packing list data…** holds what the office adds: consignee, final destination, customs code, country of origin, documentary credit, Incoterms, carrier, invoice, delivery details, and the rows of orders, invoices or delivery notes. The data stay with the shipment.
- Page in landscape or portrait, text size from 8 to 18 points.
- **My company** has a new box **Packing list**: letterhead and footer pictures as wide as the page, the place written before the date, and the shipper.
- The packing list is printed in English, Italian, French or Spanish. With Arabic it is in English.
- In a load list, a line typed one column to the right is kept there when the list is exported again.

## 2.1.0

- French, Spanish and Arabic, next to English and Italian. Choose the language from the list at the top. It changes the screens, the parts and crates that come with the program, the PDF and the Excel list.
- Arabic is read from the right, on screen and in the PDF. The drawings stay as they are.
- Load lists with titles in any of the five languages can be loaded.
- At the first start, the program uses the language of Windows when it has it.
- Long names no longer run under the arrow of a list.

## 2.0.3

- Optional password for the settings. Set it in **Settings**, box **Settings password**. It also covers **Files and folders** on the start screen.

## 2.0.2

- In English, the usual truck sizes have English names.
- Exported Excel files no longer carry the Windows user name of the person who made them. Files exported with earlier versions still do.

## 2.0.1

- In English, the parts and crates that come with the program have English names, groups and notes. Names you typed stay as you typed them.
- In English, the exported load list has English column titles. Lists with English or Italian titles can be loaded.

## 2.0.0

First public version.

- Crates, pallets, trucks and containers: automatic arrangement, moving by hand, checks, PDF loading plans.
- Truck shipments from an Excel load list, and export back to Excel.
- Your company name, logo, header and footer on screen, in PDF and in Excel.
- Crate prices and choice of the cheapest crate.
- Add from vendor: Excel, CSV, PDF catalogues, folders of STEP models, library packs.
- Signed updates.
- English and Italian, light and dark theme.

# Packing Optimizer

Plans how to load pieces into wooden crates, onto pallets, trucks and containers. For Windows 11, 64 bit. English and Italian.

Manual: [English](docs/USER_MANUAL.md) · [Italiano](docs/MANUALE_UTENTE.md)

**[Download the latest version](https://github.com/h34rtb34t/packing-optimizer/releases/latest)** — take the file `PackingOptimizer_Setup_v….exe`.

## What it does

- Chooses the smallest crate that holds everything, or the cheapest one if you enter your prices.
- Arranges the pieces, then lets you drag them by hand in top, side and 3D views, with checks on overlap, support, weight and balance.
- Plans trucks and containers, also from a load list in Excel.
- Prints loading plans in PDF with the loading order.
- Shows **your** company name, logo, header and footer on screen, in PDF and in Excel.
- Comes with a library of standard crates, pallets, pumps, burners, motors, gearboxes, valves and other parts. Sizes and weights come partly from makers' catalogues and are partly typical values: confirm them before use.
- Adds new objects from vendor files: Excel or CSV price lists, tables in PDF catalogues, folders of STEP models.

## Install

1. Run the installer. No administrator rights are needed.
2. Windows may say that the publisher is unknown, because the installer has no paid certificate. Choose **More info → Run anyway**.
3. At the first start enter your company data, or skip it.

You can compare the file with the `.sha256` file next to it:

```powershell
Get-FileHash .\PackingOptimizer_Setup_v2.0.1.exe
```

## Updates

The program looks here for a new version when it starts, and tells you. It installs one only when you confirm, and only if the file carries the signature of the publisher. Your data are kept. The check can be switched off in Settings.

## Your data

Everything stays on your PC, in `%LOCALAPPDATA%\PackingOptimizer`. Nothing is sent anywhere.

## Limits

The program does not check the strength of crates, lashing, transport shocks or lifting equipment, and does not guarantee the best possible arrangement. Check sizes and weights in the library against the piece in front of you. The operator stays responsible for the load.

## Licence

Free to use, also at work. See [LICENSE.txt](LICENSE.txt). Third-party components: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). Trade names in the library belong to their owners and are used only to identify the parts.

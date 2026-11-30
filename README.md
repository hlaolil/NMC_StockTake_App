> **Retired (30 Nov 2026).** No longer in use: counts and invoices now go to the web app ([HealthRecords](https://github.com/hlaolil/HealthRecords)) as spreadsheets.

# NMC Pharmacy Stock Take (Android)

A phone companion to the NMC pharmacy web app. You count shelf by shelf on the phone,
read batch and expiry off the box with the camera, and upload the result to the web app.

## The workflow

**Linked to the web app (recommended).** Once: on the web app, Stock Take > *link the phone app* >
Show Link Code, and in the app tap **Scan the Link Code**. Then:

1. **Web app:** open a stock take. Untick groups to count only some of them (cycle counting):
   the start page says when each group was last counted.
2. **App:** the start screen shows the open stock take; tap a group to get its sheet.
3. **Count.** Items come in shelf order. See *Counting* below.
4. **Send to Web App.** The counts wait on the web Stock Take page, highlighted.
5. **Web app:** check them and press **Post Uploaded Counts**.

**Without the link:** download the CSV from the Stock Take page, **Open Count Sheet** in the app,
and at the end **Save File** or **Share**, then upload it there with Read Spreadsheet.

## Counting

- **Matches (N) & Next**: the shelf agrees with the system, batch and expiry too. One tap, no photo.
- Type a count when it differs. Sums work: `3x10+4`. With a pack size on the sheet, `p` counts packs:
  `12p+5` with packs of 28 shows `= 341`. Blank means "not counted"; `0` means none there.
- **Scan Barcode** on the square 2D code (GS1 DataMatrix) many boxes carry: it finds the item and fills
  the batch and expiry exactly, with nothing to read off the print. The item keeps the code's product
  number as its barcode, the same for every batch, so the box's ordinary barcode finds it too.
- **Read Label** (or **Matches + Read Label**): only when the batch or expiry on the box differs.
  A 2D code in the photo is used over the print.
  It fills the boxes for you to check; it never saves by itself.
- **Scan Barcode**: jumps to the item. A new barcode is put on an item once, and is saved to the
  web app with the counts, so after that the box is found by scanning.
- **Shelf**: type the location (e.g. `B3`) where it is missing or wrong; the web app saves it and
  the next sheet comes in that order.
- An expiry within 3 months shows **Short-dated**, a past one **EXPIRED**, while the pack is in your hand.
- **Next not counted / Find an item** (by name, code or shelf) to jump around.
- Everything is kept on the phone as you go, so closing the app loses nothing.

## Several phones at once

Link each phone (each gets its own code). Phones can count the same stock take, or check the same
delivery, at the same time. An item another phone has already done shows *Already counted on ...*,
and Save & Next passes over it, so the phones share the work out by themselves. Counting it again on
purpose is allowed: if the figures differ, the web app flags it in red with both figures and does not
post it until it is counted again.

## Receiving

**Paper or PDF invoice:** on the phone's start screen, under the open delivery, tap **Paper or PDF
invoice**. Either photograph it - hold the phone flat over the page; a long invoice a part at a time,
the lines are added together - or **Open a PDF of the invoice**: a paper invoice scanned on the
printer (the best: flat, straight and evenly lit), or a PDF the supplier sent. Each page is read on
the phone, like a photo. Each line shows the item, quantity, price and the supplier's code as read;
a line whose quantity x price no longer comes to its printed total is marked to check. Choose whether
the quantities are packs (usual) or single units, correct anything misread, and **Send**: the lines go
to the delivery as if the invoice had been uploaded, and come straight back to check box by box.

**Linked:** open the delivery on the web app's Receive page and upload its invoice as usual (or
photograph it, above). On the
phone, the start screen lists open deliveries; tap one and its invoice lines come to the phone. For
each box: **Scan Barcode** to jump to its line, enter the units received (`2p` for two packs), and
**Read Label** for batch and expiry. **Matches Invoice & Next** takes one tap when the box agrees with the invoice (once the batch and
expiry are in). Scanning a box that is one of our items but on no line yet asks which invoice line it
is, and puts that line on our item. A count that differs from the invoice shows *Short by ...* at
once. **Send to Web App** fills the delivery's lines; differences are in red there with the note,
and nothing is received until **Add These Lines** is pressed on the delivery page.

**When the invoice names an item its own way** (e.g. `AMOXIL 500MG CAPS 28S` for our
`Amoxicillin caps, 500 mg`), the line shows in red: *the invoice calls it ... - not one of our items*.
Tap **Pick our item**: the phone shows our items most like the invoice's name (or search by name or
code); pick the right one. The line goes back to the web app under our name and code. Once that line
is added on the delivery page, the web app remembers the invoice's name for the item, so the next
invoice that uses it is matched by itself. A line the web app only guessed shows in yellow to be
checked, with **Not this - pick our item**.

It need not be done in one go. Send as often as you like; each send fills in only the lines checked.
On the delivery page, lines not yet checked on the phone start unticked, and Add These Lines leaves
them waiting, so part of an invoice can be received now and the rest later. Getting the lines again
(on another phone, or after clearing) brings back what was already checked.

**Without the link:** open a CSV with Medication and Quantity columns, check each line, export,
and upload it on the delivery (the export gives single units).

## Building

Open this folder in Android Studio (Ladybug 2024.2 or newer), let Gradle sync, then Run on a phone
(Android 8.0 or newer). Build > Build APK(s) gives an APK you can install on other phones.

- Kotlin 2.0.21, Android Gradle Plugin 8.7.3, Gradle 8.11.1 (wrapper included)
- Jetpack Compose (BOM 2024.12.01), CameraX 1.4.1, ML Kit text recognition 16.0.1 and barcode scanning 17.3.0
  (both on the phone; the internet is used only to reach the web app once linked)

## Layout

- `core/` — plain Java, no Android: count sums (`CountExpression`), CSV (`Csv`), finding columns
  (`SheetColumns`), reading batch/expiry from label text (`LabelReader`), short-dated warnings (`Expiry`), the sheet itself (`StockSheet`).
  Checked by `tools/CoreCheck.java`:
  `javac -d build/corecheck app/src/main/java/com/nmc/stocktake/core/*.java tools/CoreCheck.java && java -cp build/corecheck CoreCheck`
- `data/SessionStore.kt` — saves progress to the phone after every change.
- `data/WebLink.kt` — the link to the web app: get sheets, send counts.
- `ocr/OcrProcessor.kt` — ML Kit text recognition, then `LabelReader`.
- `ui/` — screens (`StockTakeApp`), label camera (`CameraScreen`), barcode/QR scanner (`ScanScreen`), state (`StockTakeViewModel`).

The app keeps no medication list of its own; the list always comes from the web app's count sheet,
so names and product codes always match.

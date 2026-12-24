# Verisium Pricer

Price overlay for **Path of Exile 2**: shows the prices of the rewards in the "Runeshape Combinations"
window and similar menus (Runes, Gems) right next to the text, and checks single items with **Ctrl+F**.
Runs on Windows and Linux.

![Preview](images/preview.png)

## Download

Get the latest version from **[Releases](../../releases/latest)**.

- **Windows:** run `Verisium-Pricer-Setup.exe`. Only the text recognition (Tesseract), which the setup can
  install for you, needs admin rights. The program is not signed, so Windows SmartScreen may show a warning.
- **Linux:** make `Verisium-Pricer-x86_64.AppImage` executable and start it; text recognition is included.
  You also need `spectacle` or `grim`, and your user must be in the `input` group for the menu hotkey.
  There is also a `.tar.gz` that uses the Tesseract of your system.

## Usage

- **Alt+Q** over the open menu shows the prices. They can also appear automatically.
- **Ctrl+G** with a stash tab open shows the value of each stack and the total. It works in the currency tab and in other tabs
  with items that have a poe.ninja price (Essence, Runes, uncut Gems, Delirium, Abyss, Expedition …). Uncertain counts are marked with "?".
- In the **Ritual** window, omens and other items with a poe.ninja price get a price tag. Check gear with Ctrl+F.
- **Ctrl+F** over currency shows its poe.ninja price. Over any other item it opens a search window with the price,
  filters you can switch on and off, min/max values and the cheapest listings from the trade site.
  Waystones are searched by their percentages and number of modifiers. Relics, Baryas and unidentified items work too. Esc or a click next to it closes it. No other program may use the same key.
  Uniques and tablets also show the poe.ninja guide price, which does not look at the rolls.
  For an unidentified unique it first asks which one it is, with pictures.
- **Ctrl+H** opens the calculator: convert currency, price of a stack, and craft or buy for essences and runes.
- **F5** types `/hideout` into the chat and sends it. The key can be changed or turned off.
- **Ctrl+click** on a price tag opens the search on the trade site.
- Right-click the tray icon → **Settings**: keys, colors, borders, position, sound, language …

![Item search](images/item-search.png)

![Settings](images/settings.png)

## Languages

Interface and game client: English, German, French, Spanish, Portuguese (Brazil) and Russian.
Set the language of your game in **Settings → General → Game language**.

## How it works

For menus the tool takes a screenshot and reads the text; in the stash and Ritual windows it compares the item icons. For a single item it copies the item in the game
when you press the key (Ctrl+Alt+C, or Ctrl+C) and reads the clipboard. F5 types one chat command per key press. It does not read game memory or change game files.
Prices come from [poe.ninja](https://poe.ninja) and the official trade site, pictures of uniques from the game's image server.

At every start it asks GitHub for a new version (can be turned off). If there is one, a window asks whether to install it.
Nothing is installed on its own.

---

Fan project, not affiliated with Grinding Gear Games.
Licenses of the included fonts and libraries come with the download.

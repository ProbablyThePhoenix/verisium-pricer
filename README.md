# Verisium Pricer

Price overlay for **Path of Exile 2**: shows the prices of the rewards in the "Runeshape Combinations"
window and similar menus (Runes, Gems) right next to the text, and checks single items with **Ctrl+F**.
Runs on Windows and Linux.

![Preview](images/preview-0.2.17.png)

## Download

Get the latest version from **[Releases](../../releases/latest)**.

- **Windows:** run `Verisium-Pricer-Setup.exe`. Everything is included and no admin rights are needed. The program is not signed, so Windows SmartScreen may show a warning.
- **Linux:** get `Verisium-Pricer-x86_64.AppImage` and follow the steps below.

## Install on Linux

You need a 64-bit system from 2023 or newer, for example Ubuntu 24.04, Debian 12, Fedora, Arch or CachyOS.
Tested on CachyOS with KDE Plasma (Wayland); other systems should work but are less tested.

**1. Download it and make it executable**

```bash
mkdir -p ~/Applications && cd ~/Applications
wget https://github.com/ProbablyThePhoenix/verisium-pricer/releases/latest/download/Verisium-Pricer-x86_64.AppImage
chmod +x Verisium-Pricer-x86_64.AppImage
```

Or download it in the browser, then right-click the file → Properties → allow it to run as a program.
Keep it in a folder in your home directory so that updates can replace it.

**2. Check that you have a screenshot tool**

| Desktop | Tool |
| --- | --- |
| KDE Plasma | `spectacle` (usually already installed) |
| Hyprland, Sway and similar | `grim` |
| Any desktop on X11 | `import` from ImageMagick |

GNOME on Wayland does not work with these tools, so prices in menus and stash tabs may not show there.
The text recognition is already included.

**3. Start it**

Double-click the file, or run:

```bash
~/Applications/Verisium-Pricer-x86_64.AppImage
```

An icon appears in the system tray. For an entry in your start menu, right-click it →
**Settings → General → Start menu entry**.

**4. Optional: allow the Alt+Q key**

Only the key that shows the menu prices needs this. The automatic display and the other keys work without it.

```bash
sudo usermod -aG input $USER
```

Then log out and back in, or restart. Note that every program you run can then read your keyboard and mouse directly.

**If something does not work**

- *Nothing happens on start:* run it in a terminal to see the message. If it mentions FUSE, install the `fuse3` package
  or start it with `--appimage-extract-and-run` at the end.
- *Alt+Q does nothing:* run `groups` in a terminal; `input` must be in the list. If not, repeat step 4.
- *No tray icon:* open the settings with `~/Applications/Verisium-Pricer-x86_64.AppImage --settings`.
- *Remove it:* turn off the start menu entry, then delete the AppImage, `~/.config/verisium-pricer` (settings)
  and `~/.cache/poe2-remnant-pricer` (prices).

There is also `Verisium-Pricer-Linux.tar.gz` without the text recognition: install `tesseract` from your system,
unpack the archive and run `start.sh`.

## Usage

- **Alt+Q** over the open menu shows the prices. By default they also appear automatically.
  poe.ninja has no prices for skill gems, so they show "? (Trade)" unless a price from the last 7 days is known.
  Settings → Prices → "Also gems in menus" looks them up automatically, but uses up the search limit quickly.
- **Ctrl+G** with a stash tab open shows the value of each stack and the total. Stash tabs are never read automatically. It works in the currency tab and in other tabs
  with items that have a poe.ninja price (Essence, Runes, uncut Gems, Delirium, Abyss, Expedition …). Uncertain counts are marked with "?".
- In the **Currency Exchange** every entry of the selection window shows what one piece is worth, without clicking through them: above 1 div in div, around 1 div in chaos, below that in exalted
- In the **Ritual** window and in **War Spoils** chests (12 × 12 and 8 × 5 slots), omens and other items with a poe.ninja price get a price tag. Uniques are recognised by their picture
  and show the guide price with "~", which does not look at the rolls. Check other gear with Ctrl+F.
  This also works for greyed-out items and with the controller layout of the Ritual window.
- In the **Buy or Sell** window of vendors like Elder Madox, the uniques on offer get a price tag.
- In the **Well of Souls**, you see which modifiers the item can still get. After Reveal, each option shows its tier and range.
  With other game languages, the names of the modifiers come from the trade site.
- **Ctrl+F** over currency shows its poe.ninja price. Over any other item it opens a search window with
  filters you can switch on and off and min/max values. Click **Search** (or press Enter) to get the price and the
  cheapest listings from the trade site.
  The price follows the cheapest sellers, and each seller counts only once. It is shown in the currency of the listing. Below it you see the number of listings.
  Esc or a click next to the window closes it. No other program may use the same key.
  - The minimum is exactly your item's value. To also allow lower ones, raise Settings → Prices → "Item search range".
  - **Magic and rare items** are compared only with items of the same rarity. All modifiers are on from the start: turn off the ones that do not matter.
    Resistances to several elements are combined into one total. A resistance from the base of the item, like cold on a Sapphire Ring, counts as total too. Turn the total off to choose them one by one.
  - **Weapons** are searched by their damage per second.
  - **Uniques** are searched by every modifier whose value can vary. Modifiers that are the same on every copy are not listed.
  - Armour, evasion and energy shield of the item are listed too, but off from the start: they follow from the modifiers.
  - Items worth crafting have a switch: **To wear** compares the values, **As a crafting base** compares the item type,
    item level, open modifiers and the best modifiers.
  - **Skill gems:** gem sockets count from 3, the level from 19 and the quality from 16%.
    For Companion and Spectre gems you get the price of the empty gem.
  - **Waystones:** the number of modifiers counts from 8. You can turn on the percentages.
    **Exceptional items** are searched by their quality above 20%.
  - Relics, Baryas and unidentified items work too. For an unidentified unique it first asks which one it is, with pictures.

  Uniques and tablets also show the poe.ninja guide price, which does not look at the rolls.
  Modifiers the trade site does not know are listed in grey and are not part of the search.
  The window also shows the tier of each modifier, the DPS of weapons, and open prefixes and suffixes.
  A bar shows the lowest and highest possible roll: drag it to change the minimum of the search.
  With fewer than 5 listings, **Loosen search** lowers the minimums, then drops the least important stats one by one.
- **Ctrl+H** opens the calculator: convert currency, price of a stack, and craft or buy for essences and runes.
- **F5** types `/hideout` into the chat and sends it. The key can be changed or turned off.
  You can also put up to 8 chat commands or messages of your own on keys.
- Prices in divine also show the amount in chaos.
- Right-click the tray icon → **Settings**: keys, colors, borders, position, language …
  You can export them to a file and import them again.
- **Fullscreen on Windows:** use "Windowed Fullscreen" or a normal window. Real fullscreen cannot always be captured.
  If the game runs as administrator, start Verisium Pricer as administrator too.
- **If something is not recognised:** Settings → Advanced has a debug display with scan times, CPU load, used trade searches,
  a log file and saved scan images. The box in the corner can be hidden on its own. The images stay on your PC, but your chat may be visible in them.

**Item search (Ctrl+F)**

![Item search](images/item-search-0.2.25.png)

**Stash value (Ctrl+G)**

![Stash value](images/stash-0.2.17.jpg)

**Settings**

![Settings](images/settings-0.2.17.png)

## Languages

Interface and game client: English, German, French, Spanish, Portuguese (Brazil) and Russian.
Set the language of your game in **Settings → General → Game language**.

## How it works

For menus, the Currency Exchange and the Well of Souls the tool takes a screenshot and reads the text; in the stash and Ritual windows it compares the item icons. For a single item it copies the item in the game
when you press the key (Ctrl+Alt+C, or Ctrl+C) and reads the clipboard. F5 and your own chat keys type one chat line per key press. It does not read game memory or change game files.
Prices come from [poe.ninja](https://poe.ninja) and the official trade site, pictures of uniques from the game's image server
(about 8 MB, downloaded once).

At every start it asks GitHub for a new version (can be turned off). If there is one, a window asks whether to install it.
Nothing is installed on its own.

---

Fan project, not affiliated with Grinding Gear Games.
Licenses of the included fonts and libraries come with the download.

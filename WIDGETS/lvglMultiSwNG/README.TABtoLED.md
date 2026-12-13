# lvglMultiSwNG – TABtoLED

**Deutsch** | [English](#english)

> **Geänderte Version.** Dies ist eine veränderte Fassung des Widgets
> `lvglMultiSwNG` von Wilhelm Meier ([wimalopaan/LUA](https://github.com/wimalopaan/LUA)),
> gepflegt im Fork [TomCat1881/LUA](https://github.com/TomCat1881/LUA), Branch `TABtoLED`.
> Releases dieser Version heißen `lvglMultiSwNG-TABtoLED-v…` und sind keine
> Original-Releases. Lizenz: GPL-3.0-or-later, wie das Original (siehe `LICENSE`).

## Was ist neu?

Die Funktionstasten **SW1 bis SW6** des Radiomaster **TX16S MK3** zeigen an,
welcher TAB gerade im Widget offen ist:

- Du wählst einen TAB mit der Funktionstaste **oder** tippst ihn auf dem
  Display an (Pfeile oben im Vollbild).
- Die LED der Taste, die diesem TAB zugeordnet ist, leuchtet **grün**.
- Die LEDs der anderen zugeordneten Tasten leuchten in einem schwachen
  **Grundton** (Grau, `0x404040`). So siehst du, welche Tasten einen TAB haben.
- Hat der TAB keine Taste, zeigen alle zugeordneten LEDs den Grundton.
- Tasten ohne TAB behalten die Farbe aus dem Modellmenü. Sollen sie dunkel
  sein, dort AN- und AUS-Farbe auf **Aus** stellen.
- Normale Schalter (z. B. `SD`) können einen TAB weiterhin anwählen, haben
  aber keine LED. Sie verändern keine LED der Funktionstasten.

Das funktioniert auf jedem Sender mit anpassbaren Schaltern und der
Lua-Funktion `setCFSLedColor` (geprüft im Quellcode von EdgeTX **2.12.6**
für den TX16S MK3). Sender ohne diese Funktion arbeiten wie bisher.

## Einrichtung Schritt für Schritt

### 1. Widget installieren

1. Das Release-ZIP `lvglMultiSwNG-TABtoLED_<version>.zip` herunterladen.
2. Den Inhalt in das **Hauptverzeichnis der SD-Karte** entpacken. Danach
   liegt das Widget in `/WIDGETS/lvglMultiSwNG/`. Vorhandene Dateien ersetzen.
3. Sender neu starten.

### 2. Funktionstasten einstellen (für jede Taste SW1 bis SW6)

Am Sender: **MODELL** → **Anpassbare Schalter**
(englisch: *MODEL* → *Customizable Switches*). Dann für jede Taste:

| Einstellung | Wert | Warum |
|---|---|---|
| Typ | **Taster** (*Toggle*) | Jeder Druck ist ein neues Signal. So kannst du nach dem Antippen auf dem Display mit derselben Taste zurückwechseln. |
| Gruppe | **keine** | Das Widget sorgt selbst dafür, dass immer nur eine LED grün leuchtet. |
| Farbe AN und AUS: **„Lua darf überschr.“** (*Allow Lua override*) | **beide anhaken** | Nur dann darf das Widget die LED-Farbe setzen. |

Ohne den Haken bei „Lua darf überschr.“ zeigt die LED weiter die normale
Farbe des Schalters, und das Widget kann sie nicht ändern.

### 3. Taste einem TAB zuordnen

1. Das Widget im Vollbild öffnen und den gewünschten TAB anzeigen.
2. **Tab-Einstellungen** → **Tab bearbeiten**.
3. Bei **Anwahlschalter** die Taste wählen, z. B. `SW1↓` (Position „gedrückt“).
4. **Anwenden**.
5. Für die TABs 2 bis 6 mit SW2 bis SW6 wiederholen.

Tipp: Wechselt der TAB erst beim Loslassen statt beim Drücken, die andere
Position (`SW1↑`) wählen.

### 4. Testen

1. Widget im Vollbild öffnen.
2. Taste SW3 drücken: TAB 3 öffnet sich, SW3 leuchtet grün, die anderen zugeordneten Tasten grau.
3. Auf dem Display mit den Pfeilen zu TAB 2 wechseln: jetzt leuchtet SW2 grün.
4. SW3 erneut drücken: wieder TAB 3 und LED SW3.

Hinweis: Die LEDs werden aktualisiert, wenn das Widget im Vollbild auf der
Bedienseite steht.

## Zeilenumbruch in Button-Namen

Lange Namen von Schaltern und Tastern werden nicht mehr abgeschnitten,
wenn der Button hoch genug für mehrere Zeilen ist (z. B. 4 Spalten, Höhe 95).

- **Automatisch:** Ist ein Name zu breit, wird er an den Leerzeichen auf
  mehrere Zeilen verteilt. Reicht die Höhe nicht, nimmt das Widget eine
  kleinere Schrift.
- **Manuell:** Ein Backslash `\` im Namen erzwingt dort einen Umbruch, z. B.
  `Licht\vorne` ergibt „Licht“ und darunter „vorne“. Den `\` findest du auf der
  Bildschirmtastatur bei den Sonderzeichen (Taste `1#`).
- Alle Zeilen stehen mittig auf dem Button.
- Im Eingabefeld „Name“ bleibt der `\` sichtbar. Nur auf dem Button wird er
  zum Umbruch. In Listen, über Schiebereglern und Kippschaltern steht statt
  des `\` ein Leerzeichen.

## Für Entwickler

- Neue Datei: `tableds.lua` (Modul `app.tableds`), aufgerufen aus `ui.lua`.
- Zeilenumbruch: `buttonText` und `wrapLines` in `ui.lua`.
- Farben: `M.onColor` (aktiv, grün) und `M.offColor` (Grundton) in `tableds.lua`.
- Tests: im Ordner `WIDGETS/lvglMultiSwNG` den Befehl `lua tests/run.lua` ausführen.

---

<a name="english"></a>

# lvglMultiSwNG – TABtoLED (English)

[Deutsch](#lvglmultiswng--tabtoled) | **English**

> **Modified version.** This is a modified version of the `lvglMultiSwNG`
> widget by Wilhelm Meier ([wimalopaan/LUA](https://github.com/wimalopaan/LUA)),
> maintained in the fork [TomCat1881/LUA](https://github.com/TomCat1881/LUA), branch `TABtoLED`.
> Releases of this version are named `lvglMultiSwNG-TABtoLED-v…` and are not
> original releases. License: GPL-3.0-or-later, like the original (see `LICENSE`).

## What is new?

The function switches **SW1 to SW6** of the Radiomaster **TX16S MK3** show
which tab is currently open in the widget:

- Select a tab with its function switch **or** tap it on the touch display
  (arrows at the top in full screen).
- The LED of the switch assigned to that tab lights up **green**.
- The LEDs of the other assigned switches show a dim **base colour**
  (grey, `0x404040`), so you can see which switches have a tab.
- If the tab has no switch, all assigned LEDs show the base colour.
- Switches without a tab keep the colour from the model menu. To keep them
  dark, set their ON and OFF colour to **Off** there.
- Ordinary switches (e.g. `SD`) can still select a tab but have no LED.
  They never change a function switch LED.

This works on every radio with customizable switches and the Lua function
`setCFSLedColor` (checked in the EdgeTX **2.12.6** source for the TX16S MK3).
Radios without that function work as before.

## Setup step by step

### 1. Install the widget

1. Download the release ZIP `lvglMultiSwNG-TABtoLED_<version>.zip`.
2. Extract it into the **root of the SD card**. The widget ends up in
   `/WIDGETS/lvglMultiSwNG/`. Replace existing files.
3. Restart the radio.

### 2. Configure the function switches (each of SW1 to SW6)

On the radio: **MODEL** → **Customizable Switches**. Then for each switch:

| Setting | Value | Why |
|---|---|---|
| Type | **Toggle** (momentary) | Every press is a new event, so after tapping a tab on the display you can switch back with the same key. |
| Group | **none** | The widget itself makes sure only one LED is green. |
| ON and OFF colour: **Allow Lua override** | **tick both** | Only then may the widget set the LED colour. |

Without "Allow Lua override" the LED keeps the switch's normal colour and
the widget cannot change it.

### 3. Assign a switch to a tab

1. Open the widget in full screen and show the tab.
2. **Tab settings** → **Edit tab**.
3. Under **Selection switch** pick the key, e.g. `SW1↓` (pressed position).
4. **Apply**.
5. Repeat for tabs 2 to 6 with SW2 to SW6.

Tip: if the tab changes on release instead of on press, pick the other
position (`SW1↑`).

### 4. Test

1. Open the widget in full screen.
2. Press SW3: tab 3 opens, SW3 is green, the other assigned switches are grey.
3. Use the arrows on the display to go to tab 2: now SW2 is green.
4. Press SW3 again: back to tab 3 and the SW3 LED.

Note: the LEDs are updated while the widget is in full screen on its control page.

## Line breaks in button names

Long names of switches and momentary buttons are no longer cut off when the
button is tall enough for several lines (e.g. 4 columns, height 95).

- **Automatic:** if a name is too wide, it is split into several lines at
  spaces. If the height is not enough, the widget uses a smaller font.
- **Manual:** a backslash `\` in the name forces a line break there, e.g.
  `Licht\vorne` shows "Licht" with "vorne" below. On the on-screen keyboard
  the `\` is on the symbol page (key `1#`).
- All lines are centred on the button.
- The name input field still shows the `\`. Only the button turns it into a
  line break. Lists and the captions of sliders and toggles show a space instead.

## For developers

- New file: `tableds.lua` (module `app.tableds`), called from `ui.lua`.
- Line breaks: `buttonText` and `wrapLines` in `ui.lua`.
- Colours: `M.onColor` (active, green) and `M.offColor` (base colour) in `tableds.lua`.
- Tests: run `lua tests/run.lua` in the `WIDGETS/lvglMultiSwNG` folder.

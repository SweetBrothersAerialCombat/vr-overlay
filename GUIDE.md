# Using the VR overlay

The overlay puts web pages (we call them **items**) into your VR game: a clock, a timer, a map, a checklist, any website. Start with the how-tos below. Each one is a few steps. The [reference](#reference) further down has every detail if you need more.

Version 0.4.0 · Updated 28 Dec 2026

## 1. Your first five minutes

Check that everything works before you change anything.

1. **Start the app.** Start *Askeborg VR Overlay* from the Start menu. A window opens and an icon appears in the system tray, next to the clock. Closing the window with the X only hides it: the app keeps running and your items stay in the headset.
1. **Start your game in VR.** The order doesn't matter. You should see a small strip with the time near the top left of your view. That's the **hud** item, which follows your head.
1. **Show the clock.** Press <kbd>Ctrl+Shift+F12</kbd>. A clock appears in front of you. Press it again to hide it.
1. **Bring things in front of you.** If the clock is behind you or off to the side, look straight ahead and press <kbd>Ctrl+Shift+F11</kbd> (Recenter).

> [!TIP]
> **Closed the window and want it back?** Start *Askeborg VR Overlay* from the Start menu again. If the app is still running, its window comes back. You can also double-click the tray icon next to the clock (it may be under the **^** arrow). To really quit, right-click the tray icon and choose *Exit*.

> [!TIP]
> **Nothing shows in the headset?** The game must run through SteamVR, or be an OpenXR game on DirectX 11 or 12, such as IL-2 Sturmovik: Great Battles, IL-2 Sturmovik: Korea or Microsoft Flight Simulator. Check that the app is running (tray icon). In SteamVR, close the SteamVR dashboard: it hides the items while it is open. If you just installed it, restart the game once.

## 2. Set your keys before you fly

Two keys are not set when you install: **Click** (click where you look) and **Mouse control** (use your mouse on an item). You need at least one of them to press anything on a page in VR.

1. In the app window, click the **Shortcuts** button at the top. The buttons there are icons; hover over one to see its name.
1. Click the **Click** field, then press the key you want. A spare key the game doesn't use is best, for example F13 from a Stream Deck.
1. Do the same for **Mouse control**. Tick *press to switch on/off* if you'd rather press once than hold the key.
1. **Joystick instead of a key?** Same box: click it and press a button on your stick or throttle, or push a hat. The box fills in with the button and the device.
1. Click **Save**. It works at once, even with the game running.

> [!TIP]
> **No Click or Mouse control field?** You have an older version (0.2.x). Install the latest one. You can see which version you have in Windows Settings → Apps.

All shortcuts: [Keyboard reference](#keys). Joystick buttons and hats, and using the search with the stick only: [Joystick and HOTAS](#joystick).

## 3. Add a website or page

1. In the app window, click **+ Add item**.
1. Give it a **Name** (for example `map`) and paste the **URL** (for example `https://…`).
1. Tick **Interactive** if you want to click or type on it. Leave it off for things you only look at, like a clock.
1. Optional: under Visibility, click the **Toggle** box and press a key or a joystick button, to show and hide it with one press.
1. Click **Save**. New items start hidden. Show it with its toggle key or the search (next how-to).

Size, distance, head-locked or cockpit-fixed and the rest: [Item settings](#items).

## 4. Show and hide items while flying

With a toggle key, press it. Without one, use the search:

1. Press <kbd>Ctrl+Shift+Space</kbd>. The search opens in front of you, and your keyboard types into it.
1. Type part of the item's name, or use <kbd>↑</kbd> <kbd>↓</kbd> to pick from the list.
1. Press <kbd>Enter</kbd> to show or hide it. <kbd>Shift+Enter</kbd> shows only that item and hides the others.

The search closes after a pick. <kbd>Esc</kbd> closes it without picking. To clear everything at once, use **Hide all**; **Restore** brings back what was showing. Both are in the search list, the tray menu and the app window.

> [!TIP]
> **Forgot a key?** Open the search, type *keys* and press <kbd>Enter</kbd> on **Shortcuts**. A list of all your keys and joystick buttons appears in front of you. <kbd>Esc</kbd> closes it, <kbd>Backspace</kbd> goes back to the search, and <kbd>↑</kbd> <kbd>↓</kbd> scroll it.

More: [Search](#search).

## 5. Move or resize an item

### In the headset, with the keyboard

1. Press <kbd>Ctrl+Shift+F10</kbd>. Every item gets a frame with its name.
1. Press <kbd>←</kbd> / <kbd>→</kbd> until the item you want has a **blue** frame.
1. Press <kbd>Enter</kbd> to grab it. The frame turns **orange**.
1. Move it with the **arrows**. Hold <kbd>Shift</kbd> and press <kbd>↑</kbd> to push it further away, <kbd>↓</kbd> to pull it closer (<kbd>PgDn</kbd> / <kbd>PgUp</kbd> do the same). Make it bigger or smaller with <kbd>+</kbd> / <kbd>−</kbd>.
1. Press <kbd>Enter</kbd> to let go, and <kbd>Esc</kbd> when you're done. It's saved.

### In the headset, with the joystick

Under **Shortcuts**, in *Arrange items with the joystick*, set a hat for **Left**, **Right**, **Up** and **Down**, and buttons for **Grab** and **Done**. Then it works like the keys: the hat chooses an item, Grab takes it, the hat moves it (hold to keep moving), Grab lets go, Done ends. **Closer**, **Further**, **Bigger** and **Smaller** can have buttons too. The buttons only do this while arranging is on, so they are free for the game otherwise.

### In the headset, with the mouse

Look at the item, hold your **Mouse control** key, then **hold the right mouse button and drag**. The wheel with the right button held pushes it further or pulls it closer.

### On the desktop

The app window shows a picture of your view. Drag an item to move it, drag a corner to resize it, scroll on it to change the distance.

> [!TIP]
> **Items in the wrong place after starting a game?** Look straight ahead and press <kbd>Ctrl+Shift+F11</kbd> (Recenter). Items that follow your head are not affected.

More: [Arranging](#arrange).

## 6. Click a button on a page

For example "Accept cookies", a timer button or a link.

1. Make sure the item is **Interactive**: in the app window, double-click the item, tick *Interactive*, save.
1. Make sure you have a **Click** key (how-to 2).
1. In the headset, turn your head so the button is straight ahead. A small white **ring** shows the spot.
1. Press your Click key. Hold it and turn your head to drag, for example a slider.

![A page with two buttons; the gaze ring sits on the accept button](images/guide/guide-1.svg)

*Look so the ring is on the button, then press Click.*

> [!TIP]
> **No ring and nothing happens?** The item isn't Interactive. Clicking does nothing on items that aren't. **Still nothing?** Check the Click key is set, and that you're in the headset: Click only works in VR.

More: [Click](#click) and [Gaze](#gaze).

## 7. Log in or fill in a form

1. The item must be **Interactive** (how-to 6).
1. Look at the text field and press **Click**, or use **Mouse control** and click it with the mouse.
1. A blue **"Typing here"** badge appears in the corner. Your keyboard now types into the page, not the game. <kbd>Ctrl+V</kbd> pastes.
1. Click the next field, or the log-in button, the same way.
1. Press <kbd>Esc</kbd> when you're done typing. Typing also stops if you click outside a field or type nothing for a minute.

**You stay logged in.** All items share their log-ins and cookie choices, and they're kept when you restart. Log in once and every item showing that site is logged in.

> [!TIP]
> **Known problems:** dropdown lists don't open in VR. Log-in buttons that open a separate window ("Sign in with Google") may not work. Accented letters typed with two keys (´ then e) don't combine; letters on their own key, like å ä ö, work. Your browser's saved passwords aren't available here.

More: [Typing into pages](#typing).

## 8. Use your mouse on a page

Better than Click for small buttons, scrolling and longer forms.

1. Look at the item and hold your **Mouse control** key (or press it once, if you chose on/off).
1. An arrow appears on the item. Move the mouse to move it; the Windows cursor and the game don't move.
1. Left-click and scroll as normal. Right-drag moves the whole item.
1. Look at another item and the arrow jumps there.
1. Release the key (or press it again) to give the mouse back to the game.

> [!TIP]
> **"Look at an item first"** means you pressed the key while not looking at an item. Clicks on items that aren't Interactive only bring them to the front.

More: [Mouse control](#mouse).

## 9. Add a kitchen timer

1. **+ Add item**, name it `timer`, URL `/timer/`, size **512 × 512**, tick **Interactive**, save.
1. Show it (how-to 4). Looking away, it shows only the digits; look at it and the buttons appear.
1. Look at **5 MIN** (or another button) and press Click. Each press adds time. **START / STOP** runs it.
1. At zero it beeps for up to 30 s. Click any button to silence it.

Tip: a URL such as `/timer/?minutes=10` starts with 10 minutes set. More: [Built-in pages](#pages).

## 10. Something isn't working

| Problem | Try this |
|---|---|
| Nothing shows in VR | Is the app running (tray icon)? Does the game run through SteamVR, or is it OpenXR on DirectX 11 or 12? For SteamVR, tray menu → *Show in SteamVR games* must be checked, and the SteamVR dashboard closed. After installing, restart the game. |
| The app window is gone | Start *Askeborg VR Overlay* from the Start menu again, or double-click the tray icon (maybe under the **^** arrow). Closing the window only hides it. |
| Forgot which key does what | In the headset: open the search and pick *Shortcuts*. <kbd>Esc</kbd> closes the list. |
| An item is missing | Toggle items start hidden each time the app starts. Show it with its key or the search. |
| Items are in the wrong place | Look ahead and press <kbd>Ctrl+Shift+F11</kbd> (Recenter). |
| Click does nothing | Double-click the item in the app window and tick *Interactive*. Set a Click key under Shortcuts. |
| No Click or Mouse control under Shortcuts | Older version. Install the latest. |
| A shortcut also does something in the game | The game sees overlay shortcuts too (except Click and Mouse control). Pick a key the game doesn't use. |
| Typing goes into the game | Click into the text field first; wait for the "Typing here" badge. |
| A page looks wrong or stuck | Tray menu → *Reload pages*. |
| Can't tell where you're aiming | Tray menu → *Show where I look* draws a dot on every item. |

Everything that's known not to work yet: [Limits and gaps](#gaps).

<a name="reference"></a>

Every feature with its settings, defaults, limits and keys. **Gap:** marks a known limit.

<a name="items"></a>

## Items

An item is a web page on a flat panel in the game. It can be a website, a file on your PC, a built-in page such as the timer, or a page you put in your web folder.

- Up to **31 items**.
- Items, their positions and your shortcuts are saved automatically, about a second after each change.
- Changing the URL, pixel size, frame rate or transparency reloads the page. Every other change applies at once without a reload. Renaming keeps the item's place in the stacking order.
- Hidden items stop drawing, so they cost almost nothing while hidden.

### Item settings

| Setting | Default | Rules and effect |
|---|---|---|
| Name (id) | `main` | 1–32 characters: letters, digits, `_` and `-`. Unique, case-insensitive. |
| URL | `/default/` | A web address (`https://…`), a file on your PC (`file://…`), or a path such as `/timer/` for built-in pages and pages in your web folder. |
| Title | the page's own title, else the name | Up to 64 characters. Used by the search. |
| Keywords | the page's own keywords, if any | Up to 20, each up to 32 characters. Trimmed and de-duplicated. |
| Description | the page's own description, if any | Up to 300 characters. Shown in the search preview. |
| Size (px) | 1024 × 768 | 16–4096 each way. Presets in the dialog: 768×192, 512×512, 1024×768, 1600×900, custom. |
| Max frame rate | 60 (new items from the dialog: 30) | 1–120 per second. Pages only redraw when something changes, so a still page costs little. |
| Transparent | on | Off gives a black background. |
| Visibility | toggle | **Always** or **toggle**. Toggle items start hidden every time the app starts. |
| Interactive | off | On: gets the gaze ring, the Click key and page mouse events. |
| Toggle / Show / Hide keys | none | Toggle items only. The three must differ from each other and from every other shortcut. |
| Lock | cockpit | **Cockpit**: fixed in the scene, moved by Recenter. **In view** (head): follows your head like a HUD. |
| Position | 0, 0, −1 m | Right, up and distance, set in cm in the item dialog. |
| Rotation | 0°, 0°, 0° | Pitch, yaw, roll. |
| Width | 0.5 m | Editors allow 0.05–3 m. Height follows the pixel aspect ratio. |
| Face me | on | The item turns to face you wherever you put it, so pitch and yaw are set for you. Roll is still yours to set. |

Not available per item: opacity, page zoom, auto-refresh, and a fade-on-look setting. Fading when you look is something a page does itself (see [Gaze](#gaze)). To reload, use the tray's *Reload pages*, which reloads all items.

### Items you get on first start

| Item | Page | Size | Visibility | Placement |
|---|---|---|---|---|
| hud | `/hud/` | 768×192 | Always | In view, 26 cm left, 22 cm up, 1 m out, 0.36 m wide |
| main ("Clock") | `/default/` | 1024×768 | Toggle, <kbd>Ctrl+Shift+F12</kbd> | Cockpit, 10 cm down, 0.7 m out, 0.5 m wide |

<a name="search"></a>

## Search

A panel that opens in front of you to find an item and show or hide it. It follows your head, slightly below eye level, 0.75 m out and 0.6 m wide. It is always in front of every item.

- Open with <kbd>Ctrl+Shift+Space</kbd> (press again to close), the tray's *Search in VR*, a joystick button, or a Stream Deck through the [HTTP API](#api).
- Closes on <kbd>Esc</kbd>, after a pick, or after **60 s** without input.
- Opening the search ends arranging and ends typing into a page.
- While it is open, typing goes to the search box. Ctrl+A, C, V, X, Y and Z edit the search text (select all, copy, paste, cut, redo, undo). Other key combinations with Ctrl, Alt or Win still go to the game.
- Take the headset off and the keys go back to Windows. Put it back on and the search has them again.

### What you see before typing

The search box is cleared each time it opens. Visible items first, then the ones you showed most recently, then by title. Each row has a chip saying *always*, *shown* or *hidden*, and the matched text is highlighted. Commands come last: **Hide all**, **Restore** (listed only when there is something to restore), **Recenter**, **Arrange items** and **Shortcuts**. Up to 200 rows; the list scrolls. A preview pane shows the selected item's title, description, address, toggle key, keywords and a live picture.

### How matching works

Case and accents are ignored, so `o` finds `ö`. Each word you type has to match somewhere in the item. Items rank by where the words match, and the points for each word add up:

| A query word that… | Score |
|---|---|
| equals the title | 100 |
| starts the title | 80 |
| starts a word in the title | 60 |
| starts the name (id) | 55 |
| starts a keyword or a word in one | 50 |
| appears in the title | 40 |
| appears in a keyword | 30 |
| has its letters in order in the title (2+ letters) | 15 |
| appears in the description | 10 |
| appears in the URL (3+ letters) | 5 |

Ties go to the item shown most recently, then to the title in number-aware order (View 2 before View 10).

### Picking

- <kbd>Enter</kbd> or a click: toggles the item. Showing it also brings it to the front.
- <kbd>Shift+Enter</kbd> or Shift+click: shows only that item and hides every other toggle item. Always-visible items stay.
- An always-visible item can't be toggled. The search says so for 3.5 s and stays open.
- Commands run directly. The search closes after any successful pick, except **Shortcuts**.

### Shortcuts list

Pick **Shortcuts** in the search (type *keys*, *shortcuts*, *help* or *joystick* to find it). The search panel then shows every key, read-only, the same ones as the app's Shortcuts dialog:

- **Everywhere**: Search, Recenter, Arrange items, Hide all, Restore, Click and Mouse control, each with its key and joystick button (shown in blue as *Btn 24* or *Hat 1 ↓*), or *not set*.
- **Items**: every item with a toggle, show or hide key or button.
- **Joystick and extra keys**: bindings from `config.json`, if any.
- The keys used in the search, while arranging items and with mouse control, and the joystick buttons you set for them.

| Key | In the Shortcuts list |
|---|---|
| <kbd>Esc</kbd> or the Search key | Closes it (and the search) |
| <kbd>Backspace</kbd>, <kbd>←</kbd> or <kbd>Enter</kbd> | Back to the search list |
| Any letter | Back to the search, typing that letter |
| <kbd>↑</kbd> <kbd>↓</kbd>, <kbd>PgUp</kbd> <kbd>PgDn</kbd> | Scroll |
| Joystick search up / down / pick | Scroll / back to the search list |

<a name="gaze"></a>

## Gaze

Gaze means **where your head points**, not eye tracking. The overlay checks which visible item is straight ahead of the centre of your view.

![Top-down: a ray from the head hits two overlapping items; the nearer one is chosen.](images/guide/guide-2.svg)

*Seen from above. When two items line up, the one **drawn on top** counts as looked at: the one you actually see. Distance doesn't matter.*

| Part | Behaviour |
|---|---|
| What counts | Visible items only, the search included. |
| Headset on | You count as in VR while a game with the overlay is showing in the headset. |
| Headset off | Within about 1.5 s: the search, arranging and typing hand the keyboard back to Windows; mouse control ends; Click and Mouse keys stop being taken from the game. |
| Gaze ring | Interactive items and the search, while mouse control is off. A small white ring with a dark edge shows where you look, and the page reacts as if a mouse were hovering there (highlights, tooltips). While Click is held the ring fills blue and shrinks to 80%. Size and colour can't be changed. |
| Reaction time | No delay or threshold. A page counts as looked at as soon as the ray hits it. |
| Pages that react | Any item you look at, interactive or not, is told so. Pages written for it can change when looked at, like the timer. |
| Show where I look | Tray option (saved). Draws an orange dot where you look on every item, for checking alignment. |
| Dwell | None. Looking never clicks by itself; you press the Click key. |

![Gaze ring over a button](images/guide/guide-3.svg)

*Gaze ring on an interactive item.*

![Debug gaze dot](images/guide/guide-4.svg)

**Show where I look* (tray), for checking where you aim.*

### For people writing their own pages

While you look at an item, its page has the attribute `data-vro-gaze` on `<html>`, and it gets a `vro-gaze` event (with `detail.gazed` true or false) when you look at it or away. Style with `html[data-vro-gaze]` to show more when looked at. The built-in timer works this way. It works on non-interactive items too.

<a name="click"></a>

## Click

The **Click** shortcut is a left mouse button at the point you're looking at. It is **unbound by default**; set it under *Shortcuts…*. A spare single key (for example F13 from a Stream Deck) works best.

- Press = button down, release = button up, at the gaze point on an interactive item.
- Hold it and look around to drag. The drag stays on the item where it started. If you release while looking away from that item, the release happens where you pressed.
- Double and triple clicks: two or three quick presses (within about half a second, without moving your head much) count as a double or triple click.
- Works on interactive items and the search. Clicking brings the item to the front.
- If the click leaves focus in a text field, typing starts (see [Typing into pages](#typing)).
- While mouse control is on, Click clicks at the mouse arrow instead of the gaze point.
- In VR the key is taken from the game, auto-repeat included. Outside VR it goes to the game and the overlay ignores it.
- Modifiers must match exactly. With a combination such as <kbd>Ctrl+F9</kbd>, the game still sees Ctrl.

<a name="mouse"></a>

## Mouse control

The **Mouse** shortcut gives your desktop mouse to the item you're looking at. It is **unbound by default**. It works as hold-to-use, or on/off with the setting *Mouse control: press to switch on/off*.

- Works only in VR. Starts only when you are looking at an item. If you aren't, the note *Look at an item first, then press the mouse key* shows in front of you for 2 s.
- While on, all mouse input is taken from the game: movement, buttons, wheel and side buttons. The Windows cursor doesn't move.
- The mouse moves a **34 px** arrow on the item. Look at another item and the arrow moves there, unless a button is held or you are moving an item.
- On interactive items, the left and middle buttons and both wheels go to the page.
- On non-interactive items, pressing a button only brings the item to the front.
- Ends when you release the key (hold mode), press it again (toggle mode), leave VR, or the item is removed or reloaded. It has no idle timeout. Buttons held at the end are released cleanly.

### Moving items with the right button

Works on any item, interactive or not, while mouse control is on.

| Action | Effect |
|---|---|
| Right-drag | Moves the item after 4 px of movement. 1 mm per pixel; face-me items swing around you at 0.08° per pixel. |
| Right button + wheel | 2 cm closer or further per notch, kept between 0.1 and 5 m. |
| Up/down limit | Face-me items can't be moved more than 85° above or below you. |
| Right click without dragging | Sent to the page as a normal right click. |
| Release | Saves. Items without face-me snap to a 0.5 cm grid. |

<a name="typing"></a>

## Typing into pages

Click into a text field with the Click key or mouse control, and your keyboard types into that page.

![Text field with a typing badge](images/guide/guide-5.svg)

*The badge in the top-right corner while the page has the keyboard.*

**Counts as a text field:** text, search, email, URL, phone, password, number, date, time, date-time, month and week inputs, text areas and editable content, including inside frames. Disabled and read-only fields don't count.

**Keys the page gets:** every key except modifiers and lock keys, Windows/menu keys, Print Screen and media keys. F-keys go to the page too. Ctrl+A, C, V, X, Y and Z go to the page for select all, copy, paste, cut, redo and undo. Other Ctrl, Alt and Win combinations still go to the game.

### Typing ends when

- you press <kbd>Esc</kbd> (the page doesn't receive it),
- you click somewhere that isn't a text field,
- you type nothing for **60 s**,
- you leave VR,
- the item is hidden, removed or reloaded,
- or the search or arranging opens.

Not supported: dead keys (accents typed with two keys), IME input, and dropdown lists (`<select>`), which are not drawn in VR.

<a name="arrange"></a>

## Arranging

There are three ways to place items. All of them apply live in the headset and are saved about 1 s after the last change.

### Face me

![Top-down: face-me items sit on an arc and turn to face the seat; moving swings them around at the same distance](images/guide/guide-6.svg)

*Seen from above. With face-me on, an item's pitch and yaw are computed from its position, so it always points at you. Left/right moves swing it around you at the same distance; closer/further changes the distance.*

### In VR: arrange mode

Open with <kbd>Ctrl+Shift+F10</kbd>, the tray, or *Arrange items* in the search. It needs at least one item.

- Shows every item while it's on, always-visible ones included. On exit, what was visible before comes back.
- The first item in the list is selected to start with.
- Ends on <kbd>Esc</kbd>, the shortcut again, opening the search, or **3 minutes** without input. With the headset off it stays on, but releases the keys and the 3 minutes keep counting.
- Only the keys listed below are taken, and only without Ctrl, Alt or Win. With the headset off, the keys go back to Windows.
- **With the joystick:** under Shortcuts, *Arrange items with the joystick* gives every key a button: previous/next item, grab, left/right/up/down, closer/further, bigger/smaller, done. They act only while arrange mode is on, and the game still gets them. Holding a direction, distance or size button repeats it, like a held key.

![Three item frames: other items in faint white, the selected one in blue, the grabbed one in orange](images/guide/guide-7.svg)

*Frames in arrange mode. Selected is blue, grabbed is orange, everything else is faint white with its name.*

The keys are listed under [Keyboard reference](#keys).

### In VR: with the mouse

Hold the Mouse key, look at the item and right-drag. See [Mouse control](#mouse).

### On the desktop: the Arrange page

- A perspective picture of the headset view, assuming a 104° × 96° field of view (Quest 3). It opens at an 80° wide view; scroll on empty space to zoom between 30° and 104°.
- A comfort guide marks ±30° sideways and ±20° up and down.
- Items are drawn with live snapshots, refreshed every 1.5 s. Hidden items are faded.
- Drag moves on a 0.5 cm grid (face-me items move around you). Drag a corner to resize from the centre, 0.05–3 m.
- Scroll on an item: distance × 1.05 per notch (Shift: × 1.01), 0.1–5 m.

## Recenter, hide all, restore, stacking

| Feature | Default key | Behaviour |
|---|---|---|
| Recenter | <kbd>Ctrl+Shift+F11</kbd> | Cockpit items move to your current head position, turning with your heading only (no tilt). Ignored if the head isn't tracked. There is no automatic recenter: in each new game session, cockpit items start from the game's own centre point until you press it. |
| Hide all | unbound | Hides every item, always-visible ones too, and remembers what was showing. Pressing it again keeps the first memory. The search is not affected. |
| Restore | unbound | Shows exactly what Hide all hid. Does nothing if there is nothing to restore. |
| Show only (solo) | Shift+Enter in search | Shows one item and hides other toggle items. |
| Stacking | none | Showing an item, or clicking or pressing a mouse button on it, brings it to the front. The order is saved. All items are drawn above the game; the search is drawn above all items. |

Visibility of toggle items is not remembered across restarts; they start hidden. Position, size, stacking order and settings are remembered.

<a name="pages"></a>

## Built-in pages

### Kitchen timer `/timer/`

![Timer while looking away shows only digits; when looked at shows the full timer](images/guide/guide-8.svg)

*Fades out over 0.6 s when you look away and in over 0.25 s when you look at it. It also shows in full while ringing. Outside VR it always shows in full. Layout is approximate.*

| Part | Behaviour |
|---|---|
| Buttons | 5 min, 3 min, 1 min, 10 sec, 10 min (each adds time), RESET, START/STOP. The item must be interactive. |
| Adding time | Adds to the current time. If running, it keeps running. If stopped, it becomes a countdown. Maximum 99:59. |
| Count up | START at 00:00 counts up like a stopwatch. |
| Display | Rounds up, so 00:01 shows until the very end. |
| Alarm | At zero: stops, digits blink every 0.5 s, four 3000 Hz beeps 0.12 s apart, repeated at most once a second, for **30 s**. Any button silences it; the first START/STOP press after the alarm only silences. |
| Keys | <kbd>Space</kbd> start/stop, <kbd>R</kbd> reset. These only work in a desktop browser: in VR a page gets the keyboard only while a text field has focus, and the timer has none. **Gap:** |
| Keeps running | Based on timestamps, so it keeps counting while hidden. State survives reloads and app restarts. Each distinct URL is its own timer. |
| URL options | `?minutes=`, `seconds=`, `duration=` (`1m30s`, `90s`, `1.5h`, `3:00`, `1:02:03`; values add up). `sound=off` mutes. `fade=off` always shows the full timer. |
| Best size | Square, for example 512 × 512. |

### Other pages

| Page | What it shows |
|---|---|
| `/default/` | Clock (hours, minutes, seconds, long date) and the app status, checked every 5 s. |
| `/hud/` | A sample strip with SPD, HDG and TIME. Only TIME works; SPD and HDG show "---" **Placeholder:** |
| `/launcher/` | The search. |
| `/config/` | The desktop Arrange page. |

Your own pages go in `%LOCALAPPDATA%\VrOverlay\web` (tray: *Open web folder*). Files there are served first and replace built-in files with the same path.

<a name="keys"></a>

## Keyboard reference

### Global shortcuts

All can be changed under *Shortcuts…* on the Arrange page. Each one must be unique across items and actions.

| Action | Default | Does | Taken from the game? |
|---|---|---|---|
| Search | <kbd>Ctrl+Shift+Space</kbd> | Open or close the search | No, the game sees it too |
| Recenter | <kbd>Ctrl+Shift+F11</kbd> | Recenter cockpit items | No |
| Arrange | <kbd>Ctrl+Shift+F10</kbd> | Start or end arrange mode | No |
| Hide all | unbound | Hide every item | No |
| Restore | unbound | Bring back what Hide all hid | No |
| Click | unbound | Left click where you look; hold to drag | Yes, while in VR |
| Mouse | unbound | Mouse control on the item you look at | Yes, while in VR |
| Per item: toggle / show / hide | unbound (seed item *main*: <kbd>Ctrl+Shift+F12</kbd>) | For toggle items | No |

- Shortcuts work while the game is in front. They act when pressed, holding doesn't repeat them, and the modifiers must match exactly (left and right Ctrl, Shift and Alt count as the same). Except for Click and Mouse, the game sees the keys too, so pick keys the game doesn't use.
- The Shortcuts dialog can record F1–F24, letters, digits, numpad digits, arrows, Insert, Delete, Home, End, Page Up/Down, Pause, Space, ```, `-` and `=`. Other keys (Enter, Tab, Backspace, brackets, numpad operators) can only be set in `config.json` or the API.

### Keys inside each mode

Every one of these can have a joystick button as well, set under Shortcuts: see [Joystick and HOTAS](#joystick).

| Key | Does |
|---|---|
| **Search open** |  |
| Letters, digits, symbols | Type in the search box |
| <kbd>Ctrl+A</kbd> <kbd>C</kbd> <kbd>V</kbd> <kbd>X</kbd> <kbd>Y</kbd> <kbd>Z</kbd> | Select all, copy, paste, cut, redo, undo |
| <kbd>↑</kbd> <kbd>↓</kbd> | Previous / next row, wrapping around |
| <kbd>Tab</kbd> <kbd>Shift+Tab</kbd> | Same as ↓ / ↑ |
| <kbd>PgUp</kbd> <kbd>PgDn</kbd> | Five rows up / down, stopping at the ends |
| <kbd>Enter</kbd> | Toggle the item, or run the command |
| <kbd>Shift+Enter</kbd> | Show only this item |
| <kbd>Esc</kbd> | Close |
| Search shortcut | Close |
| **Arrange mode, nothing grabbed** |  |
| <kbd>←</kbd> <kbd>↑</kbd> | Select previous item |
| <kbd>→</kbd> <kbd>↓</kbd> | Select next item |
| <kbd>Tab</kbd> <kbd>Shift+Tab</kbd> | Next / previous item |
| <kbd>Enter</kbd> | Grab the selected item |
| <kbd>Esc</kbd> | End arrange mode |
| **Arrange mode, item grabbed** |  |
| <kbd>←</kbd> <kbd>→</kbd> <kbd>↑</kbd> <kbd>↓</kbd> | Move 1 cm (Shift+←/→: 5 cm). Face-me items: 1° around you (Shift+←/→: 5°) |
| <kbd>Shift+↑</kbd> <kbd>Shift+↓</kbd> | Further / closer, 1 cm, 0.1–5 m |
| <kbd>PgUp</kbd> <kbd>PgDn</kbd> | Closer / further, 1 cm (Shift: 5 cm), 0.1–5 m |
| <kbd>+</kbd> <kbd>=</kbd> <kbd>Num +</kbd> | Wider by 1 cm (Shift: 5 cm), up to 3 m |
| <kbd>−</kbd> <kbd>Num −</kbd> | Narrower by 1 cm (Shift: 5 cm), down to 0.05 m |
| <kbd>Enter</kbd> | Let go |
| <kbd>Tab</kbd> <kbd>Shift+Tab</kbd> | Let go and select next / previous |
| <kbd>Esc</kbd> | End arrange mode |
| **Typing into a page** |  |
| All typing keys, F-keys | Go to the page |
| <kbd>Ctrl+A</kbd> <kbd>C</kbd> <kbd>V</kbd> <kbd>X</kbd> <kbd>Y</kbd> <kbd>Z</kbd> | Select all, copy, paste, cut, redo, undo in the page |
| <kbd>Esc</kbd> | Stop typing (not sent to the page) |
| Other Ctrl / Alt / Win combinations | Go to the game |
| **Mouse control on** |  |
| Mouse move | Moves the arrow on the item |
| Left, middle button, wheels | Go to the page (interactive items) |
| Right-drag, right + wheel | Move the item, push it closer or further |
| Click shortcut | Clicks at the arrow |
| **Desktop Arrange page (item selected)** |  |
| <kbd>←</kbd> <kbd>→</kbd> <kbd>↑</kbd> <kbd>↓</kbd> | Move 1 cm (Shift: 5 cm), or 1° / 5° for face-me items |
| <kbd>PgUp</kbd> <kbd>PgDn</kbd> | Closer / further |
| <kbd>+</kbd> <kbd>=</kbd> <kbd>−</kbd> | Wider / narrower |
| <kbd>Enter</kbd> | Open the item's details |
| <kbd>Esc</kbd> | Deselect |
| <kbd>F12</kbd> | Developer tools for the window |
| **Kitchen timer (desktop browser only)** |  |
| <kbd>Space</kbd> | Start / stop |
| <kbd>R</kbd> | Reset |

## Who gets the keys

The overlay only takes the keyboard or mouse while you are using it, and only while the headset is on.

| Situation | Keyboard | Mouse | Ends after |
|---|---|---|---|
| Flying, nothing open | Game. Global shortcuts are read but not taken, except Click and Mouse | Game |  |
| Search open | Search, plus Ctrl+A/C/V/X/Y/Z. Other Ctrl/Alt/Win combinations go to the game | Game | 60 s idle |
| Arrange mode | Only arrows, Tab, Enter, Esc, PgUp/PgDn, + and −, without Ctrl/Alt/Win | Game | 3 min idle |
| Typing into a page | Page, plus Ctrl+A/C/V/X/Y/Z | Game | 60 s idle |
| Mouse control | Game | Overlay, all of it | Key released or pressed again |
| Headset off | Windows. The search and arrange mode stay open and take the keys back when you return. | Windows | About 1.5 s after taking it off |

Your overlay shortcuts always work, even while the search, arrange mode or typing has the keyboard. They are never typed into the page, so a search shortcut without modifiers (for example F13) closes the search again.

<a name="joystick"></a>

## Joystick and HOTAS

- Joysticks, throttles and gamepads work. The game still gets every button.
- Every shortcut can be a joystick button instead of a key: under **Shortcuts** and in the item dialog, click the action's box and press the button, or push a hat, instead of a key. A new press replaces what was there; Backspace or ✕ clears it. Buttons are saved with your items and work at once.
- The box shows the button number (as in Windows' game controller settings) or the hat and direction, and the device's name. Two actions can't share a button; the app says which one has it.
- **Search with the stick only:** under Shortcuts, set buttons for *Up*, *Down*, *Pick*, *Show only* and *Close*. With a hat on them you can open the search, choose an item and show it without touching the keyboard.
- **Arrange with the stick only:** under Shortcuts, *Arrange items with the joystick* has a button for each arrange key: previous and next item, grab, left, right, up, down, closer, further, bigger, smaller, done. A hat on the four directions chooses items before grabbing and moves the grabbed one after. Hold to keep moving. These act only while arranging is on.
- POV hats have directions up, right, down and left. Each direction covers about 92° (up is 314°–46°), so a diagonal counts as both.
- Click and Mouse control on a button act on press and release, like the keys: hold to drag, hold for mouse control.
- While you set a button, that press does nothing else in the overlay. You can do it with the game running.

### config.json bindings

For scripts and old setups, `bindings` in `config.json` (next to the app) still works. They are read at startup only, name the device by vendor and product id (the tray's *Show joystick button presses* shows them), and are listed under *Joystick and extra keys* in VR. A button used there can't be set in the app as well.

| Binding action | Does |
|---|---|
| `toggle` / `show` / `hide` | For one item (needs `panel`) |
| `hideAll`, `restore`, `recenter`, `editMode` | Same as the keyboard shortcuts |
| `launcher` | Open or close the search |
| `launcherUp`, `launcherDown` | Move in the search list |
| `launcherSelect` | Same as Enter |
| `launcherSelectOnly` | Same as Shift+Enter (show only that item) |
| `launcherClose` | Close the search |
| `editPrev`, `editNext`, `editGrab`, `editLeft`, `editRight`, `editUp`, `editDown`, `editCloser`, `editFurther`, `editBigger`, `editSmaller`, `editDone` | The arrange mode keys; only while arranging |
| `click`, `mouse` | Act on press and release, like the keys. Joystick only. |

## Desktop app

### Tray menu, top to bottom

| Entry | Does |
|---|---|
| Show &lt;item&gt; | One checkbox per toggle item |
| Arrange panels… | Opens the window (also: double-click the icon) |
| Open in browser | The Arrange page in your default browser |
| Arrange in VR | Arrange mode; checked while on |
| Search in VR | Opens the search; checked while open |
| Preview ▸ | A desktop window showing exactly what an item looks like in VR |
| Recenter, Hide all, Restore | Restore is enabled only when possible |
| Reload pages | Reloads every item, ignoring the cache (not the search) |
| Show joystick button presses | For finding button numbers; not saved |
| Show where I look | The gaze dot; saved |
| Show in SteamVR games | On by default; saved. Also tells whether SteamVR is running and showing the items |
| Open status page / web folder / log folder |  |
| Exit |  |

### Window

- Shows the Arrange page. Opens at start unless started with `--minimized`. Closing it only hides it; the app keeps running in the tray.
- Size and position are remembered, if still on a connected monitor. Minimum 760 × 520.
- Header buttons: Hide all, Restore, Recenter, Shortcuts…, + Add item. There is no button for the search or arrange mode.
- Sidebar: every item, with a show/hide box for toggle items and ● for always-visible ones.
- Item dialog: name, URL, title, keywords, description, size, frame rate, transparent, interactive, visibility, the three item shortcuts, lock, face me, position in cm, rotation in degrees. Delete needs a second click within 3 s.
- Starting the app a second time brings up the window of the one already running.

<a name="api"></a>

## HTTP API

For Stream Deck buttons, voice tools and scripts. Send requests to `http://localhost:47800`. Only programs on this PC can use it, and websites can't change anything through it.

| Request | Does |
|---|---|
| `GET /api/status` | Uptime, SteamVR (`Off`, `NotRunning`, `Connected`, `Drawing`) and items |
| `GET /api/panels` | Every item with its settings and whether it is showing |
| `POST /api/panels/{id}/toggle\|show\|hide` | Show or hide an item. Fails if the item is always visible. |
| `POST /api/panels` | Add an item. Fails if the name or a shortcut is taken, or there are already 31 items. |
| `PUT /api/panels/{id}` | Change or rename an item |
| `DELETE /api/panels/{id}` | Remove an item |
| `PUT /api/panels/{id}/placement` | Move an item; applies live |
| `GET /api/panels/{id}/snapshot.png?max=640` | A picture of the item. `max` sets the size in pixels. |
| `GET /api/overlay` | Whether Restore is possible, shortcuts, settings |
| `PUT /api/shortcuts` | All 7 global shortcuts |
| `PUT /api/settings` | `showGaze`, `mouseToggle`, `steamVr`. Send all of them. |
| `POST /api/hide-all`, `/restore`, `/recenter`, `/edit-mode` | Same as the shortcuts |
| `GET /api/gaze` | Whether you're in VR, which item you're looking at, where on it, and how far away |
| `GET /api/launcher` | What the search lists |
| `POST /api/launcher/open\|close` | Open or close the search |
| `POST /api/launcher/solo/{id}` | Show only this item |

## Requirements and files

| Area | Detail |
|---|---|
| System | Windows 10 or 11, 64-bit. Nothing else to install. |
| Games | OpenXR games that use DirectX 11 or DirectX 12, for example IL-2 Sturmovik: Great Battles, IL-2 Sturmovik: Korea, Microsoft Flight Simulator 2020 and 2024. SteamVR games, on any graphics API, with or without OpenComposite. |
| SteamVR | The items show by themselves when SteamVR runs; the app never starts SteamVR. Items never show twice: when an OpenXR game already shows them, the SteamVR ones hide. Use **Recenter** if cockpit items are not in front of you. |
| Not supported | OpenXR games on Vulkan or OpenGL, unless they run through SteamVR (they run normally, without the overlay). Old Oculus-only games. |
| GPU | The app and the game must use the same graphics card. |
| Turning it off for a game | The overlay joins every OpenXR game by itself. To start a game without it, set the environment variable `DISABLE_XR_APILAYER_VROVERLAY_overlay=1` for that launch. For SteamVR games, uncheck *Show in SteamVR games* in the tray menu. |
| Start order | Start the game and the app in any order. If the app is closed, items disappear from the game within 3 s. |
| Safety | If something goes wrong in the overlay, it switches itself off for that game session and the game carries on. |
| Install | MSI, one admin prompt, to `C:\Program Files\Askeborg VR Overlay`. Upgrades in place; downgrades are blocked. If a game is running, the update completes after a restart. No autostart with Windows. |
| Start options | `--minimized`, `--console`, `--preview`, `--config <path>` |
| Your data | `%LOCALAPPDATA%\VrOverlay\`: `panels.json` (items, shortcuts, settings), `web\` (your pages), `logs\`. If `panels.json` is damaged it is kept as `panels.json.bad` and the starting items come back. |
| Logs | Tray: *Open log folder*. `host.log` is the app (the previous run is `host.prev.log`); there is one `layer-<game>.log` per game. |
| Network | No update check, telemetry or account. Nothing leaves your PC except the pages you open. |

<a name="gaps"></a>

## Limits and gaps

| Item | Status |
|---|---|
| Vulkan and OpenGL games outside SteamVR | **Gap:** No overlay. The game runs normally without it. |
| Dropdowns, IME, dead keys | **Gap:** Not supported. |
| Toggle items after restart | **Gap:** Start hidden. |
| Too many items showing | **Limit:** Headsets limit how many overlays a game can show. If the limit is reached, the bottom-most items stop showing without warning; the search and the items on top stay. |
| HUD sample | **Placeholder:** Speed and heading are not connected to the game. |
| Joystick axes | **Gap:** Only buttons and hats; an axis or slider can't be a shortcut. The game always sees the buttons, Click and Mouse included. |
| Timer keys in VR | **Gap:** Space and R can't reach the timer in VR. Use its buttons. |

Describes version 0.4.0. Values are defaults; most can be changed per item or under Shortcuts.

# LazyBags changelog

## 0.3.7

### Changed
- **Faster auto loot is on to start with.** Loot windows empty the moment they open. Untick it in the options, or type `/lb fastloot off`. It needs the game's own Auto Loot turned on.

## 0.3.6

### Fixed
- **Money:** your gold, silver and copper show with their little coin icons on every character. A character running only LazyBags showed the amount as one long number of copper.

## 0.3.5

### Fixed
- **Your equipped bags:** the row of bag icons along the bottom of the window now shows. Point at one to see the bag and its free slots, drop a new bag on it to swap, or drag it off to take it out.
- **At the bank:** your bags open with the bank right beside them.

## 0.3.4

### Fixed
- **Errors in combat:** the bag window no longer replaces the game's bag functions, it hooks them, so the game's own code is not left tainted. This stops cooldown errors that a reload used to clear. B, the bag buttons and right-click on items work as before.

## 0.3.3

Fully restart the game after updating (this version adds a new file).

### New
- **Version line in the settings:** shows which version is running and whether a newer one has been seen. An addon cannot look it up online, so it learns of a newer version from players in your group or guild who run one, and says so in chat once.


## 0.3.2

Fully restart the game after updating (this version adds a new file).

### Fixed
- **Right-click in the bag window:** any usable item (food, recipes, potions) can always be right-clicked to use it. The click is re-armed every time the bags are drawn and again just before each click.

### Changed
- **A new look:** the bag window, its settings panel, the bank slots panel and their buttons use the same navy and gold style as Forever Lazy.

## 0.3.1

A /reload is enough after updating from 0.3.0.

### Fixed
- **LootTools error on every bag change:** with both the new item glow and the New section switched off, picking up or moving items raised an error.

## 0.3.0

A /reload is enough after updating from 0.2.0.

### New
- **New section:** what came in since you last closed your bags sits together at the top.
- **Open me section:** clams, lockboxes and loot bags.
- **Soul Shards section.**
- **Your own categories:** press "+ New category", name it, and drag items onto its heading.
- **Collapse headings:** click any heading to fold it away. Searching opens everything.

### Changed
- **Grey items always go under Junk**, even new ones and openable ones.

## 0.2.0

Full restart needed after updating.

### New
- **Update arrow:** a green arrow at the top of your bags says "Update available" once someone in your group or guild has a newer LazyBags.

## 0.1.0

Full restart needed to install.

### New
- The first release: the bags from Forever Lazy as their own addon.

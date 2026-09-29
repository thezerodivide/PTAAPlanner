# PTAAPlanner

PTAAPlanner is a Project Triune Alternate Advancement planning and automatic purchasing tool for MacroQuest.

It provides a graphical interface for building prioritized AA purchase lists and includes a native Lua AA spender. No MQ2AASpend plugin is required.

PTAAPlanner uses prerequisite data and AA descriptions generated from the Project Triune database. It follows the progression plan you choose; automatic prerequisite additions are optional.

## Features

PTAAPlanner includes:

* Graphical AA browsing and selection
* General, Archetype, Class, and Special AA categories
* Custom purchase priorities
* Target-rank selection
* Automatic removal of completed priorities
* Native Lua AA purchasing
* Automatic AA spending
* Manual **Spend Next Now**
* Queued manual purchases when a safety condition is active
* Configurable purchase safety checks
* Fast AA Purchase support
* Live unspent AA point display
* Priority-list AA cost estimates
* Effective next purchase, next rank, and cost display
* Database-backed prerequisite validation when adding AAs
* Optional prerequisite-aware queue skipping
* Optional skipping of unresolved AAs after a catalog refresh and failed retry
* Optional automatic insertion, raising, and reordering of missing prerequisite chains
* Expandable AA descriptions from the bundled Project Triune data file
* Automatic restoration of original priority when prerequisites are satisfied
* Distinct handling for duplicate AA names, including same-name entries within the same tab
* Compact and full UI modes
* Saved AA lists
* Import/export support
* Diagnostic logging

## Requirements

* Project Triune
* MacroQuest compatible with Project Triune
* PTAAPlanner
* `PTAAPrereqData.lua` from the **same release**

PTAAPlanner v0.2 and later do **not** require MQ2AASpend or PTMQ2AASpend.

## Installation

Download the release ZIP, which contains both files:

```text
aaplanner.lua
PTAAPrereqData.lua
```

Copy both files to:

```text
MacroQuest\lua\
```

Start PTAAPlanner with:

```text
/lua run aaplanner
```

The planner will create its configuration and saved-list data automatically in the MacroQuest config directory.

## Basic Usage

Start PTAAPlanner:

```text
/lua run aaplanner
```

PTAAPlanner builds its AA catalog from the currently logged-in character's in-game Alternate Advancement window. The catalog determines which AAs are visible; the bundled database provides prerequisite structure and description text.

Refresh the AA catalog if necessary.

Add AAs to the **Purchase Priority** list and arrange them in the order you want them purchased.

Use the `>` caret beside an AA in the catalog or queue to show its in-game description. Text comes from `PTAAPrereqData.lua` and is loaded on demand. For duplicate AAs, the planner may briefly select the exact AA row to identify the correct database entry; it waits until any active purchase finishes before doing so.

For each AA, you can set:

* `M` to continue purchasing through the maximum available rank
* A specific rank number to stop at that rank

When your priority list is ready, click:

```text
Enable Auto Spend
```

PTAAPlanner will purchase eligible AAs directly through the in-game Alternate Advancement window in the displayed priority order.

No external AA spending plugin is required.

## Purchase Priority

The Purchase Priority panel determines the order in which PTAAPlanner attempts to purchase AAs.

PTAAPlanner always works from the highest incomplete priority downward.

When **Skip unmet prerequisites** is enabled, an AA may be temporarily bypassed only when PTAAPlanner can positively confirm that one of its explicit AA prerequisites is unmet. The skipped AA remains in its original queue position and automatically regains priority once the prerequisite is satisfied.

Unknown or unresolved prerequisite state is never treated as a confirmed unmet prerequisite.

The separate **Skip unresolved AAs after retry** option handles recoverable pre-purchase errors. After PTAAPlanner refreshes the catalog and the retry still fails, it can temporarily bypass that exact queued AA and try the next one. It never skips uncertain purchase outcomes or unsafe identity and confirmation errors. A catalog refresh or queue edit allows skipped AAs to be retried.

An entry is automatically removed when:

* Its selected target rank has been reached
* An AA set to `M` has reached its maximum available rank

The next incomplete entry then becomes the active priority.

The panel also displays:

* Current unspent AA points
* Known priority-list AA cost
* Additional AA points needed
* Next AA to be purchased
* Current rank
* Next rank
* Target rank
* Next-rank cost
* Native Auto Spend status

### Future Rank Costs

Project Triune's RoF2 AA data does not always expose the cost of ranks that are not yet immediately trainable.

When PTAAPlanner can resolve the entire remaining list, it may display:

```text
Priority List Cost: 42 AA
Additional AA Needed: 25
```

When future rank costs are not yet available, PTAAPlanner reports only the cost it can verify:

```text
Priority List Cost: at least 18 AA
(some future rank costs unresolved)
```

PTAAPlanner does not guess unknown future rank costs.

## Native Lua Auto Spend

Beginning with v0.2, AA purchasing is handled directly by PTAAPlanner.

The previous MQ2AASpend handoff is no longer used.

To enable automatic spending, click:

```text
Enable Auto Spend
```

When enough AA points are available, PTAAPlanner:

1. Evaluates the priority list and determines the effective next purchase
2. Applies the enabled prerequisite and unresolved-AA skipping options
3. Verifies the selected candidate and its next-rank cost
4. Opens the in-game Alternate Advancement window if necessary
5. Selects the correct AA category
6. Locates the intended AA
7. Selects and verifies the exact AA row
8. Activates the Train button
9. Handles the purchase confirmation if one appears
10. Verifies the purchase by checking the AA rank and AA point total
11. Removes completed priorities and continues evaluating the queue

If PTAAPlanner encounters a recoverable catalog or state error, it refreshes the catalog and retries once. Unsafe identity or confirmation errors stop Auto Spend immediately. An uncertain purchase outcome is never treated as permission to spend again or move to another AA.

## Fast AA Purchase

PTAAPlanner supports EverQuest's **Fast AA Purchase** option.

When Fast AA Purchase is enabled, EverQuest may complete the purchase immediately without displaying a confirmation window.

PTAAPlanner detects the resulting AA rank or AA point change and treats the purchase as successful without waiting for a confirmation dialog.

Normal confirmation-dialog purchasing is also supported.

## Purchase Verification and Safety

PTAAPlanner includes several protections intended to prevent the wrong AA from being purchased.

Before training an AA, PTAAPlanner verifies the selected AA row and reasserts the intended selection immediately before clicking Train.

If a confirmation dialog appears, PTAAPlanner checks that its text corresponds to the planned AA before clicking **Yes**.

PTAAPlanner will not blindly confirm an unrelated dialog.

Auto Spend is stopped when conditions such as the following occur:

* The intended AA cannot be found
* The selected AA row changes unexpectedly
* The selected row cannot be safely verified
* An unrelated confirmation dialog is already open
* The confirmation dialog does not match the planned AA
* AA prerequisites are not met
* A purchase cannot be verified after it is attempted

This behavior favors stopping safely over risking an unintended AA purchase.

## Auto Spend Safety Checks

PTAAPlanner includes individually configurable pre-purchase safety checks.

Open:

```text
Auto Spend Safety Checks
```

to configure them.

Available checks include:

* **Casting**
* **Moving**
* **Navigating**
* **In Combat**
* **Using AutoFire**
* **Live XTargets / Aggro**

When an enabled condition is active, PTAAPlanner temporarily delays the purchase.

These checks are the sole pre-purchase activity gate. PTAAPlanner does not pause, resume, or otherwise control Triune AutoCombat. If a condition such as navigation is expected during normal play, simply disable that safety check.

The default settings are intended to avoid conditions that are most likely to interfere with the UI purchase process while allowing normal automated hunting behavior.

If a particular check is unnecessary for your setup, it can be disabled.

Safety-check settings are saved between sessions.

## Spend Next Now

Use:

```text
Spend Next Now
```

to manually request the next priority purchase without enabling continuous Auto Spend.

If an enabled safety condition is currently active, the request is queued rather than discarded.

PTAAPlanner will automatically retry the request when the blocking condition clears.

While a manual request is queued, the button changes to:

```text
Cancel Queued Spend
```

Use it to cancel the pending request.

## AA Requirements and Prerequisites

PTAAPlanner uses prerequisite relationships generated directly from the Project Triune database.

The in-game AA window remains authoritative for which AAs the current character can see. The generated data supplies prerequisite structure and AA description text; the live character state supplies trained ranks.

PTAAPlanner also tracks duplicate AA names by tab and occurrence, so same-name entries in the same AA tab remain distinct in the catalog, queue, persistence, and purchase-selection paths.

### Add-Time Validation

When you add an AA to the priority list, PTAAPlanner validates its explicit AA prerequisite chain.

By default, if an unmet prerequisite is not already trained or scheduled earlier in the queue at a sufficient target rank, the AA is not added and PTAAPlanner tells you what prerequisite is missing.

With **Automatically add missing prerequisites** off (the default), PTAAPlanner does not add or reorder prerequisites when you add an AA.

Unknown or unresolved prerequisite data fails closed during add-time validation rather than allowing an uncertain plan entry.

### Optional Runtime Skipping

PTAAPlanner can optionally skip AAs whose explicit AA prerequisites are confirmed unmet.

Enable:

```text
Skip AAs with unmet prerequisites
```

When enabled:

* PTAAPlanner checks the original priority list in order
* Only a confirmed unmet AA prerequisite causes an entry to be skipped
* `CanTrain=false` by itself is **not** treated as proof of an unmet prerequisite
* Unknown, malformed, or unresolved prerequisite state is **not** skipped
* The first non-skipped incomplete entry becomes the effective next purchase
* PTAAPlanner does not reach farther down the list merely because a later AA is cheaper
* Skipped entries remain in their original queue positions
* Prerequisites are re-evaluated continuously
* Once a prerequisite is satisfied, the skipped AA automatically regains its original priority

If prerequisite skipping is disabled, PTAAPlanner follows the list strictly and waits on the highest incomplete priority.

### Optional Skip After an Unresolved Error

Enable **Skip unresolved AAs after retry** to keep spending on later priorities when a recoverable error for the current AA persists after Refresh Catalog and one retry.

* The failed AA stays in the queue and is marked as skipped for its current rank.
* The next eligible queued AA is considered; PTAAPlanner does not choose a progression path or buy an AA outside your queue.
* Identity mismatches, confirmation errors, and uncertain outcomes after a Train click still stop Auto Spend.
* Refresh Catalog or edit the queue to retry skipped AAs.

This setting is independent of **Skip AAs with unmet prerequisites** and is off by default.

### Optional Automatic Prerequisite Adding

Enable **Automatically add missing prerequisites** before adding an AA to let PTAAPlanner make its prerequisite chain purchasable in queue order. This option is off by default.

When needed, PTAAPlanner can:

* Insert missing prerequisite AAs ahead of the AA you selected
* Raise a prerequisite target that is too low, while preserving a higher target or `M`
* Move an existing prerequisite earlier, reuse shared prerequisites, and resolve recursive chains
* Preserve the relative order of unrelated queued AAs

The complete queue change is planned and applied as one transaction. If a prerequisite reference is missing or malformed, a cycle is detected, or an exact duplicate AA cannot be identified safely, the queue remains unchanged and PTAAPlanner reports why. It never expands an ambiguous prerequisite into multiple AAs.

### AA Descriptions

Click the `>` caret beside an AA in the catalog or Purchase Priority list to expand its description. The wording comes from `PTAAPrereqData.lua`, not a bulk scan of the AA window. Descriptions are fetched on demand and cached until Refresh Catalog.

When two database AAs share a name and tab, PTAAPlanner can select the exact visible row and read its embedded AA ID (`/alt toggle` or `/alt activate`) to choose the matching database description. This lookup waits while a purchase is active and does not click Train.

## Compact Mode

PTAAPlanner includes a Compact Mode for keeping essential AA information visible while playing without occupying a large portion of the screen.

Compact Mode displays:

* Unspent AA points
* Native Auto Spend status
* Next purchase
* Current rank
* Next rank
* Target rank
* Next-rank cost
* Remaining priority count

Compact Mode also includes controls to enable or disable Auto Spend.

Switch to Compact Mode with:

```text
/aaplanner compact
```

Return to Full Mode with:

```text
/aaplanner full
```

You can also switch modes from the PTAAPlanner interface.

The selected mode is remembered between sessions.

## Saved Lists

PTAAPlanner allows reusable AA plans to be saved locally.

Use the saved-list controls to:

* Save the current priority list
* Load a saved list
* Delete a saved list

This makes it easy to maintain separate AA plans for different characters, class combinations, or progression stages.

## Import / Export

PTAAPlanner supports importing and exporting priority lists.

This can be used to:

* Back up AA plans
* Share AA plans with other players
* Move plans between characters
* Move plans between MacroQuest installations

Use:

```text
Copy Planner Format
```

to copy the current list to the clipboard.

PTAAPlanner's native export format begins with:

```text
AAPLANNER1
```

The import window also accepts supported legacy `Name|Rank` list entries.

Importing a list replaces the current working priority list.

## Automatic Saving

PTAAPlanner automatically saves its working configuration when changes are made.

Saved data includes:

* Current working priority list
* Named saved lists
* Compact Mode preference
* Prerequisite-skipping preference
* Skip-unresolved and automatic-prerequisite preferences
* Auto Spend safety-check settings

This helps protect the current configuration if EverQuest or MacroQuest closes unexpectedly.

## Debugging

Run:

```text
/aaplanner debug
```

PTAAPlanner prints diagnostic information and writes a detailed priority snapshot to its debug log.

Debug information includes:

* PTAAPlanner version
* AA catalog statistics
* Current AA points
* Purchase priorities
* Current and target ranks
* Known remaining costs
* Next-rank costs
* Native Auto Spend status
* Pending purchase state
* Queued manual purchase state
* Prerequisite-evaluation state
* Unresolved-AA skip state and recovery attempts
* Automatic prerequisite transaction decisions and failures
* Effective queue candidate
* Auto Spend safety-check settings

The debug log is character-specific and uses a filename similar to:

```text
PTAAPlanner_<Server>_<Character>_debug.log
```

Purchase activity and important Auto Spend failures are also logged, including:

* Successful AA purchases
* Prerequisite evaluation and skips
* Trainability blocks
* Confirmation mismatches
* Purchase verification timeouts

Automatic verbose snapshots are disabled in release builds. `/aaplanner debug` still forces a full diagnostic snapshot.

When reporting an AA purchasing issue, please include this log whenever possible.

## Useful Commands

```text
/lua run aaplanner
/lua stop aaplanner

/aaplanner
/aaplanner show
/aaplanner compact
/aaplanner full
/aaplanner refresh
/aaplanner debug
/aaplanner prereqdb <tab> <AA name>
/aaplanner quit
```

### `/aaplanner`

Shows the PTAAPlanner window.

### `/aaplanner compact`

Switches directly to Compact Mode.

### `/aaplanner full`

Returns to the full planner interface.

### `/aaplanner refresh`

Refreshes the current character's AA catalog.

### `/aaplanner debug`

Prints diagnostic information and writes a priority snapshot to the PTAAPlanner debug log.

### `/aaplanner prereqdb <tab> <AA name>`

Support/debug command that prints the authoritative prerequisite lookup for an AA in a specific tab.

Example:

```text
/aaplanner prereqdb Class Combat Medic
```

### `/aaplanner quit`

Stops PTAAPlanner.

## Updating PTAAPlanner

PTAAPlanner is distributed as a Lua script.

To update:

1. Download the latest `aaplanner.lua` and `PTAAPrereqData.lua`
2. Replace both existing copies in:

```text
MacroQuest\lua\
```

3. Restart PTAAPlanner:

```text
/lua stop aaplanner
/lua run aaplanner
```

Your saved lists and configuration are stored separately and are not contained in `aaplanner.lua`.

## Upgrading from an Earlier Version

PTAAPlanner v1.0.0 requires its matching generated Project Triune data file. **Replace both files** when upgrading; an older data file may lack the prerequisite coverage or descriptions required by this version. Your saved lists and configuration remain in the MacroQuest config directory.

New options are off by default: **Skip unresolved AAs after retry** and **Automatically add missing prerequisites**. With automatic prerequisite adding off, add-time validation retains its previous behavior. Expandable descriptions and duplicate AA identity handling are available in the normal planner UI.

Earlier v0.2 releases changed how automatic AA purchasing works.

Previous versions used a Project Triune-compatible MQ2AASpend plugin to perform purchases.

Beginning with v0.2:

* AA purchasing is handled directly by `aaplanner.lua`
* MQ2AASpend is no longer required
* Dynamic MQ2AASpend banking is no longer used
* PTAAPlanner follows the displayed priority list directly
* Prerequisite structure is loaded from `PTAAPrereqData.lua`, generated from the Project Triune database
* Add-time validation rejects AAs whose unmet prerequisite chain is not already satisfied or queued earlier
* Optional prerequisite-aware skipping can temporarily bypass only AAs with confirmed unmet AA prerequisites
* Duplicate same-name AAs are preserved as distinct occurrences rather than collapsed by name
* Purchase selection and confirmation are verified by PTAAPlanner itself

Users may leave MQ2AASpend installed for other purposes, but PTAAPlanner does not require or manage it.

## Related Projects

### ProjectTriuneMQ2AASpend

Previous PTAAPlanner releases used the Project Triune compatibility build of MQ2AASpend.

The project remains available here:

https://github.com/thezerodivide/ProjectTriuneMQ2AASpend

### Upstream MQ2AASpend

Original MQ2AASpend project:

https://github.com/RedGuides/MQ2AASpend

### MacroQuest

https://github.com/macroquest/macroquest

Latest releases:

https://github.com/macroquest/macroquest/releases

## Credits

PTAAPlanner by **TheZeroDivide**.

Earlier versions of PTAAPlanner integrated with MQ2AASpend.

MQ2AASpend was originally created by **Sym** and is maintained through the RedGuides MacroQuest community.

Upstream MQ2AASpend:

https://github.com/RedGuides/MQ2AASpend

Project Triune MQ2AASpend compatibility modifications:

https://github.com/thezerodivide/ProjectTriuneMQ2AASpend

## License

PTAAPlanner is available under the [PTAAPlanner Noncommercial License](LICENSE.md). See the license for attribution and redistribution terms.

## Disclaimer

PTAAPlanner is an unofficial Project Triune utility.

It is not affiliated with or endorsed by:

* Project Triune
* MacroQuest
* RedGuides
* The original MQ2AASpend author

Use at your own risk.

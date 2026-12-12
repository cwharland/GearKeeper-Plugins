# GearKeeper 0.1.55

- Check inventory and Armoury Chest before moving gear, and prompt for a fresh Armoire or Glamour Dresser scan when needed.

- Start Storage batches directly from their action buttons. The progress window closes at completion and leaves the result in Storage.

- Use one shared withdrawal plan for all remaining leveling duties. Retrieve the dresser batch together and keep the carried gear that the plan depends on.

- Keep the best carried sets for priority jobs at major leveling breakpoints and at their current level from level 50 onward, even when weaker gear can meet the duty minimum.

- Restore individual outfit pieces through the Glamour Dresser retrieval buttons, with the same verification and retry used for standalone items.

- Verify dresser restore results against the actual slot and bags. Retry a declined restore once after confirming the dresser slot and bags are unchanged. Bulk retrieval reports items still declined and continues.

- Stop recommending optional storage swaps that can bring surplus gear straight back. Duty forecasts ask for the pieces needed to clear a gate and keep carried gear those plans rely on.

- Keep Glamour Dresser batches moving by leaving outfit pieces for the in-game Restore Item menu. Outfit pieces still appear in gear plans.

- Plan current and upcoming storage withdrawals across jobs together so shared gear can cover multiple jobs with one retrieval.

- Review and retrieve multiple Glamour Dresser pieces in one batch, with verified progress and Pause and Stop controls.

- Show Storage destinations as horizontal tabs that wrap at narrow window widths.

- Limit endgame spending recommendations to level 100 jobs while keeping future gearset projections visible.

- Prioritize owned main-role tomestone armor augmentations in Next actions and show the buy-and-augment path when i780 crafted gear ties the base piece.

- Use a dark dashboard with a left navigation rail, a wider content pane, and grouped settings.
- Review bulk gear moves and storage batches before starting. The review shows item counts and glamour prism costs, and a floating window shows verified progress with Pause and Stop.
- Label surplus gear with Market, Vendor, or Review where the inventory scan can identify an option.

- Give the Armor matrix a full-width grid with color-coded item levels. Narrow windows split armor and accessories, and detailed comparisons and vendor instructions open on demand.

- Prioritize Mnemonics purchases for your selected main role’s armor and accessories before spending on alts.

- Recalculate gear and recommendations after each simulated exchange. Set per-character reserves for Mnemonics, alliance raid coins, and Sacks of Nuts, and choose which augmentation currency to use first.
- Show exact Poetics options and the projected item level in blocked leveling gearsets.
- Compare saved, equipped, and best owned pieces in the gear library. Scan an opened retainer inventory to see last-seen compatible pieces.
- Use the compact armor grid and its selected-slot detail pane to compare upgrades.
- Review a manual vendor exchange, track the expected result, and verify the acquired gear with a fresh inventory scan.

- Find i770 upgrades from Heavyweight normal raid tokens and i780 armor drops from Windurst in **Next actions**. The spending plan tracks shared token quantities. Next actions also surfaces better owned gear for the active level-100 job.

- Preview several endgame exchanges against one budget in **Spending plan**, compare balances before and after, copy a shopping list, and inspect scanned currencies under **Resources**. The plan can use Heavy Holoblades, Savage books, or Sacks of Nuts when the relevant exchanges are unlocked.

- Add **Next actions** to Level 100 sets. See ranked weapon and armor upgrades, which jobs benefit, and which exchanges you can make with the current balances.

- Let Glamour Dresser auto-retrieve the minimum gear needed for the next route duty once carried gear clears the current gate. Later duties and partial upgrades remain manual.

- Send Glamour Dresser restores on the next game update and log the dresser and inventory state if the game rejects the request.

- Allow Glamour Dresser retrieval while the linked Store Glamours pane is visible. Active confirmation dialogs still pause retrieval.

- Fix Glamour Dresser retrieval being blocked by its item-name cache. Show which window or loading step is blocking retrieval and when planned gear needs a manual click.

- Show the same planned Armoire and Glamour Dresser gear in Overview and Storage. Retrieve an individual piece or the next verified item once its storage window is open.

- See which owned Bygone Brass armor and accessories can reach i790, with the required Twine or Glaze and alliance raid coin shortfalls. The armor matrix lists Healing and Fending first.

- See affordable i780 Mnemonics armor and accessory upgrades in the armor matrix. Slot details show which jobs benefit, the vendor, and the cost after reserving Mnemonics for the main-role weapon.

- Use three-part release versions, starting with the 0.1 series. Existing installs can update through the same feed.

- Include the last Armoire and Glamour Dresser scans in leveling forecasts during the session, and show retrievals when stored gear clears a duty gate. Refresh storage in-game to verify its contents.

- Add a shared armor matrix to **Level 100 sets**. Compare owned armor and accessories by gear family and slot, edit item-level targets, and open a cell to see per-job pieces and locations.

- Show weapon upgrade currencies in Have and Need columns with colored labels for shortfalls and covered costs.

- Click a weapon upgrade to see its vendor steps, balances, and missing materials in a popup. The per-job weapon table shows a short status for each option.

- Compare i780 weapon costs in a table and read the shared exchange steps once. Switch between crafted and Mnemonics routes without expanding each job.

- Prioritize the main role’s i790 weapon, reserve its Mnemonics and weapon token, and compare crafted and Mnemonics options for i780 weapon gaps.

- See owned HQ Courtly Lover weapon upgrades in **Level 100 sets**. GearKeeper shows the i780 result, Eirene’s exchange costs, and how much Mathematics you still need after counting Treno Rain in your inventory.

- Show weapons alongside shared armor in **Level 100 sets**. Choose your main role from a picker that lists its jobs. The main role’s weapon goal is complete once one unlocked job has an i790 weapon and the rest meet i780. Paladin shields target i780.

- Wait for the Glamour Dresser to finish refreshing before retrieving another piece. Stop automatic retrieval and show the reason in GearKeeper if the game rejects a restore.

- Limit automatic retrieval to the current item-level gate and pick the fewest stored pieces that clear it. Future gates stay in Overview, and partial upgrades remain manual.

- Keep Overview compact by moving earlier-duty retrievals into each job’s expandable details.

- Retrieve planned gear from **Storage → Glamour Dresser**, including individual outfit pieces. Use **Retrieve next** or enable automatic retrieval while the dresser is open.

- Build and publish the Dalamud feed automatically after merges to `main`.

- Include Glamour Dresser gear in dungeon projections, level-100 sets, and optional storage replacements. Show where each stored piece needs to be restored from.

- Highlight upgrade targets in a blocked dungeon’s gearset and show the projected item level after those upgrades.

- Score level-scaling gear such as Halone’s Earring at the checkpoint’s effective item level and display that value in loadout details.

- Group **Level 100 sets** by armor family. List shared armor and accessories once per family and show weapons and shields by job.

- Open the projected dungeon gearset from each blocking point in Overview. See item levels, equip levels, locations, and empty slots.

- Show locked and limited combat jobs in **Level 100 sets** with their status, and omit unnamed placeholder rows.

- Build the best owned level-100 loadout for every available combat job. Browse the full roster under **Level 100 sets**. Prefer the Armoire for eligible pieces reserved for level 100 and use the focus list for dungeon planning.

- Wait for the Glamour Dresser to refresh between deposits and report why a batch stops. Armoury Chest moves are blocked while the dresser is open.

- Store eligible surplus from bags in the Glamour Dresser from **Surplus → Glamour**. The button shows the prism cost.

- Show why each piece under **Surplus → Armoire** is blocked from automatic storage. Fully repaired gear above 100% condition can now qualify. Spiritbond shows a warning by default. Enable **Exclude items with spiritbond** to skip those pieces.

- Use **Store from bags** to deposit eligible, unmodified surplus gear while the in-game Armoire storage window is open.
- Browse Surplus under **Armoire**, **Glamour**, and **Other**. Use **Store from bags** directly from the Armoire group.

- Give Storage horizontal views, readable gear tables, and one selected-item detail pane. Narrow windows use a location picker.

- Storage now shows pending moves by location, with a separate list of verified surplus gear and an explicit Armoire retrieval queue.
- Make Overview easier to scan and add spacing to the priority-job picker. Level 100 jobs are disabled.
- Selecting or deselecting Scholar or Summoner does the same for the other job when both are available.
- Choose priority jobs per character in **Overview → Edit priority jobs**. The picker lists combat jobs by role with their current levels.
- Refresh the in-game UI with a dark blue palette, highlighted tabs, and a two-column job picker with aligned levels.
- Overview shows each priority job’s first AutoDuty item-level or weapon blocker, including known Armoire gear and pieces to retrieve along the way.
- Storage previews eligible Armoury gear for non-priority jobs. Duties without an item-level requirement no longer have an artificial per-slot floor.

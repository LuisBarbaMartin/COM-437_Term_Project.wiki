# Changelog

## Added

- Added SQLite-backed saving through `SaveManager`, replacing the earlier JSON-only save approach.
    - (previously used exclusively kotlin data files for this)
- Added tables for game state, guild members, recruits, inventory/equipped items, active quests, quest party members, and activity log entries.
- Added background quest completion with `QuestAlarmScheduler` and `QuestCompletionReceiver`.
- Added Android notification support for completed quests and recruitment events.
- Added notification tap behavior that opens the app to the Dashboard.
- Added Dashboard display for active quests in progress.
- Added a sidebar `Save Game` action with a confirmation toast.
- Added `EquipmentScreen` for equipping and unequipping guild member items.
- Added expanded guild member cards that show detailed stats and equipment management.
- Added shared `SelectableCard` and `toggledSelection(...)` helpers for reusable card selection behavior.
- Added shared `ActiveQuestList` component for displaying quest progress on multiple screens.
- Added app icon and updated image resources, including `.webp` item, zodiac, member, and start-screen assets.

## Changed

- Updated `MainActivity` to load saved SQLite data on startup and save current state on `onStop()`.
- Updated app launch behavior so notification launches can route directly to the Dashboard.
- Updated `GuildManagerApp` to handle screen navigation, save menu behavior, quest completion checks, and quest alarm scheduling.
- Updated quest flow so starting a quest saves immediately and schedules the next completion alarm.
- Updated quest completion flow so rewards, logs, notifications, and saves happen when quests finish.
- Updated `DashboardScreen` to show active quest progress in addition to guild summary stats and recent events.
- Updated `QuestsScreen` to reuse shared active quest UI instead of owning duplicate progress-card code.
- Updated `MembersScreen` so tapping a member expands/collapses that member's details.
- Updated `GuildMemberCard` so collapsed cards show portrait/name/title plus level, class, race, and power; expanded cards show full stats and equipment controls.
- Updated `InventoryItemCard` to use the reusable selectable card shell.
- Updated resources from PNG to WebP for many drawable assets.
- Updated adaptive launcher icon resources and added app icon assets.
# EverQuest Online Adventures Frontiers Emulator: Feature Status

This page provides an overview of the current functionality implemented in our EverQuest Online Adventures Frontiers emulator. This document is regularly updated to reflect ongoing development progress.

---

## Understanding Our Status Indicators

Here's a key to help you interpret the status of each feature:

| Indicator | Meaning                                  |
| :-------- | :--------------------------------------- |
| 🏆        | **Verified:** Confirmed working without problems. |
| ➕        | **Fully Implemented:** Implemented fully but awaiting testing for verification. |
| 🚧        | **Partially Implemented (Playable):** The feature has been partially implemented but may be unstable
or have issues. |
| 🚫        | **Partially Implemented (Broken):** The feature was implemented but does not work as expected or at all. |
| ⏳        | **In Progress:** Currently under active development. |
| ➖        | **Unimplemented:** Has not been implemented and planned for future development. |

---

## Core Client & Server Connectivity

| Feature                                                   | Status | Notes |
| :-------------------------------------------------------- | :----- | :---- |
| **Patch & Progress:** Retrieves latest update notes and transitions to server login. | ➕      | |
| **Account Creation:** Users can successfully create new accounts.     | ➕      | |
| **Login:** Existing accounts can log into the emulator.          | ➕      | |
| **"MoTD Note:** When the player progresses the the screen to "Play" they are greeted with the message of the day.          | ➕      | |
---

## Server & Character Management

| Feature                                           | Status | Notes |
| :------------------------------------------------ | :----- | :---- |
| **Server List Population:** Displays expected game servers.      | ➕      | |
| **Server Selection:** Ability to choose a desired server.      | ➕      | |
| **Transition to Character Selection:** Seamless transfer to the character screen. | ➕      | |
| **Character Listing:** Displays existing characters on the account. | ➕      | |
---

## Character Creation Functionality
This section details the current status of character creation for each race and its associated class combinations.

### Generic Character Creation Tasks
| Feature                                                         | Status | Notes |
| :-------------------------------------------------------------- | :----- | :---- |
| **Character Stat Assignment:** Stat Allocations that player chooses in new character creation persists once in game. | ➕      |       |
| **Character Name Duplication Prevention:** Throws an error message if player tries to use a name that's already taken. | ➕      |       |
| **Character Name Banned Words Prevention:** Name entry doesn't allow submission of names with banned words in it. | ➖      |       |
| **Character Name Random Generation:** Random Name Generation works | ➕      |       |
| **Character Feature Selection:** Player is able to select character features that persist once in game | ➕      |       |
---

This section details the current status of character creation for each race and its associated class combinations.

### Barbarian

| Class   | Status |
| :------ | :----- |
| Rogue   | ➕     |
| Shaman  | ➕      |
| Warrior | ➕      |

### Dark Elf

| Class       | Status |
| :---------- | :----- |
| Alchemist   | ➕      |
| Cleric      | ➕      |
| Enchanter   | ➕      |
| Magician    | ➕      |
| Necromancer | ➕      |
| Rogue       | ➕      |
| Shadowknight | ➕      |
| Warrior     | ➕      |
| Wizard      | ➕      |

### Dwarf

| Class   | Status |
| :------ | :----- |
| Cleric  | ➕      |
| Paladin | ➕      |
| Rogue   | ➕      |
| Warrior | ➕      |

### Elf

| Class     | Status |
| :-------- | :----- |
| Alchemist | ➕      |
| Bard      | ➕      |
| Cleric    | ➕      |
| Druid     | ➕      |
| Enchanter | ➕      |
| Magician  | ➕      |
| Paladin   | ➕      |
| Ranger    | ➕      |
| Rogue     | ➕      |
| Wizard    | ➕      |

### Erudite

| Class       | Status |
| :---------- | :----- |
| Alchemist   | ➕      |
| Cleric      | ➕      |
| Enchanter   | ➕      |
| Magician    | ➕      |
| Necromancer | ➕      |
| Paladin     | ➕      |
| Shadowknight | ➕      |
| Wizard      | ➕      |

### Gnome

| Class       | Status |
| :---------- | :----- |
| Alchemist   | ➕      |
| Cleric      | ➕      |
| Enchanter   | ➕      |
| Magician    | ➕      |
| Necromancer | ➕      |
| Rogue       | ➕      |
| Warrior     | ➕      |
| Wizard      | ➕      |

### Halfling

| Class   | Status |
| :------ | :----- |
| Cleric  | ➕      |
| Druid   | ➕      |
| Rogue   | ➕      |
| Warrior | ➕      |

### Human-Eastern

| Class       | Status |
| :---------- | :----- |
| Alchemist   | ➕      |
| Bard        | ➕      |
| Cleric      | ➕      |
| Enchanter   | ➕      |
| Magician    | ➕      |
| Necromancer | ➕      |
| Rogue       | ➕      |
| Shadowknight | ➕      |
| Warrior     | ➕      |
| Wizard      | ➕      |

### Human-Western

| Class   | Status |
| :------ | :----- |
| Alchemist | ➕      |
| Bard    | ➕      |
| Cleric  | ➕      |
| Druid   | ➕      |
| Enchanter | ➕      |
| Magician | ➕      |
| Monk    | ➕      |
| Paladin | ➕      |
| Ranger  | ➕      |
| Rogue   | ➕      |
| Warrior | ➕      |
| Wizard  | ➕      |

### Ogre

| Class       | Status |
| :---------- | :----- |
| Necromancer | ➕      |
| Shadowknight | ➕      |
| Shaman      | ➕      |
| Warrior     | ➕      |

### Troll

| Class       | Status |
| :---------- | :----- |
| Shadowknight | ➕      |
| Shaman      | ➕      |
| Warrior     | ➕      |

### Character Deletion Functionality
| Feature                                                         | Status | Notes |
| :-------------------------------------------------------------- | :----- | :---- |
| **Delete existing character:** Player is able to delete an existing character from their account.      | ➕      | |
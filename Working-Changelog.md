# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased](https://github.com/angarg12/nucleogenesis)

## [2.8.1](https://github.com/angarg12/nucleogenesis/commit/93915b115af88601eb6dd54f1d1978a97984699f) - 2018.02.11
- Mechanics are now unlocked at certain milestones.
- Replaced offline gains by faster ticks.
- Infusion is now passively applied.
- Automation dark upgrades.
- Activate/deactive all toggle in Redox/Reactions.
- Lifetime statistics tab.
- Toggle to hide lifetime statistics.
- Exotic matter increased.
- Element purchase bonus is now multiplicative.
- Dark matter production increased.
- Now savegame is exported to a file.
- Buy all upgrades function added.
- Many new isotopes added.

## [2.8.0](https://github.com/angarg12/nucleogenesis/commit/605d72b8ff31d118819d67126234719fcf53222e) - 2017.12.07
- Now prestige counts historic production instead of current count.
- Prestige cooldown removed.
- Hide and sorting of upgrades and exotic upgrades.
- Exotic and dark prestige formulas modified.
- Bugfix: Isotopes with very long half lives would not decay.
- Sidebar only shows resources from this run.
- Now fusion area can be adjusted.
- One extra matter slot.
- Added missing abundance for very rare elements.
- Now prestige shows breakdown of production by resource.
- Offline gains can be upgraded.
- New mechanic: electronegativity.

## [2.7.1](https://github.com/angarg12/nucleogenesis/commit/d5e87e66adeb283fb386050e5be69b73d8b01c62) - 2017.11.21
- Fixed bug where exotic upgrades weren't visible.
- The abundance of elements has been balanced for a number of early elements. Now it should be easier to purchase a number of elements.
- Now decay and isotopes happen even with low probability.
- Exotic power and dark power boosted x10.
- Exotic upgrades prices balanced.

## [2.7.0](https://github.com/angarg12/nucleogenesis/commit/23c59f6e8fc3b33f4adbd03a4b3f17d5a7fa9cb6) - 2017.11.06
- New mechanic: Fusion!
- Spend large quantities of energy and matter for a small chance to fuse two isotopes together and create new elements.
- Fusion is unlocked as a new mechanic.
- Generators power and prices balanced.
- Many more production upgrades.
- Now exotic prestige has a cooldown of 1 hour to avoid (or reduce) exploits.
- Exotic matter production dramatically decreased. Diminishing returns are much stronger.

## [2.6.1](https://github.com/angarg12/nucleogenesis/tree/a2cdef45cc7022e06ef75c6d826d568b6a849561) - 2017.10.08
- New mechanics-oriented exotic upgrades.
- These upgrades have synergies with resources properties, e.g. ions, molecules, etc.

## [2.6.0] - 2017.10.01
- Now elements work with slots.
- Instead of producing all elements at all times, players have a number of slots where they can select elements.
- Only selected elements will produce resources.
- Modified code to use swarmformat for numbers. Players can customize the formatting.
- Now players can spend multiple dark matter when buying new elements.
- Now all elements are unlocked. However, synthetic elements cannot be purchased, and can only be unlocked indirectly.

## [2.5.16] - 2017.09.23
- Global upgrades are hidden by default.
- Buy All upgrades button.
- Toggle to hide bought upgrades.
- Offline progression added. Caps at 1 hour.
- Periodic Table dark upgrade removed. Now the table appears automatically after generating dark matter.
- Overhaul of elements purchase. All elements cost a flat 1 dark matter, but have a chance to succeed. The chance increases by accumulating isotopes of the target element.

## [2.5.15](https://github.com/HeinousTugboat/nucleogenesis/releases/tag/2.5.15) - 2017.09.09
### Changed
- Changed prestige formula to a sigmoid

## [2.5.14](https://github.com/HeinousTugboat/nucleogenesis/releases/tag/2.5.14) - 2017.09.09
- New upgrades: Synergies. Get extra production for a tier based on the number of generators of another tier.
- Added more boosts upgrades.
## [2.5.13](https://github.com/HeinousTugboat/nucleogenesis/releases/tag/2.5.13) - 2017.09.05
- New upgrades: boosts. Get extra production for every x generators.
## [2.5.12](https://github.com/HeinousTugboat/nucleogenesis/releases/tag/2.5.12) - 2017.08.31
- Spontaneus Fission (SF) now works as a decay mode.
## [2.5.11](https://github.com/HeinousTugboat/nucleogenesis/releases/tag/2.5.11) - 2017.08.27
- Now reactions work with slows and bandwidth.
## [2.5.10](https://github.com/HeinousTugboat/nucleogenesis/releases/tag/2.5.10) - 2017.08.08
- Many more new achievements.
## [2.5.9]
- Added all 118 elements.
- Alpha decay removed.
- Now subatomic infusion is much weaker.
## [2.5.8]
- Now you can cycle how many generators you want to buy.
- Upgrades that you can't afford are greyed out.
## [2.5.7]
- Many more reactions.
## [2.5.6]
- In game encyclopedia removed. RIP.
- Fixed bug in isotopes proportion generation.
## [2.5.5]
- Subatomic boost now has diminishing returns.
- Redox/reactions are now disabled on prestige.
## [2.5.4]
- Fixed broken encyclopedia.
## [2.5.3]
- Subatomic boost included.
- Spend subatomic particles to boost your exotic production.
- Neutrons are now radioactive.
## [2.5.2]
- Binding energy removed.
## [2.5.1]
- Ions/redox reworked.
- Now each element only has one set of ions, instead of one for each isotope.
## [2.5.0]
- Dark matter implemented.
- Second tier prestige.
- Sacrifice all your exotic matter progress to obtain Dark matter.
- Dark matter provides a global bonus, and a new tier of upgrades.
## [2.4.9]
- Exotic upgrades added.
- Exotic upgrades are bought with exotic matter.
- Faster toast animation.
## [2.4.8]
- Code refactoring and testing.
- e+ added as misc resource.
## [2.4.7]
- Sidebar now has a scrollbar.
## [2.4.6]
- Multidecay is now displayed in the GUI.
## [2.4.5]
- Global upgrades text is now easier to read.
## [2.4.4]
- Resources are now sorted.
## [2.4.3]
- Now redox slots can be upgraded.
## [2.4.2]
- Now redox bandwidth can be upgraded.
## [2.4.1]
- Global upgrades implemented. These upgrades consume global resources.
- Some global updates can be bought repeatedly.
## [2.4.0]
- Now isotopes support multi-decay. An isotope can decay in more than one way with different probabilities.
## [2.3.1]
- The redox system now works with slots/bandwidth.
- Create and delete redox cards to create ions.
## [2.3.0]
- Ions revamped.
- The redox GUI and how they work internally has been reworked.
## [2.2.9]
- Achievements GUI reworked.
## [2.2.8]
- Now table uses elements cards.
## [2.2.7]
- Code refactoring.
- New tests.
- Added a README.
## [2.2.6]
- 13 new elements.
## [2.2.5]
- More code refactoring.
## [2.2.4]
- Code refactoring.
## [2.2.3]
- New logo!
- 10 new elements.
## [2.2.2]
- Exotic upgrades implemented.
- Buy upgrades with exotic matter.
- Exotic upgrades unlock more powerful regular upgrades.
## [2.2.1]
- All upgrades migrated to the new system.
## [2.2.0]
- Upgrade system revamped.
- Now upgrades are in a separate tab.
## [2.1.6]
- Massive code cleanup.
## [2.1.5]
- Exotic matter production formula is now log instead of sqrt.
## [2.1.4]
- HTML cleanup.
- Fixed bug in versionControl.
## [2.1.3]
- Exotic power balanced.
- Now the game does a versionControl to fix older saves and not break compatibility.
## [2.1.2]
- More test fixes.
## [2.1.1]
- Code cleanup and fixes.
## [2.1.0]
- Introduced exotic matter. 
- Reset your progress to obtain exotic matter.
- Use exotic matter to boost your production or buy new upgrades.
## [2.0.1]
- Fixed how numbers are displayed.
## [2.0.0]
- v2: Nucleogenesis.
- Version 2 is a complete rework of The Incremental Table of the Elements.

***
# Template Changelog Entry..
## [MM.mm.vv] - YYYY.MM.DD
### Added 
- ...for new features.

### Changed
- ...for changes in existing functionality.

### Deprecated 
- ...for soon-to-be removed features.

### Removed 
- ...for now removed features.

### Fixed 
- ...for any bug fixes.

### Security 
- ...in case of vulnerabilities.
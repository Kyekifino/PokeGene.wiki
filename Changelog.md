# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2018-11-01
### Added
- Pokemon now group by species, with randomly generated names.
- Multiple options for breeding now enabled. Single Species Breeding creates and mutates a clone of the parent, while Interspecies Breeding fuses two parents together, making a new species altogether.
- Single Species Breeding is now default option.
- Sorting options for Pokemon in the simulation.

### Fixed
- Fixed an error where an exception would be thrown if hovering over a Pokemon while the model is running.

## [1.0.0] - 2018-08-27
### Added
- Abstract Pokemon model.
- Genetic model to test fitness of Pokemon.
- Random mutation of Pokemon developed via the model.
- Tkinter GUI.
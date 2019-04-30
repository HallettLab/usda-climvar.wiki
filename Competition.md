# Notes on Competition data cleaning
*Started 2019-04-29 by CTW to help organize workflow for 1) organizing existing cleaning scripts and stating their purpose, and 2) reworking cleaning scripts using updated seeding key to move forward with analyses*

## Pertinent datasets:
* Specimen seeds and dry weights (for allometric seeding)
* Phytometer counts and biomass
* Background competitor density counts and biomass
* Seeding key
* Maybe: Post-germination competition stem counts from Dec 2016 (but stem counts overestimated [i.e. quality issues that can't be resolved with that dataset])

## Overview:
We counted all stems (number of individual plants) for phytometers and background stems for the entire competition plot (when sparse) or in a subsample (when dense). Biomass samples were clipped for phytometers and background. At least 20 specimens per competion experiment species were clipped, selecting a size gradient from small to large, in fall dry and wet plots, and seed count and dry mass recorded (seeds not developed on ESCA and TRHI to count, so no seed data for those species). Using the specimen dataset, project the relationship between individual biomass and fecundity per species in wet and dry. Using that relationship, estimate fecundity and biomass for background competitors at the competition plot level and fecundity (and biomass?) for phytometers (*? we know how many individuals were at phytometer positions*).  

Once compiled, questions to address:
* What is the pairwise competitive relationship between species? Both in ANPP and fecundity.
* Are some species relatively advantaged or disadvantaged in their competitive ability by background density? Both in ANPP and fecundity.
* Can functional traits explain any of the above relationships? (e.g. we selected species by their ordination in 2D trait space)

## Workflow for competition data cleaning:


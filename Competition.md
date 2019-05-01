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

* Considerations: Pct_green generally only for AVFA, sometimes VUMY. Noted by CTW to monitor phenology informally. Stalks generally only counted for AVFA (also counted informally by CTW, stalks = main stem + tillers), sometimes exists for LACA (stalks = count mainstem + branches). 2nd samples taken generally in May just for forbs to compare April weights vs May weights. # flowers recorded for all LACA phyto stems by LMH in April (a few TRHI and ESCA if had flowers, but not many did), #flowers/buds for ANPP plants noted by CTW informally while weighing (mostly LACA only, and May ESCA where available).*

### (1) Clean and prep ANPP (phytometers and background competitors):
*Notes: Pct green recorded for VUMY and AVFA (CTW clipped, recorded for informal phenology data); LACA flowers/buds--also broken stems (how to treat this?); AVFA stalks (tillers/culms). 

There are a good number of late-season samples for ESCA, TRHI, and LACA background competitors. Maybe worth creating a script to sensitivity check those?*


### (2) Clean and prep stems counts (phytometers and background competitors):
* Notes: Pct green recorded for VUMY and AVFA (CTW clipped, recorded for informal phenology data); LACA flowers -- for phytometers, dataset denotes whether flowers counted in whole plot or subsample (even if stems only counted in subsample)*


#### Stem count notes:
* Pct_green and Stalks columns only apply to AVFA (stalks = tillers)
* Flower count only for LACA *or* May ESCA samples (because some plants actually had flowers then, April was too early for ESCA flowering). LACA flowers not counted in field, only in lab during weighing

### (3) Derive allometric relationships:

### (4) Combine all:


## Questions/ideas from data cleaning:
* Number of LACA flowers and buds present noted during weighing (not intentionally measured, CTW noted more from curiosity re: phenology).. if we use flowers for anything, should # flowers and # buds be summed?
* Since flower info is available for LACA phytometers and background, could compare biomass projected fecundity (via allometric relationship) to count flowers/buds projected fecundity (via avg seed count per head? consider range of seeds per LACA head in specimen dataset)
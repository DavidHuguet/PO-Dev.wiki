# Campaign

## Ownership
###  Business domains
Campaign <BR>
### Owner
The owner of the data indicated in the general conditions of use is: Florent Marcoux [plasticorigins@surfrider.eu](mailto:plasticorigins@surfrider.eu)
### Steward
The client data steward is the project manager [plasticorigins@surfrider.eu](mailto:plasticorigins@surfrider.eu)<BR>
  
## Definition
A campaign is a tracking of a stretch (a bank) of river by a user with the objective of collecting data on the presence of stranded wastes on the monitored riverbank.<BR>
The reach is the path between the first and last trajectory point. <BR>
The bank is a side of the river: there is the right bank and the left bank. The direction is determined by the water flow. Back upstream and face downstream.<BR>
A campaign has a start and end date.<BR>
A waste (trash point) is characterized by its GPS position and its collection date. <BR>
There is no relationship between the campaign reach and the river segment.<BR>
The campaign.model table is empty and seems to serve no purpose.
## Acronyms-Synonyms-Abbreviations
tracking trace statement expedition

## Taxonomy
* Ai Driven / Manual (the categories will all persist)
* > Manual campaigns : manual reporting, the user enters the nature of the waste and the location is automatically added
* >> Old natures : 11    unknown, 12    agriculturalFoodWaste, 13    bottles, 14    industrials, 15    fishHunting, 16    foodPackage, 17    householdItems, 18    unknown10
* >> New natures : 19    Trash, 20    Bulky Trash, 21    Accumulation Zone
* >  automatic mode : AI Driven, using vidéo mode
* >> Old natures : 2    Insulating material, 5    Drum, 3    Bottle-shaped, 4    Can-shaped, 6    Other packaging, 7    Tire, 8    Fishing net / cord, 9    Easily namable, 10    Unclear, 1    Sheet / tarp / plastic bag / fragment
* Riverside : left, right
* Locomotion mode : kayak, walking, other
* Enabled / Disabled. The disabled campaigns are
* > with bad GPS traces (due to smartphones in eco mode) 
* > waste-free campaigns
* > with a single GPS address (considered as the user's home address)
* > test campaigns

## Sensitivity 
* Personal : Information that identifies a data subject, either directly or in combination with other data or information.
* The location of a user is subject to RGPD.
* The campaigns not located on a river are not displayed on the map because considered as made on personal addresses.They are nevertheless stored in base.
## History
* Early 21 : Création
* 2023-03 Points sur les GDRP par le DPO et des CGU
## Lineage
* Created : the campaign is saved locally in the phone and then saved centrally (Transfer action)
* Read : BI
* Update : BI (river associations, countries, ...)
* Delete : no deletion but a ghosting function (disabled) exists, makes it not usable by the mapping, cf Taxonomy
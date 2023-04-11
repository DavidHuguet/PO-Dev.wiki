# Campaign

## Ownership
###  Business domains
Campaign <BR>
### Owner
The owner of the data indicated in the general conditions of use is: Florent Marcoux [plasticorigins@surfrider.eu](mailto:plasticorigins@surfrider.eu)
### Steward
The client data steward is the project manager [plasticorigins@surfrider.eu](mailto:plasticorigins@surfrider.eu)<BR>
  
## Definition
A campaign is a tracking of a stretch (a bank) of river by a user with the objective of collecting data on the presence of stranded data on the monitored bank.<BR>
The reach is the path between the first and last trajectory point. <BR>
The bank is a side of the river: there is the right bank and the left bank. The direction is determined by the water flow. Back upstream and face downstream.<BR>
A campaign has a start and end date.<BR>
A waste (trash point) is characterized by its GPS position and its collection date. <BR>
There is no relationship between the campaign reach and the river segment.<BR>
The campaign.model table is empty and seems to serve no purpose.
## Acronyms-Synonyms-Abbreviations
tracking trace statement expedition

## Taxonomy
* Ai Driven
* > Manual campaigns: manual reporting, the user enters the location and the nature of the waste
* >> Old natures : 11    unknown, 12    agriculturalFoodWaste, 13    bottles, 14    industrials, 15    fishHunting, 16    foodPackage, 17    householdItems, 18    unknown10
* >> New natures : 19    Trash, 20    Bulky Trash, 21    Accumulation Zone

Campagnes automatiques : en utilisant l'intelligence artificielle, en filmant une vidéo
2    Insulating material
5    Drum
3    Bottle-shaped
4    Can-shaped
6    Other packaging
7    Tire
8    Fishing net / cord
9    Easily namable
10    Unclear
1    Sheet / tarp / plastic bag / fragment
* Riverside : left, right
Les catégories vont toutes persister.

La campagne peut-être réalisée avec différents modes de déplacement : kayac, manuel, autre

Disabled
Les téléphones en mode économie génèrent de mauvaises traces GPS
Les comapgnes sans déchets
Les campagnes avec une seule adresse GPS 

## Sensitivity
La localisation d'un utilisateur est soumise à RGPD.<BR>
Les campagnes non localisées sur une rivière ne sont pas affichées sur la carto car considérées comme faites sur des adresses personnelles. 
* Personal : Information that identifies a data subject, either directly or in combination with other data or information.
## History
Early 21 : Création
2023-03 Points sur les GDRP par le DPO et des CGU
## Lineage
Where the data is created, modified, used, deleted. Usefull to understand the data lifecycle and impact analysis.<BR> 
Steps :
* Created : la campagne est sauvegardée localement dans le téléphone puis sauvegardée en central (action Transférer)
* Read : BI
* Update : BI (associations à rivière, pays, ...)
* Delete : pas de suppression mais une fonction de fantomisation (disabled) existe, la rend non exploitable par la cartographie
<BR>
Ex : Created and Modified in AAA System, Accessed by BBB, Never Deleted 
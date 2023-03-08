# River

## Ownership
###  Business domains
Masterdata (référentiel) , BI <BR>
This data was retrieved from an OpenData database. 
<BR>
The name of the source database on which the copy was made is unknown.<BR>

### Owner
Charles Ollion Database manager (charles.ollion@gmail.com)

### Steward
Plastic Origin Product Owner
 
## Definition
DA "river" is a type 1 2 or 3 watercourse (river stream) in Europe.<BR>

The river is the subject of campaigns by users.<BR>

The type is referenced in the importance attribute of the referential.river table, according to the [Strahler](https://glossaire.eauetbiodiversite.fr/concept/rang-de-confluence-de-strahler) standard.<BR>

A river is composed of segments to calculate more localized indicators instead of calculating on a complete river.<BR>

Each segment is only of one type.<BR>

A segment is linked to a country, but is not linked to a state, county or municipality.<BR>

BI processing will look for rivers associated with a campaign.<BR>

It is at this level that the municipality data are linked in the bi.trash table.<BR>

The state, department and municipality information is only available for France.<BR>

The other countries were considered too complex and with little contribution: for Spain, Germany, Italy, Greece, Albania, United Kingdom ... it is considered non-blocking on the application.<BR>

This limits the search by location, and forces to use GPS coordinates. <BR>

A country is delimited by borders.<BR>

The notion of basin is present in the base but is not used.<BR>


## Acronyms-Synonyms-Abbreviations
River, stream, creek, brook<BR>

## Taxonomy
[Strahler](https://glossaire.eauetbiodiversite.fr/concept/rang-de-confluence-de-strahler) standard.

## Sensitivity
Public data

## History
Important events and facts that have changed the meaning or structure of the concept. A date accompanies each step.<BR>
Ex : 2018-01 Concept creation, 2019-05 Add fields (email, ...), 2021-09 GDRP Revue
## Lineage
Where the data is created, modified, used, deleted. Usefull to understand the data lifecycle and impact analysis.<BR> 
Steps :
* Created : creation of the data
* Read : usage of data without change
* Update : change the value of the data
* Delete : destruction of data
<BR>
Ex : Created and Modified in AAA System, Accessed by BBB, Never Deleted 
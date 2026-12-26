# Definition and Grammar:

Data will be entered into the data set through the use of CSV or ODS spreadsheets
The authoring sheets will be used to generate a set of canonical csvs.
Authoring sheets will be contained in the import/ directory
Canonical CSVs will be output into the data/csv/ directory.
JSON views will be output into the data/json/ directory.
Authoring sheets will contain only one record type.
ODS files may contain multiple Authoring Sheets.
authoring sheet will be named in the format ccgdata_<recordtype> with an optional group suffix afterwards. The group name is a convenience for the author and will not be used when creating canonical csvs. 

The valid recordtypes are:
- games
- sets 
- gameitems 
- artists 
- assets 
- itemlists 

If an ODS contains one sheet, it will be processed based on it's filename.
If an ODS contains multiple sheets, sheet names will be checked to see if they are valid names and processed accordingly. A sheet whose name is not a valid authoring sheet name is **ignored with a warning** -- it is not processed or published. Such lookup, scratch or validation sheets are a normal part of an authoring workbook; naming them with a `val_` prefix (for example `val_set_lookup`) is recommended so their purpose is obvious, but any non-valid name is ignored. Sheet names are matched strictly (exactly `ccgdata_<recordtype>` or `ccgdata_<recordtype>_<group>`, no path separators or URL-like content). An explicitly requested `--sheet` that is not a valid name is an error.

**Authoring sheet names are local to the workbook.** They are not required to match the name of the published data file, and a gameitem authoring sheet does not have to correspond 1:1 to a game: one sheet may hold items from several games, and several sheets may hold items from the same game. The build normally names a canonical CSV after the sheet (multi-sheet ODS) or the file stem (single-sheet ODS), but an authored alias in `tools/sheet_aliases.json` can map a sheet to a different canonical stem -- for example a sheet named for a set can publish as a game-named data file. An explicitly requested `--sheet` that is not a valid name is an error.

**Canonical data files are processed per game**, regardless of how the authoring sheets are arranged: CSV, JSON and any future formats are regrouped by `game_id` into one file per game (a sheet with several games is split; several sheets with the same game are merged). The canonical stem for a game is kept stable where a file already exists, may be authored in `game_stems` of `tools/sheet_aliases.json`, and otherwise defaults to `ccgdata_gameitems_<game_slug>`. Mapping several sheets into ONE canonical file via an identical alias is not implemented; the build reports it rather than overwriting. If the same item id appears in more than one sheet, the regroup step emits a warning and records the sheets in `audit-csv/gameitem_duplicate_ids.csv` (the first sheet in sorted order is kept so canonical ids stay unique); `validate_authoring.py` also reports it as a problem.

Example Authoring Sheet Names:

|Filename|Contents|
|--|--|
|ccgdata_games.csv|A CSV file containing rows that represent game records|
|ccgdata_gameitems_altered.ods|An ODS file containing one or more sheets with rows that represent gameitem records in the altered group.|


## Authoring Sheet Header Grammar

The first row of an authoring sheet is a header row.  The header name will indicate the expected value type of the column and will be used to group colums.
This first column in a spreadsheet will be the record id column and will hold a uuid.   Rows that do not have a uuid in the first column will be ignored

All headers should be processed as if they were lowercase. 

Headers beginning with val_ are validation columns for the convenience of the author.  These columns will be ignored during processessing. 

Headers containing one or more semicolons (;) will be combined into JSON columns in the resulting canonical csv.   The first part will be the name of the resulting column with the remaining parts used for nested key names in the resulting JSON. Valid values for the first part of a header name are set by record type.



Example:  In an authoring sheet that contains the following 4 column|row value pairs:
- attributes;item_dimensions;width_value#num	|	63
- attributes;item_dimensions;width_unit#str		|	"millimeter"
- attributes;item_dimensions;height_value#num	|	89
- attributes;item_dimensions;height_unit#str	|	"millimeter"
The resulting row in the canonical CSV will contain a column named "attributes" with the value "{"item_dimensions":{"height_unit":"millimeter","height_value":89,"width_unit":"millimeter","width_value":63}}"

JSON serialization shall be: compact, sort_keys=True, ensure_ascii=False


Headers will have a suffix beginning with a number sign (#). The valid suffixes and value types are as follows:


|Suffix|Value Type|
|--|--|
|#str|String|
|#num|Number (integer or float)|
|#bool|Boolean true/false|
|#uuid|A valid UUID|
|#[]|List. The suffix may contain an optional value inside the brackets.  If present, the value is used as the list separator. If no value is present the pipe character is used as the separator.  A declared separator may be escaped by doubling the declared separator.  Semicolons (;) and number signs (#) are invalid  as separators. Separators declare grouping and depth only.  They hold no inherent logical meaning.|
|#[][]|Nested list: one bracket pair per depth level, each declaring that level's separator. See "Nested lists" below.|


### Nested lists (#[][] and beyond)

Use one bracket pair per level of nesting, left to right, outermost first. Each pair contains the separator for that level. So #[|][^] means: | separates the outer list, and ^ separates inside each outer piece.

  Authoring header : attributes;requirements#[|][^]
  Authoring value  : Renown 6|Philodox^Ahroun^Ragabash
  Generated JSON   : ["Renown 6",["Philodox","Ahroun","Ragabash"]]

How to read it: split the cell on | first. That gives "Renown 6" and "Philodox|Ahroun|Ragabash". Then split on ^ inside each piece. The first piece has no
|, so it stays a plain value; the second becomes a nested list. An outer piece can therefore be a single value or a group of values -- both are normal, so consumers
should expect arrays whose elements are strings or arrays.

Rage uses this shape for requirements that are "(all of these) and (one of these)". The grammar does not say which group is which: the separators declare depth only, and
a game's rule for interpreting the groups belongs to that game, not to this document.

Rules:
- Every level must declare its separator. There are no defaults for this value type.
- A separator may not be used at another level, and may not be the beginning of another level's separator (#[&][&&] is ambiguous: is && the level-2 separator, or a & separator followed by data?).
- Double a separator to use it literally (^^, ||, &&&&).
- Semicolons (;), number signs (#), and square brackets ([ ]) may not be separators.
- More bracket pairs work the same way: split on level 1, then level 2 inside each piece, then level 3 inside each of those... An implementation may reject bracket pairs beyond the depths it supports with a clear error, but must never silently treat them as fewer levels.





Headers that do not contain a suffix will be assumed to be strings, but should throw a warning on processing. 

Strings are expected to contain literal quotes and non-ASCII characters. Assume all quotes are correct. 



When creating a JSON column, if a row is missing a value in a field, that value will be skipped in the JSON instead of entering an empty value. 


All record ids are uuids that are unique across all record types. New uuids are minted and checked by tools/new_ids.py  
Published IDs are permanent. If a record is identified to be invalid, the record will be retired and the uuid will not be reused. This will be indicated by extant=false in the record, with a corresponding reason recorded in notes.extant 

The dataset includes slugs that can be used to add human readability to pathnames or filenames. 
Acceptable characters for slugs are [a-z0-9-]+
Slugs are made available in the appropriate record-level canonical CSV and JSON. 
artist slugs must be unique across all artists
game slugs must be unique across all games
set slugs must be unique across all sets with the same game_id
gameitem slugs must be unique across all gameitems that have both the same game_id and the same set_id
If you wish to record multiple record levels in a pathname or filename, we recommend concatenating them with an underscore (_) to ensure overall uniqueness.


## gameitems 

All gameitem records will have the following required values in their canonical csv. Null values are not allowed.  Empty objects are allowed. 

The only valid first part for ; separated column names are:
- attributes
- metadata
- notes 
- assets 
Any other values are errors. 


- id 
	- an authored column containing a uuid used for identifying this record. 
- source 
	- an authored column containing a string indicating the level of trust that should be placed in the existence of this item and the data recorded for it. The accepted values from highest trust level to lowest are as follows
		- item-possession 
			- The data for this item comes from our possession of this item. 
		- direct-examination 
			- The data for this item was recorded by directly examining the item, but we do not possess the item. 
		- photograph
			- The data for this item comes from a photograph of the physical item. Art files of an item do not qualify at this level and should be recorded under first-party-document or third-party-document.
		- first-party-document 
			- The data for this item comes from a source officially related to the project.
		- third-party-document 
			- The data for this item comes from a source that is not officially related to the project. 
		- inference 
			- The data for this item is inferred from other available information. Items with this value can not have documented=true or imaged=true 
	- Blank values, or values not in this list are errors. 
- imaged 
	- an authored column containing a boolean indicating whether we have a sharable image of the item. Records can only have imaged=true if source value is first-party-document or higher
	- items where imaged=true are expected to have an obverse image identified in assets. Likewise an obverse image in assets implies imaged=true. Either mismatch should produce a warning. 
- documented 
	- an authored column containing a boolean indicating whether or not we have finished documenting the physical attributes of the item. Records can only have documented=true if source value is third-party-document or higher 
- extant 
	- an authored column containing a boolean indicating whether or not this item is considered a valid record or has been deleted.  All records with extant=false will have a reason listed in notes.extant
- game_id 
	- an authored column containing a the foreign key UUID of the items's associated game 
- set_id 
	- an authored column containing a the foreign key UUID of the items's associated set  
- functional_name 
	- an authored column containing a string used to indicate which items associated to the same game have identical game functions
- item_name 
	- an authored column containing a string value naming the item.  This value is unique for the items's associated game_id + set_id combination. 
- assets 
	- a derived column containing a JSON dictionary of assets relating to this item. 
	- Asset names will be named with the prefix in the format of "uuid_code" with the uuid matching the smallest scope record id.   For example, an image of the game item will use the gameitem id, but an image of a shared back for the item will use the game id. 
	- The code will indicate the asset type. 
	- Acceptable characters for codes are [a-z0-9-]+ 
	- Defined codes are:
		- obv = obverse image 
		- rev = reverse image. This code is used for unique reverse images scoped to the item itself.  reverse images that are shared across multiple game items in a game are defined as shared back and use sb-name style codes 
		- sb-<label> = shared back.   This code is used for reverse images that are shared across multiple game items. Items using shared backs will have a value in attributes.shared_back which is used in the asset code prefixed by sb-  For example, Rage cards with the attributes.shared_back value of "sept" will use the shared back code "sb-sept" 
		- sb-default is the default label for a game with a single shared back, but may also be used in games with multiple shared backs. 
	- Additional characters in the asset name are allowed when separated from the prefix with an underscore (_) to provide human readability or other value.
	- Where available, assets will include one or more URLs to the asset.  Asset URL keys will begin with the asset key and end with '_url'.  Assets with multiple versions will include an indicator in the key to disambiguate them.   Examples of possible asset url keys are 'obverse_web_url' which will indicate a web quality obverse image of the item, and 'obverse_full_url' to indicate a full resolution obverse image of the item. 
- attributes 
	- a derived column containing a JSON dictionary of the physical attributes of the item.  Attribute values should only change upon the discovery of an entry error.  If a value is expected to change over time, it should be in the metadata column. Errors present in the original item should be preserved in attributes, with any desired corrections recorded in metadata. 
	- attributes.shared_back is a required value for items that share the same reverse image as other items with the same game_id. This is very common.  
		- All items using the same reverse image will have the same value in attributes.shared_back  
		- Acceptable characters are [a-z0-9-]+ 
		- Values that occur only once within a game_id are unexpected and should throw a warning. 
	- attributes.is_double_sided is a boolean true/false value that indicates the item has a unique reverse image. If this value is true, then the record must not have a value set in attributes.shared_back
- metadata 
	- a derived column containing a JSON dictionary of information relating to the game item, that is not rooted in the physical attributes of the item. Metadata values may change or become stale naturally as a game evolves. Examples of metadata include errata, game rulings and disambiguators to distinguish unique items with the same printed name.
- notes
	- a derived column containing a JSON dictionary of notes, references, and details of the other data in this record.  When a key is used for notes about a specific value, the key name should match that value name. Other values for keys, and nested keys are allowed. 


## external_ids 

These records are a crosswalk between ccgdata record ids and the identifiers used by remote databases (stores, collection trackers, card databases). They are a public dataset product for consumers who want to join ccgdata data to existing tools. A namespace names a REMOTE DATABASE; it is not asset provenance or contributor identity, which stay private.

The only valid first part for ; separated column names is:
- notes 
Any other value is an error. 

- id 
	- an authored column containing a uuid used for identifying this crosswalk row. Minted with tools/new_ids.py so it cannot collide with any other id in the project. 
- record_type 
	- the kind of ccgdata record being mapped: game, set, gameitem, artist or asset. 
- record_id 
	- the uuid of that ccgdata record. 
- namespace 
	- an authored short name for the remote database, documented in schema/external_sources.json. 
- external_type 
	- the kind of entity in the remote database (for example game, set, card, product). 
- external_id 
	- the identifier used by the remote database. Stored as a string: remote ids need not be uuids. 
- basis 
	- how the match was established (for example name+set, authored-set-name, slug-match, manual, identity). This is a claim about the match, not an evidence grade for the item's existence. 
- status 
	- confirmed, proposed or excluded. Consumers should filter on this. 
- url 
	- an optional link to the remote record. May be blank. 
- notes 
	- a derived column containing a JSON dictionary of notes and references about this mapping. 

The natural key is (namespace, external_type, external_id, record_type, record_id); it must be unique. One ccgdata record may map to several external ids, and one external id may map to several ccgdata records, but each such pair appears once. Only confirmed matches should be published by default. Adding a new remote database means adding rows here, not changing the identity of any ccgdata record.






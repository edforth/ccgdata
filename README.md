# Purpose
The goal of the CCGData project is to provide a public data set concerning card and game details for dead collectible card games and trading card games to support software development, discussion, and interest regarding these games.

# Scope
This project is focused on documenting dead CCGs.  

A game is considered a "CCG" for this project if players are expected to assemble their own beginning game items out of their own collections before beginning a game.  "Deck Building" games such as Dominion, or Ascension that include all components for all players and expect the players to assemble their decks out of this shared pool during the course of the game are out of scope for this project. "LCGs" like Doomtown: Reloaded or Android: Netrunner that are sold as full sets, but still require expect players to assemble their own sets of beginning components are in scope for this project.

A game does not need to be limited to cards, such as Dice Masters, nor does it need to use cards at all, such as Dragon Dice, to be in scope for this project. 

A CCG is considered "dead" when it has been cancelled by it's designers and is not expected to receive new additions.  We may choose to include a game that is later revived, such as Overpower, but we do notintend to cover the new publisher's additions.  This choice is due to the additional resources needed to provide ongoing coverage to a "live" game.

# Sources
Any item data used in the CCGData project must be from an appropriate source.

The ranking of sources from most preferred to least preferred is
* item-possession: A physical copy of an actual game item in the possession of a trusted CCGData Project contributor
* direct-examination: A physical copy of an actual game item that was examined by a trusted CCGData Project contributor, but is no longer in our possession for reexamination.
* photograph: A photograph of a physical game item
* first-party-document: An official document from the publisher of the game
* third-party-document: A document from a trusted third party source
* inference: An assumption of the existence of an item from other recorded data. 

# Style Guide
Our goal is to accurately document CCGs as they were designed and released. Whereever possible, the style and errors present in a release item should be preserved.  If their is a need to include corrections or errata, they should be included in addition to the original, published form. 

# Data
All items in the dataset shall have at least the following values.  Other values may be required, see docs/authoring-sheet-grammar.md for the full list.

- id - a unique uuid across all items from all games
- game_id - a uuid identifying the game this object is from.  All values in this field should be unique to the game they represent.
- set_id - a uuid identifying a set of cards this object is from. 
- name - the name of an item is tracked in three values
  - attributes.name_printed - a string recording the actual name printed on the item, whether or not is is the name the game itself uses to refer to the card
  - functional_name - a string naming the item.  This value should represent a functionally unique game item. Items that are re-released, or are released in multiple variants that are fully indistinguishable by the game rules will share this value. Items in the same game that share the same name_printed value, but are disntiguishable by the game rules must have different values here. Typically built from the concatenation of name_printed and the functional_disambiguator attribute, however may be overridden.
    - metadata.functional_disambiguator - this is a string that distinguishes functionally different items with the same printed name. Criteria for choosing this value are (in order):
        - The value should be clear enough so that a person in posession of the item can identify the item knowing only the game line, set, printed name and this value. Descriptions of the unique function of the item are ideal.
            - For example, Rage has four functionally different cards that share a printed name of "Gauntlet Flux". These cards differ in their text by how much they effect a "Gauntlet" property of other cards. We are using the modification value as the functional_disambiguator ("-2", "-1", "+1", "+2"). A user possessing only one of these four cards would still be able to identify it based on the disambiguator value.
        - If there is an existing disambiguator in common use among the game's community already, we should adopt it, as long as it meets the above requirements
        - Shorter values are preferred over longer values when the above requirements are met as this value will be used in the creation of other values
  - item_name - a string uniquely identifying the item, taking into account any necessary functional disambiguation along with any non-functional variance. All items within a game and set must have a different value here. Typically built from the concatenation of functional_name value and the variant_disambiguator attribute but may be overridden. 
    - metadata.variant_disambiguator: this is a string that distinguishes physically distinct items from the same game and set with the same printed name. Both intentional (premium printings, etc.) and unintentional (misprints, etc.) variances are covered by this value. Criteria for choosing this value are (in order):
        - The value should be clear enough so that a person in posession of the item can identify the item knowing only the game line, set, printed name, functional disambiguator, and this value. Variants must have some difference in the physical aspects of the item, so the variant disambiguator should always reference a physical property of the card.
        - Unfortunately, there are some situations where the variance can only be detected by comparing two variants of the same item to each other. In these cases, it is acceptable to use a relative descriptor as the disambiguation value, but objective properties are preferred. For example, if the variance is due to a background color, naming the hue is preferred (blue, green, etc). If this is not possible, "lighter" vs "darker" may be used
        - If the only variances for the item are already captured in other attributes, e.g. "language" or "finish", use the minimum combination of these attributes necessary to identify the variances.
        - If there is an existing disambiguator in common use among the game's community already, we should adopt it, as long as it meets the above requirements
        - Shorter values are preferred over longer values when the above requirements are met as this value will be used in the creation of other values
- source - a string indicating the source of the data for this item.   Acceptable values, in decending order of preference are as follows:
  - item-possession - we have confirmed the existence of this item through physical possession of the item.
  - direct-examination - we have directly examined this game item, but we no longer have physical possession of it. 
  - photograph - we have confirmed the existence of this item from a photograph or scan of the item.  This image must be of the physical item. An art file, even if official, does not qualify.
  - first-party-document - we have identified the existance of this item from an official document from the publisher or creator of this game. The document used should be included in the notes.source field.
  - third-party-document - we have identified the existance of this item from a trusted third party source. The document and source should be included in the notes.source field.
  - inference - we have inferred the existance of this item from trusted documents, or other cards in the set.   For example, we have sourced 5 of 6 starter decks from Altered - Beyond the Gates.  Each of the five starter decks we sourced have a "New Player? Protect Your Collection" card that is themed to the starter deck's faction. We feel comfortable inferring that the sixth starter deck has a matching card for it's faction. A counterexample is the Trophy cards for L.O.L. Surprise Dance Off!. The Booster Pack states that there are 50 versions.   While we have not sourced all of them and are using placeholder names for the unsourced version, this is not an inference, but is a first-party-document source.  Inference is the lowest quality sourcing method and should be used very sparingly.  
- assets - a JSON dictionary of assets relating to the item and links to access them
- attributes - a JSON object describing all relevant attributes of the game item.

# Supported Data Formats
Canonical CSVs in data/csv/, JSON views in data/json/
gameitem JSON is available on a per-game level and combined ccgdata_gameitems.json (array) and ccgdata_gameitems.jsonl (newline-delimited) are also provided.

Generated from authoring sheets in import/. See docs/authoring-sheet-grammar.md.

Our desire is to provide a robust set of data formats to support other projects.  If you have a project that would benefit from different data formats, please reach out or create an issue. 

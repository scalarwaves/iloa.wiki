## Encyclopedia of Life

From [eol.org](http://eol.org/about):

Our knowledge of the many life-forms on Earth - of animals, plants, fungi, protists and bacteria - is scattered around the world in books, journals, databases, websites, specimen collections, and in the minds of people everywhere. Imagine what it would mean if this information could be gathered together and made available to everyone – anywhere – at a moment’s notice.

**This dream is becoming a reality through the Encyclopedia of Life.**

### EOL in iloa

Learning to use EOL with iloa takes a little work, their [API docs](http://eol.org/api) should help. Most commands take some kind of data identifier with a numeric value. Output is currently quite verbose, but informative.

iloa command: eol

EOL Subcommands:

- **collect** returns all metadata about a particular collection and the items it contains indexed by EOL
- **entry** gives access to a single hierarchy indexed by EOL and its internal relationships
- **hier** given a hierarchy identifier, this method returns metadata about the hierarchy and lists the root taxa
- **info** ping service status and lists the identifiers for all hierarchies supplied by content partners
- **meta** returns all metadata about a particular data object (text, image or video) indexed by EOL
- **page** takes an EOL page identifier and returns the scientific name for that page, and optionally returns information about common names, media (text, images and videos), and references to the hierarchies which recognize the taxon described on the page
- **sbp** get the EOL page IDs given a provider's hierarchy_id and the provider's own unique identifier

Not implemented:

- **hierarchy_entries_descendants** Couldn't find any IDs that gave descendant data

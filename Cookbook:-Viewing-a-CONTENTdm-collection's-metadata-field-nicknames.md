CONTENTdm nicknames (or 'nicks') are the internal names that it assigns to metadata fields. Nicknames are used in several places in MIK, such as described in K issues #167 and #225, and in the [NormalizeDate](https://github.com/MarcusBarnes/mik/wiki/Metadata-manipulator:-NormalizeDate) metadata manipulator.

The [CONTENTdm Collection Inspector](https://github.com/mjordan/cdminspect) provides a way to view a collection's nicknames. For example, to get a list of the field nicknames for the collection with the alias 'vanpunk', run this command:

`php cdminspect --inspect=nicknames --alias=vanpunk`

This command will produce a list of fields and their nicknames:

```
Field nicknames for Vancouver Punk Rock Collection

Field label => field nickname
=============================
Title => title
Bands => bands
Poster Artist => poster
Description => descri
Date => date
Display date => displa
Type => type
Format => format
Identifier => identi
Producer or Presenter => produc
Language => langua
Venue => venue
Dimensions (inches) => dimens
Poster text => postea
Rights => rights
Cover Artist => cover
Publisher => publis
Editor => editor
Author => author
Subjects => subjec
Place => place
Full text => full
Archival file => fullrs
OCLC number => dmoclcno
Date created => dmcreated
Date modified => dmmodified
CONTENTdm number => dmrecord
CONTENTdm file name => find
```
The human-readable metadata field label is on the left, and the field's nickname is on the right.
# CSV2CMI

## About

CSV2CMI is a little program to transform a table of letters (given as .csv) into the [CMI format](https://github.com/TEI-Correspondence-SIG/CMIF).
The CMI format is the underlying data format for the web service *[correspSearch](https://correspsearch.net)* which facilitates searching across diverse distributed letter repositories.

## Usage

You have to name your columns as follows:

* name of the sender: "sender"
* name of the addressee: "addressee"
* IDs of the named persons/organisations: "senderID" and "addresseeID"
* the date, when the letter has been sent: "senderDate"

You may provide places as additional information:

* where a letter has been sent: "senderPlace" (with the appropriate "senderPlaceID" as proper [GeoNames URL](http://www.geonames.org/))
* where a letter has been received: "addresseePlace" (with the appropriate "addresseePlaceID" as proper [GeoNames URL](http://www.geonames.org/))

Furthermore you can specify

* the date, when the letter has been received: "addresseeDate"
* a `note` about the letter: "note"
* literary dates like *by the end of the last winter*: "senderDateText" or "addresseeDateText"

If your letters are printed across different editions, add an "edition" column and put in there the bibliographic records. Numbering of letters should be stated in a additional column named "key". Alternatively you may enter in this column a link to the edited letter on the web.
If a date is put within brackets it sets `@cert` to `"medium"`, for `<persName>`, `<orgName>`, and `<placeName>`  alike `@evidence` is set. CSV2CMI also supports [Extended Date/Time Format](https://www.loc.gov/standards/datetime/edtf.html) *Level 0 Features*, i.e. in addition to specific dates you may specify an interval like *1884-08-11/1886*.
Some *Level 1 Features* and *Level 2 Features* are supported, too: *Extended Interval* and *Sets* , i.e. dates like *../1985-04-12* or *[1967-11,1969-10,1970-01..1973-05]* may be entered.
Interval dates are converted to their respective `@from` and `@to` attributes, the outermost dates of sets are stored in `@notBefore` and `@notAfter`.

## Authority control

For sender and addressee IDs from following authority files are currently supported:

* [Integrated Authority File](http://www.dnb.de/gnd) (GND)
* [U.S. Library of Congress](https://authorities.loc.gov/)
* [Virtual International Authority File](https://www.viaf.org/)

> [!IMPORTANT]
> Use the full URL to the dataset! So instead of just `303480271` use `https://viaf.org/viaf/303480271`. If just an ID is entered, CSV2CMI defaults to use (and check against) the GND. 

> [!TIP]
> It is recommended not to use VIAF IDs, as they are not stable.

## Misc

The resulting file is a minified XML file; Metadata can be given in the configuaration file `csv2cmi.ini`.

> [!NOTE]
> Windows Users: Excel-CSV will not work by default, use commas as separators.  

> [!CAUTION]
> Check, that your table is using UTF8-encoding!

## Options

By default only edited letters (i.e. letters with a given edition) are transferred to CMI output. If you want to convert your complete catalogue, use the `-a` option.  
If the given notes shall be transferred to CMI output this can be achieved with the `-n` option.  
`--line-numbers` will add a `@n` to `<correspDesc>` containing the corresponding line number in the table. This is especially useful to keep track while editing the TEI file manually.  
The `--verbose` mode (option `-v`) gives more information during the conversion.  

## Configuration

An INI file (`csv2cmi.ini`) stores project-specific metadata such as the name and email address of the editor.
It uses the specification [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322.html) for the declaration of the editor.

## System requirements

CSV2CMI should run out of the box on every system. If it doesn't, make sure Python3 is installed.

## License

This software is available under [The MIT License (MIT)](https://opensource.org/licenses/MIT).

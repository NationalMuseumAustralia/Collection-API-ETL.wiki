The API is populated with data drawn from several XML files, exported from EMu and from Piction.

There is a script `/usr/local/NMA-API-ETL/generate-schema-docs.sh` which processes these input files to generate a set of documentation from them.

For each data file, the script uses the `Trang` schema processor to generate an XML Schema document that describes that file, and uses the `xsdvi` tool to generate an interactive diagram of that schema (in SVG format). 

The script analyses each of the data files, and selects a sample record which contains a maximal variety of data within it.

These output files (XSD schema files, SVG diagrams, and XML sample records) are then zipped and stored in the home folder of the logged in user, as `schema-doc.zip`. The documentation is attached to this page.

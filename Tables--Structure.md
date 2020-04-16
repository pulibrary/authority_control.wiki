### 1.lccn_to_uri
###  Library of Congress Control number (a translation table from the id in the marc_record to the id on [http://id.loc.gov/](http://id.loc.gov/))
* columns: lccn: the authority id.
* uri: the linked data endpoint for the authority record.
### 2.lcgft_heading_strings
### Library of Congress Genre form terms (lcgft only has subfield $a)
* uri: the linked data endpoint for the authority record.
* heading_string: it is the exact string of the heading.        
### 3.lcgft_headings
### Library of Congress Genre form terms Authorized Heading
* heading (the normalized form of the heading)
* lccn:                
### 4.lcgft_variants
### Library of Congress Genre Form terms Variant Headings   
* heading (the normalized form of the heading)
* lccn:               
### 5.lcsh_headings
### Library of Congress Subject Headings Authorized Headings
* heading (the normalized form of the heading)
* lccn:                
### 6.lcsh_variants
### Library of Congress Subject Headings Variant Headings
* heading (the normalized form of the heading)
* lccn:                
### 7.naf_headings
### Library of Congress Name authority File Authorized Headings
* heading (the normalized form of the heading)
* lccn:                  
### 8.naf_variants
### Library of Congress Name authority File Variant Headings
* heading (the normalized form of the heading)
* lccn:
### 9.lccn_to_marc
### Library of Congress Control Number to MARC form of Heading
* lccn
* tag
* indicators
* subfields
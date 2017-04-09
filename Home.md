SELTR is a small utility meant as a companion to the MULTIMON/[MULTIMON-NG](https://github.com/EliasOenal/multimon-ng) decoders taking care of translating selcals into human readable strings using lookup tables.

**Prerequisites**  
Application is written in Perl, which is normally included as a standard in Linux distributions.
In addition, DBI::CSV modules will be needed: they can normally be downloaded from your distribution package manager or from CPAN.

Lookup tables must be built according to the following format: semicolumn separated fields, ID/unit pairs.
First row must contain headers.
_ID;UNIT;_  
_010E1;AGRIGENTO COM.PROV.;_  
_020E1;ALESSANDRIA COM.PROV.;_  


**Usage examples**  
Feeding from GQRX UDP stream:  
> nc -l -u -p 7355 | sox -t raw -esigned-integer -b 16 -r 48000 - -esigned-integer -b 16 -r 22050 -t raw - | ./multimon-ng/build/multimon-ng -t raw -a CCIR - | ./seltr/seltr.pl CCIR 5 /home/johndoe/seltr/database it_vf  


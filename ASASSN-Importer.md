# ASASSN Importer

## Importing the ASASSN SN List

![][20150421114522]

[20150421114522]: https://www.dropbox.com/s/cttkjiwbpk7gysj/Screenshot%202015-04-21%2011.45.20.PNG?raw=1 "dropbox screengrab" width=400px

The ASASSN SN list is parsed from the plain text file found linked of their main [ASAS-SN Supernovae page](http://www.astronomy.ohio-state.edu/~assassin/sn_list.html "ASAS-SN Supernovae"). All objects from this list are added straight into the marshall inbox

## Importing the ASASSN Transients List

![][20150421115113]

[20150421115113]: https://www.dropbox.com/s/n8wtr81xxqvabj0/Screenshot%202015-04-21%2011.51.13.PNG?raw=1 "dropbox screengrab" width=400px

The [ASASSN Transients List](http://www.astronomy.ohio-state.edu/~assassin/transients.html "ASAS-SN Transients") is imported in 2 stages. The first stage is to add any object that has been flagged as a supernova candidate in the comment column directly into the marshall inbox. The second stage is to cross-match the remaining objects in the list (CV, AGN candidates etc) with the objects already in the marshall. If a match is found, the ASASSN object is added as an AKA under the match marshall object.

## ASASSN Comment Importer

![][20150421125329]

[20150421125329]: https://www.dropbox.com/s/uyvszp0eclbnukh/Screenshot%202015-04-21%2012.53.28.PNG?raw=1 "dropbox screengrab" width=400px

Comments from the [ASASSN Transients page]([ASASSN Transients List](http://www.astronomy.ohio-state.edu/~assassin/transients.html "ASAS-SN Transients") are imported into the marshall with the author assigned as "_ASASSN Pages_".
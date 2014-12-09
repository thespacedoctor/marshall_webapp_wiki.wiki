# Providing Transient Data for PESSTO.

Currently the PESSTO Marshall routinely scans and parses the following sources automatically:

* The ATel (Parsing HTML)
* Catalina Sky Survey - CSS, MLS & SSS (Parses HTML & Javascript)
* PS1 (CSV files)
* LSQ (CSV files)
* OGLE (HTML)
* Skymapper (CSV)

The **PESSTO Marshall is built off the back of a MySQL database** and in general we’ve found that **working as close to the MySQL domain space makes for simpler and more sustainable data flow** between the Marshall and any feeder source. That said, in order of preference, we can ingest transient data in the following formats:

* Tables from a MySQL DB dump.
* CSV files - using `|` as the delimiter preferably
* HTML
* Plain XML
* VOEvents

Generally the schema of MySQL tables and CSV files can be added to without breaking the Marshall import code, but **even small changes to any kind of markup language (HTML, XML, VOEvents …) schema can give us headaches**. Also with markup languages we’ve found that each single transient event has a few pages associated with it, so we end up parsing thousands of pages every hour just to keep on top of the data stream - that’s a lot of wget and CPU!

LSQ is an example of a robust data stream - it consists of just 2 CSV files updated regularly and served from permanent URLS[^passwords]

1. [The LSQ candidates](http://portal.nersc.gov/project/lssn/test/ryan/adb/pessto/candidates.csv) which we parse and scan for new discoveries.
2. [The LSQ observations](http://portal.nersc.gov/project/lssn/test/ryan/adb/pessto/candidates_obs.csv) which we parse for new observations of previously discovered transient candidates.

The reason for the 2 CSV files is because each candidate has 2 flavours of data associated with it - **overview** and **temporal**. The *overview data* includes all **contextual data and metadata** that does not change very often. For example the first LSQ CSV file includes:

* candidateID
* RA
* DEC
* mag
* discDate
* discMag
* suggestedType
* catalogType
* hostZ
* lastNonDetection
* tripletImageURL
* historyURL
* status
* numPhoto
* numSpectra
* specType
* discPhase
* minObsDate
* Z
* subtractedLightcurveURL
* isFollowed

The *temporal data* is collected with each subsequent observation of candidates found in the first CSV file. The second LSQ CSV file includes:

* candidateID
* observationJD
* RA
* DEC
* mag
* magErr
* tripletImageURL
* obsDate
* fieldID
* num3sigpix7
* num2sigpix7
* a
* b
* symmetry
* fwhm
* chipName

These CSV files **contain only data from the past 4 weeks** of LSQ observations -  this way the CSV files don't get to large and they are wicker to parse.

Please note that by no means do you have to copy what LSQ have given us - many of the columns will be unique to the LSQ survey and their setup. As a general rule w’eve found that it's best that you just give us ALL the information you have that you think is relevant. It's easier for us to disregard information than to keep coming back to you and asking for extra columns to be added to the data you give us. 

[^passwords]: Email Dave Young if you need credentials

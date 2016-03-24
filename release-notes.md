## March 24, 2016, v2.6

## PESSTO Marshall Engine  
  
**new feature**:  added gaia transients importer  
  
The Gaia transients list is now imported from [here](http://gsaweb.ast.cam.ac.  uk/alerts/alertsindex "Gaia Alerts Index"). As these transients do not have   image stamps, where possible, a PS1 grey-scale stamp is provided with a target   indicator added at the location of the transient.  
  
![][20160324151416]  
  
[20160324151416]: https://i.imgur.com/IqxNS4H.png  
  
**new feature**: PS1 location maps added in host info block  
  
![][20160324145649]  
  
[20160324145649]: https://i.imgur.com/Axms3pR.png  
  
In most casing the PS1 location map will replace the SDSS and OGLE color maps.   However, now if you click on the location map the modal that appears will   reveal all map available for the transient.  
  
![][20160324150838]  
  
[20160324150838]: https://i.imgur.com/LYY1v84.png
  
  
  
  
__new feature:__ added TNS import/export to the marshall  
  
![][20160324150558]  
  
[20160324150558]: https://i.imgur.com/YklOqxz.png  
  
Transients are automatically imported from the TNS and SN/AT names are   assigned as the master designation for matched objects in the marshall. **All**   PS1 targets entering the marshall get pushed to the TNS for AT names and LSQ   targets added to the classification queue also get AT names.  
  
__new feature:__ added DES bright transient importer  
  
The DES bright transient list is now import automatically into the marshall   from [here](https://portal.nersc.gov/des-sn/transients/ "DES-SN | transients").  
  
![][20160324150340]  
  
[20160324150340]: https://i.imgur.com/MQOoatl.png  
  
__new feature:__ added a members list link to topnav bar.  
  
Click on the link to get an up-to-date list of PESSTO members.  
  
![][20160324151013]  
  
[20160324151013]: https://i.imgur.com/dws0VMg.png  
  
![][20160324151035]  
  
[20160324151035]: https://i.imgur.com/teVo6dK.png
  
__new feature:__ added a xmatches resource to the marshall api  
  
Click on the `xmatches` link on the topnavbar to reveal a table of all the   catalogues the marshall currently crossmatches transients against to provide a   contextual classification.  
  
![][20160324151134]  
  
[20160324151134]: https://i.imgur.com/dPCayuj.png
  
![][20160324151201]  
  
[20160324151201]: https://i.imgur.com/tFpZyQP.png
  
  
**updated feature**: Image stamp modal now shows stamps from all surveys (not   just one).  
  
Click on a stamp with AKA IDs to see all survey stamps.  
  
![][20160324152111]  
  
[20160324152111]: https://i.imgur.com/A7LBbt5.png  
  
__feature update:__ adding a script to fix incorrect TNS classification dates  
__feature update:__ adding the discovery names from the TNS  
__feature update:__ ps1 names should now trump css names  
__feature update:__ added the best host redshift we have to the host info   block on object tickets  
__feature update:__ sped up import of transients into pesstoObjects table (esp   for large numbers)  
__feature update:__ added a discovery mag to the lightcurve block of the   transient tickets  
__feature update:__ panstarrs importer now imports GW transients  
__feature update:__ added discovery mag to lightcurve block of tickets  
__feature update:__ updated SDSS links to read DR12  
__feature update:__ added a CL-util to add HTM ids and indexing to database   tables  

__fixed bug:__ survey from classification survey not added from TNS  
__fixed bug:__ classification dates from TNS are now truly the classification   dates (not discovery dates)  
__fixed bug:__ AT and SN names were not getting added to the marshall from the   TNS (only discovery survey names)  
__fixed bug:__ where the tocp pages may sometimes exclude the decimal in RA/  DEC hour value  
__fixed bug:__ master SN html page regex was broken. Now fixed and a try,   except clause added so code continues if a new pattern breaks regex again  
__fixed bug:__ first and last object on assasn transients page were not added   to marshall  
__fixed bug:__ added a check for -ve RAs in imports (add 360 if -ve)  
__fixed bug:__ SDSS coverage checker should now be more accurate - was missing   a few objects and claiming they weren't in SDSS footprint when they were  
__fixed bug:__ count of tickets matched against static catalogues  
__fixed bug:__ OGLE importer falling over when an object failed to make it   above our designated detection limit (mag error < 0.3)  
__fixed bug:__ aka survey credentials not getting passed to URL  
__fixed bug:__ fonts fixed in chrome and safari  
__fixed bug:__ increase match radius of MPC  
__fixed bug:__ small bug in sortable tables fixed  
__fixed bug:__ code was bailing when mysql data truncation error occurred  
__fixed bug:__ opened up SDSS search square to find more objects and correctly   assign SDSS coverage status  
__fixed bug:__ updating ra dec converter to be more lenient with messed up   coordinates  


## September 30, 2015, v2.5  


__new feature__: contextual classifier of transients.  

Transient coordinates are crossmatched against a variety of catalogues (SDSS, NED, Milliquas, Veron AGN, GSC, 2MASS ....) and a best guess classification of the transient is given based on associations found in these catalogues. The main classification can be found on the _overview_ tab of each ticket.  

![][1]  

For more information, please see the new _context_ tab where you will get an [Aladin Lite][2] instance displaying the location of the transient alongside the catalogued sources possibly associated with the transient. Circular areas overlaid represent the original search radii used in the search algorithm.  

![][3]  

Colours of the search areas and the rows in the table reflect the classification of the transient (blue = supernova, orange = variable star ...). Label symbols reflect the type of the source the transient has been matched against.  

Hover over a source symbol to get more information:  

![][4]  

and if an association name is decorated with a dashed line, then it should link back to an original source (NED, SDSS ...)  

![][5]  

Please note that this new feature will be buggy, so report any usage issues back to Dave. Also the actual search algorithm is still in a state of flux so do not be surprised if the contextual classification of an object changes!  

__feature update__: added 'TDE' as classification option  
__feature update__: survey URL given for each transient now selects original survey over bright SN list   
__feature update__: update to the atel parser  
__feature update__: updated archive resurrector to make it smarter.   
__feature update__: users now have the option to reclassify objects that have already been classified  
__fixed bug__: current magnitude estimator was not being updated on archived objects.  
__fixed bug__: import of LSQ objects was broken as NERSC had upgraded their postgres database servers but not the clients. Work-around found.  
__fixed bug__: in display and download of survey lightcurves  
__fixed bug__: made "snoozed" list highlight in sidebar when active  
__fixed bug__: priority sort should be consistent  



## August 19, 2015, v2.4  

__new feature:__ added 'snooze' list to the marshall sidebar. [See the wiki entry here for details about the snooze function and the archived object resurrector][6].  

![][7]    

You can now see all of the objects that have been 'snoozed' and choose to move them elsewhere.     

__new feature:__ added a name/URL switcher to change URLs from bright sn list webpages to the original survey when available    
__new feature:__ added code to handle the new 'snoozed' list/archive resurrection separation    
__new feature:__ added a CL-util to add HTM ids and indexing to database tables    

__feature update:__ added a list parameter to the identity block of object tickets    

![][8]    

__feature update:__ added classification phase details to plain text outputs    
__feature update:__ added full filepath logging to logging syntax    
__feature update:__ reimported all OGLE data into the marshall database to add limiting magnitudes and magnitude errors to the OGLE transients      
__feature update:__ separated the code that resurrects objects from the archive list from code that 'unsnoozes' objects    
__feature update:__ updated to the atel parser to catch more human errors in object naming and coordinates    
__feature update:__ updating atel parser to find the following names Gaia, DES, ASASSN, new PS1, HFF, HSC, iPTF, Skymapper    

__fixed bug:__ adding limiting magnitudes to the database to clean up lightcures and correct discovery and non-detection dates    
__fixed bug:__ added code changes to lightcurves and transientBucketSummaries flags to correct OGLE last non-detection and discovery dates    
__fixed bug:__ asassn transients where getting classified as UNK whenever the asassn webpages were updated    
__fixed bug:__ classified objects in archive can now be moved directly to "followup targets" or "review for followup"    
__fixed bug:__ in counting classified target count in sidebar    
__fixed bug:__ in HTM generation    
__fixed bug:__ in LSQ comment imports    
__fixed bug:__ in NTT data / transientBucket crossmatches    
__fixed bug:__ new naming scheme for OGLE objects now accommodated for    
__fixed bug:__ when marshall crashed when mjd given to 'create ticket' form instead of date    
__fixed bug:__ where duplicate master comments were added constanly (~800 identical comments in some cases)    


## May 29, 2015, v 2.3  

__new feature:__ All LSQ imports now coming directly from the LSQ databases at NERSC (previously we were hammering their HTML pages). Importer now runs every 30 minutes. Here's what the importer does:    

![][9]  



__new feature:__ added a new [ASASSN HTML][10] parser - running once an hour    
__new feature:__ added CRTS sleeper lists to the Marshall imports (objects added only when a match is found in the marshall)    
__new feature:__ added [MPC][11] checker for all objects in marshall live lists    
__new feature:__ added postgres to mysql converter code for lsq database    


__feature update:__ added `NONE` to the priority scheme for followup objects    
__feature update:__ all SDSS info is now migrated to SSDS DR12    
__feature update:__ objects can only be resurrected and archived 3 times in a row before they **remain** in the archive (not resurrected until human intervention)    


__fixed bug:__ contnorm, EXT_OBJ, TOT_FLUX now set to 'F' in FITS heaaders (was blank)    
__fixed bug:__ in asassn comments screwing up marshall pages    
__fixed bug:__ in asassn imports with dec between -1 and 0 (they were entered as +ve)    
__fixed bug:__ in classification added dates in ticket histories    
__fixed bug:__ in correcting ra and dec in efosc spectra    
__fixed bug:__ in crts importer    
__fixed bug:__ in spectral type sorting    
__fixed bug:__ in unicode in pi name    
__fixed bug:__ peak magnitude and absolute magnitude were not being calculated and displayed    
__fixed bug:__ white space removed from start of comment dates    






## March 16, 2015, v2.2    

__new feature:__ added a snooze button to the inbox tickets. Whenever there's not enough data to determine whether we want to classify an object, hit the snooze button. The object will reappear whenever more photometry is added to the marshall.    

![][12]    

__new feature:__ added an 'object resurrector' that scans the archive for objects that are on the rise again and moves them back to the inbox    

![][13]    

**new feature:** history tabs added to each ticket - gives a timeline of events as an object ticket travels through the marshall    

![][14]    

**new feature:**  new object priority scheme added    

If you select `classification targets`, `followup targets` or `all targets` from the sidebar, you will see the tickets now have a colour coded priority scheme.    

![][15]    

For the classification targets you can choose between:    

1. HIGH (green)    
2. MEDIUM (amber)    
3. LOW (red)     

and for the followup targets the scheme is the familiar:    

1. CRITICAL (green)    
2. IMPORTANT (amber)    
3. USEFUL (red)     

To change the priority of the object select an option from the new dropdown in the actions block of the ticket:    

![][16]    

and finally to sort by priority, select priority from the sort-by dropdown:    

![][17]    


**feature update:** bright sne list only added to the marshall if the transient already exists in marshall    
**feature update:** tocp comments now updated on archived objects    
**feature update:** added initial LSQ discovery date marshall entries to transient history comments    
**feature update:** html table view option now persists between page clicks    
**feature update:** the default number of rows in html table view is increase from 10 to 100    
**feature update:** add an "all" list to the reference section of the sidebar to few all tickets in the marshall    
**feature update:** history comments now show when object added directly to the archive    
**feature update:** add more info in sdss when navigating to the location in sdss    
**feature update:** action buttons increased in size & various bug fixes    
**feature update:** updated sdss checker for new sdss urls    


**fixed bug:** classification date was showing as the date the classification was entered into the marshall rather than the actual date of the classification    
**fixed bug:** some flicker URLs where not getting converted to images    
**fixed bug:** rescue orphan code was locking mysql tables for too long causing internal server errors    
**fixed bug:** in escaping characters in comments    
**fixed bug:** in orphan rescuer code    
**fixed bug:** where current mag estimate > 20.5 the OB generator crashed    
**fixed bug:** pessto icon in sidebar now links to inbox    
**fixed bug:** corrected name field in OBs so files are not overwritten in P2PP    
**fixed bug:** classification form now showing dropdowns    
**fixed bug:** in classification of objects where no phase is given    
**fixed bug:** in ordering lists by latest comment    
**fixed bug:** in atel parser (more human errors in atels)    
**fixed bug:** in parsing unicode in atels    
**fixed bug:** when passing credentials to single document web downloader    
**fixed bug:** in cone search algorithm    

## December 19, 2014, v2.1    

__new feature:__ [MASTER][18] transients are now imported automatically (with image stamps and comments)      
__new feature:__ [TOCP][19] transients are now imported automatically (with comments)      
__new feature:__ [Bright SN List][20] transients are now imported automatically (with image stamps)      

__feature update:__ flickr links in marshall which caused broken stamp links are now converted to links to the original image uploaded to flickr      
__feature update:__ SDSS stamps, survey stamps and lightcurves now generated as transients enters the marshall (no latency)      
__feature update:__ if an object in the archive list is 'discovered' for the first time by a different survey, it floats back into the inbox      
__feature update:__ comments older than 14 days are now given absolute dates instead of the old relative dates (thanks Cosimo for suggestion)      

![][21]    

__bug fix:__ urls to stats pages and calendars now work again      
__bug fix:__ aka names now always appear below image stamps (no longer float to the right)      


## December 10, 2014, v2.0    

__new feature:__ Individual user authentication and authorisation. You will be presented with a login page when you first navigate to the marshall URL.    

![][22]    

You will also see your username at the top left handside of the marshall:    

![][23]    

The benefits of individual logins are:    

* You no longer have to fill in your name when adding comments, classifications or creating new tickets.    
* Every event in the marshall is now tracked - I'm developing a new history tab for each object ticket showing the timeline of events (when it was added to marshall, when it was moved from one list to another and by whom...)    
* Greater security    
* I can assign various levels of authorisation to different users - e.g. read only, or ability to edit/delete entries etc.    
* And a few more less exciting benefits    

__new feature:__ The marshall is now built as a WSGI app (was CGI). This means there's now persistance across page reloads and allowed for individual authentication. It also means that the marshall should be faster (in theory) and we have user sessions which will be very useful for developing other features.    
__new feature:__ Comment counts    

![][24]    

__new feature:__ github bug tracker (see navbar for link)    

![][25]    

__feature update:__ tidied up view switcher and download options (JSON is now an option accross the marshall for plain text downloads)    

![][26]    

__feature update:__ list and search count results above marshall tickets/tables    

![][27]    

__feature update:__ forms have being tidied up (especially the rubbish OB forms)    

__bug fixes__: many!    

## May 6, 2014, v1.5      

__new feature:__ add a stats page to the marshall - currently contains stats relating to SSDR1 (see top navboar for link to stats page)      

[[20140506_163509.png]]     

__new feature:__ added `imageWell` and `imageModal` classes to htmlframework      
__new feature:__ added cl util to refresh the collate and charset of tables in mysql database      
__new feature:__ added image well of SSDR1 plots of SOFI & EFOSC imaging data to stats page of the marshall -- there is a button to download each of the plots within the modal that appears when clicking the thumbnail of each plot      

[[20140506_163539.png]]    
     
__feature update:__ added ability to include a classification phase when classifying an object in the marshall      

[[20140506_164347.png]]    

__feature update:__ added cl util to convert all tables in mysql database to myisam      
__feature update:__ added option to set the filename of the image when downloading from imageModal       
__feature update:__ added timers to the crontab scripts to keep an eye on which tasks are a drain on CPU      
__feature update:__ made the `update_transientbucketsummaries_flags.py` script 35% more efficient      
__feature update:__ marshall now clears out `/tmp` directory of stale files (~2 days old) to free up space      
__feature update:__ updated image modals to add download links for all images and moves heavy lifting done in javascript to the generated html      
__fixed bug:__ in script run on marshall page load to update the counts in sidebar causing apache error logs to fill with unnecessary errors      
__fixed bug:__ in sdss image stamp downloads -- reorganised the URL queryString to speed up downloads      
__fixed bug:__ in wiserep data export (mysql database engine issue)      
__fixed bug:__ increased resolution in imaging placeholders      
__fixed bug:__ where timeout error text was being written onto sdss images      


## April 14, 2014, v1.41          

__new feature:__ added a button to the actions block of non-classified objects that downloads a custom **classification OB** for that object (thanks to Laurent for his script that got me started here!)         

[[20140408_144448.png]]        
       

When clicked the user is presented with a form where they can update the current magnitude estimate of the object (if required) before downloading the OB.        

[[20140408_144512.png]]    

__new feature:__ **master lightcurves** for all objects are now plotted and presented both in the overview tab and the new photometry tab of each ticket.        

[[20140408_145035.png]]      

The light curve shows (where possible) an **estimate of the current magnitude** by fitting the most recent 10 days of light curve data with a 3rd order polynomial and some other trickery (see [here for more details][28].        
There are also **download buttons** at the bottom of the photometry tabs to download **plain text photometry data** and a **light curve with an absolute time-scale** (not relative to the current date as presented by the marshall)          

__new feature:__ Using the current magnitude estimate, a red warning is now shown above objects that have become **too faint for classification**.        

[[20140408_145627.png]]    

__new feature:__ added a new importer for the **recalibrated LSQ photometry** data          
__new feature:__ added a crawler to **grab comments from the individual LSQ candidate pages** (to find, for example, objects they have flagged as asteroids)          
__feature update:__ added sexegesimal ra and dec to csv and plain text output          
__feature update:__ added sexegesimal ra and dec to csv and plain text output          
__feature update:__ added tooltip on hovering over skymapper links to remind users of credentials           
__feature update:__ **CRTS importer now weeds out their spurious pre-discovery ‘detections’** so that we now have accurate discovery dates and last non-detection dates in the marshall (see [here for more details][29]      
__feature update:__ external data from lupin now linked from the 'external data' link in the marshall top navbar          
__feature update:__ updated live LSQ objects (i.e. not archived) already in the marshall with the new recalibrated LSQ photometry          
__fixed bug:__ in calculation in official date of lastNonDetectionDate of objects found by more than one survey          


## March 5, 2014, v1.4          

__new feature:__ added a table-view to view objects in a table as opposed to the ticket view. Click on the 'rows' button in the new view selector panel in the toolbar to see this new view.            

[[20140305_155249.png]]        

Click anywhere on an object's row to view the object's full ticket. Click on a column header to sort by that attribute, click again to reverse sort.            

[[20140305_155431.png]]        

__new feature:__ added two new plain text views for the marshall; csv and human readable plain text. Click on either of the two buttons on the right hand side of the new view selector panel in the toolbar.            

[[20140305_155732.png]]           

__new feature:__ added a download button to download the human readable csv version of the current pessto marshall view. Note this works for any search or list view and preserves sort preferences from whatever marshall page to choose to download from.            

[[20140305_160010.png]]      

__feature update:__ added ability to search objects by PI name - you can now search via your own name if you are a PI and bookmark the search URL for quick access to all your objects (thanks Matt Nicholl for request.)            

[[20140305_160320.png]]       

__feature update:__ cleanup up the ticket table toolbar            
__feature update:__ increased frequency of OGLE parser - parses every 1hr (was every 3hrs)            
__feature update:__ marshall now sorts by date added ascending by default (was date added descending)            
__feature update:__ redshift now shown alongside distance in spectral classification block of object tickets            
__fixed bug:__ in sdss stamp downloader (again)            
__fixed bug:__ where NED links weren't working due to the precision of ra and dec being too high             


## February 26, 2014, v1.32          

__new feature:__ added a drop-down list of web-service tools for each objects (NED, VizieR ....). The top level wrench button should explode __all__ of links into new tabs in you browser.            

[[20140226_143731.png]]       

Two things to note:          

1. To use this feature make sure pop-ups are allowed for the pessto.org domain in your favourite browser.          
2. If you're a chrome user these links will __open in new windows and not new tabs__ - unfortunately this is a 'feature' of chrome. You can overcome this will this browser extension (not ideal but still a solution): [One Window][30]          

If you want to add other service tools please let Dave know.          

__new feature:__ added helper text for many of the 'clickable' elements on the webpages. Hover over an element for secondary information.            

[[20140226_143950.png]]      

__new feature:__ added link to calendar of supplementary telescope time and instructions on how to add to the calendar into the marshall navbar          

[[20140226_143950.png]]    

__feature update:__ added host redshift to host ticket block if available            
__feature update:__ added server-side skymapper image caching            
__feature update:__ cleaned up action button so they are now smaller and not as cluttered            

[[20140226_144205.png]]    

__feature update:__ converted atel link in ticket-footer to drop-down to save space. Click the caret for drop-down menu and the button to explode all atel links into new browser tabs.          

[[20140226_144314.png]]    

__feature update:__ links to external pages and assets should now open in a new tab in the user's browser            
__feature update:__ option to add PI name only appears on objects that have been classified            
__fixed bug:__ added in extra download of sdss images to catch the images that aren't downloaded due to timeouts            
__fixed bug:__ manually updated skymapper images and urls after SMT > SKY name changes on skymapper webpages            


## February 21, 2014, v1.31          

__new feature:__ added ability to add/change PI on object tickets            

[[20140221_164945.png]]]       

__new feature:__ added link in identity section of ticket to email the PI of the object (if PI is set)            

[[20140221_165008.png]]               

## February 21, 2014, v1.3          

__new feature:__ added notifications to appear when an object has been moved to another workflow list. There is now the possibility to undo the move.          

[[20140221_121715.png]]         

__new feature:__ added option in function-bar to select the number of tickets to be displayed per page            

[[20140221_121639.png]]       

__fixed bug:__ in ogle html parser            
__fixed bug:__ a few display bugs in firefox rendering            

## February 18, 2014 v 1.21          

__new feature:__ added OGLE colour context stamps to host info block on ticket when available (and SDSS is not available)            
__feature update:__ added some overview info into the comments tab for easy inspection of the object while you comment            
__feature update:__ added the discovery date to the marshall tickets -- note CRTS discovery dates are unrealistic, I may come up with a way of making these more accurate            
__feature update:__ assets updated for fixed sidebar            
__feature update:__ couple of rules added to the object name cleaning script for master objects            
__feature update:__ navigation sidebar now remains fixed in place as user scrolls down page -- makes for easier navigation (and prettier)            
__feature update:__ ogle colour context stamps are now cached on the marshall server            
__feature update:__ the sort bar is should now sort in a more intuitive fashion. It will also now sort automatically when you select the option you want.            
__fixed bug:__ placeholder images now retain square proportions (if you're superficial enough to care about such things)            

## February 17, 2014 v1.2          

__new feature:__ added a command-line util to update the transientbucketsummaries flags            
__new feature:__ added skymapper object importer            
__feature update:__ added javascript function to execute in background to update sidebar counts - can now remove it from front end execution            
__feature update:__ **MASSIVE speed enhancements to the marshall** - most MySQL queries required to display the webpages have been removed from the front-end loading of webpages.            
__feature update:__ Many of the feeder survey importers now have a cl-util to trigger the imports            
__feature update:__ sdss image downloader now updates new transientBucketSummaries table and not pesstoObjects            
__feature update:__ updated conscripts to update transientBucketSummaries tables            
__feature update:__ updating marshall database backup scripts            
__fixed bug:__ fixed time-out issue causing ddss images not to download            
__fixed bug:__ in downloading sdss images            
__fixed bug:__ SDSS stamp downloaded checks the stamp has been downloaded before changing the status in the database            
__fixed bug:__ when classifying object with no redshift            
__fixed bug:__ where crts comments where being added to the wrong pessto objects (thanks Stefan T for finding bug)            

## January 31, 2014 v1.11          

__new feature:__ added icons to each of the mutually exclusive workflow lists in the sidebar and the icon for the host list beside the object ID in the overview tab of each ticket            

[[20140131_112856.png]]    

__feature update:__  added new fonts            
__feature update:__ added 'date added' to object info block of tickets            
__feature update:__ added panstarrs ingesters to cronscript            
__feature update:__ atel importer updated, given a cl-command and moved to the VM            
__feature update:__ made the CRTS importer ~20 times more efficient and added a cl-command to run it (moving it from psdb to VM)            
__feature update:__ updated panstarrs ingester, gave it a cl-util and moved it from psdb to VM            
__feature update:__ updated atel parser and convert to dictionary for unicode            

__fixed bug:__ adding an object to the atel queue from classification form does not fail any longer            
__fixed bug:__ in sorting sql query for sorting by current magnitudes              
__fixed bug:__ issues with javascript and sort functions not working            
__fixed bug:__ where " would break comments            
__fixed bug:__ where ingested CRTS objects where not getting flagged as ingested            
__fixed bug:__ where light curve data was not listed in chronological order __fixed bug:__ where the sort would break on current magnitude if a search had already been performed            
__fixed bug:__ in cone search algorithm            


## January 23, 2014 v1.1          

__new feature:__ added a sort bar to the marshall ticket pages            

[[20140123_161405.png]]     

__new feature:__ added atel workflow dropdown              

__new feature:__ added links to sdss nearest object and exact location in overview tab of object tickets              


__feature update:__ allow for all formats of sexegesimal coordinates to be converted in created new object form            

__feature update:__ added new classifications to the drop down list in classification form            

__feature update:__ updated forms to add a `redirectUrl` parameter ... when form submitted the user is redirected to this url            

__fixed bug:__ adding an object to the atel queue from classification form does not fail any longer            

__fixed bug:__ adding new line to comment does not break actions script any longer            

__fixed bug:__ atel queue now shows the number of objects in the list (was stuck at 0)            

__fixed bug:__ removed whitespace from relative date in latest comment            

__fixed bug:__ `rewrite fits headers` cl-command does not crash any longer            

__fixed bug:__ where `"` would break comments            

__fixed bug:__ where atel links were doubled in warnings and ticket footers            

## January 16, 2014 v 1.0          

A **major update the the framework** supporting the pessto marshall. **MANY bug fixes** and a few new features. Here are just a few of the major improvements:          

**Browser support:** the marshall **works across all major browsers** (Chrome, Safari, Firefox and Opera). Have not tested in IE, but if anyone uses this browser please let me know how it looks and functions.          

**Fully responsive design:** as the resolution of the monitor in La Silla is very low I've had reports that the marshall was cumbersome to use on this machine. The new framework uses a fully responsive design so it **should now be usable on small/lower resolution screens**. This also means you can now view and use the marshall on smart phones and tablets.           

**Search Bar**: The **search algorithm is now smarter**, stripping non alpha-numeric characters and making names lowercase before matching.          

**Comments**: The bugs causing certain characters to mess up formatting in marshall have been ironed out. **Feel free to use all characters in your comments now!**          

**New object and classification forms**: the amount of **info required by the user has been reduced** to a minimum. Limits on the precision of certain values have been lifted so **forms should now be much less cumbersome to fill in and submit.** The forms should return you to the ticket you were working with so that you can see your changes.          

## May 15, 2013 v 0.71          

* All CRTS object predicted to be `HPM` or `Var` are archived from the inbox automatically.          

## January 25, 2013 v 0.7          

* **CRTS ingester has been completely rewritten** - the VOEvents coming from *skyAlerts* were unreliable at best. The marshall now parses the CRTS webpages for new objects. The lightcurve data for these objects (including the date of last non-detection) is lifted from the java-script used to build the CRTS lightcurve. **Comments from the CRTS Circulars are also lifted** and added to the Marshall in the *comments* field for the objects. The URLs currently parsed are:          

| Sub Survey | URL |          
|:----|:----|          
| CSS SN | http://nesssi.cacr.caltech.edu/catalina/AllSN.html |          
| MLS SN | http://nesssi.cacr.caltech.edu/MLS/AllSN.html |          
| SSS SN | http://nesssi.cacr.caltech.edu/SSS/AllSN.html |          
| CSS SN/CV? | http://nesssi.cacr.caltech.edu/catalina/AllSNCV.html |          
| MLS SN/CV? | http://nesssi.cacr.caltech.edu/MLS/AllSNCV.html |          
| SSS SN/CV? | http://nesssi.cacr.caltech.edu/SSS/AllSNCV.html |          
| CSS Others | http://nesssi.cacr.caltech.edu/catalina/AllOth.html |          
| MLS Others | http://nesssi.cacr.caltech.edu/MLS/AllOth.html |          
| SSS Others | http://nesssi.cacr.caltech.edu/SSS/AllOth.html |          

* The Marshall search function has been drastically improved - it was starting to take ~90s to search for an object, it now takes ~0.02s!          
* Complete overhaul of the back-end code for the entire Marshall - this should make the marshall more stable.          
* Logging is now included in all modules of the code making error checking and debugging much easier.          
* Many minor modifications and bug fixes          

## December 4, 2012 v 0.65          

* Fixed a bug where LSQ last non-detection dates where not propagate if the LSQ team updated the date *AFTER* publishing their discovery.          
* SDSS images are now taken from DR9 (originally DR7) - also if the object concerned is not in the SDSS survey area a statement to that effect is displayed where a blank image was original shown.          
* CRTS object parsing has been put on hold - the VOEvent parsing consumed all the memory on the marshall web-server knocking the marshall off-line.          
* A *fail* drop down menu has been added to the *queued for classification* list - if there's crap signal in the quick reductions, or nothing there at all, you can choose to just archive the object or move it back into the *classification targets* queue.          

[[2012.12.04t13.46s02_mac_screengrab.png]]       

* Other minor bug fixes.          


## December 2, 2012 v 0.64          

* Added the ability to move objects from the *follow queue* to a *followup complete* list. This move option is available only for objects in the followup queue.          

[[2012.12.02t18.49s12_mac_screengrab.png]]          

The *followup Complete* listing can be found in the reference section of the left sidebar.          

[[2012.12.02t18.49s43_mac_screengrab.png]]        

Note you can move objects from the *followup complete* list back into the *followup queue* if, for instance, you wish to get some late time observations in a couple of months time.          

## November 30, 2012 v0.63          

* CRTS objects are now getting ingested from the voevent feeds brokered by [skyalerts][31]. **Currently the object MUST have a CRTS Circular released** to appear in the marshall inbox - this means that objects will not appear until someone (human within CRTS) has eyeballed the object and given it a predicted classification of *supernova* or *other*. The crts circular comments are automatically appended to the comment field for the related object in the marshall. The voevent feeds include:          
	* CSS : within 5" of SDSS galaxy (css_ng)          
	* CSS : flagged from P60 followup (css_p60)          
	* CSS : all events with CRTS circular released (css_wc)          
	* MLS : within 5" of SDSS galaxy (mls_ng)          
	* MLS : flagged from P60 followup (mls_p60)          
	* MLS : all events with CRTS circular released (mls_wc)          
	* SSS : within 5" of SDSS galaxy (sss_ng)          
	* SSS : flagged from P60 followup (sss_p60)          
	* SSS : all events with CRTS circular released (sss_wc)          

* Bug fix: alternative OGLE objects where not getting ingested due to small bug in the html parser.          

* New screencasts added to the Marshall Screencast Manual          




## November 23, 2012 : v0.62          

* added cv and galaxy to drop-down classification list           
* fix bug that stopped marshall pages from being sorted by abs peak magnitude          

## 2012-11-20 : v0.61          

* OGLE events with full history are now automatically being added to the marshall. Many of the events are pretty old now, so someone from the targets team needs to clear them out. See the OGLE event page here:          
http://ogle.astrouw.edu.pl/ogle4/transients/transients.html           
* If known, the last pre-discovery, non-detection date for an event is now displayed in the *object info* ticket block - very useful for selecting young targets.          
* There's now a link in the top navigation bar of the marshall called *finder charts* - please use this as a repository for all pessto object finder charts (until I can get this built into the marshall).          


## 2012-09-28 : v0.6          


### Added Features          
* Add a search bar - currently you can search by an object name (searches master name and akas). Partial name searches and regexs are allowed.          
* Add a sort bar - currently you can sort via:          
	- absolute magnitude          
	- obsdate          
	- Magnitude          
	- identity          
	- prediction          
	- distance, redshift, mpc, z          
	- ra          
	- dec          
	- classification            

### Bug fixes ###          
* marshall asking for ptf credentials with requesting ptf images          
* Semi-colons in comment truncating comments          
* Absolute mag does not appear in either "Queued for ATEL" or "Classified" pages (for hosts where this is available).          
* Very minor: Added LSQ12emi, added to observation targets, classified, selected "ATEL released". At some point, the target picked up a second alias. Currently in classified list.          
* absolute magnitude determined from transient redshift not displayed          
* Aliases (AKA) do not appear under the primary when a duplicate is entered (so user has no idea where their object went)          
* Other minor bug fixes          

## 2012-09-07 : v0.5 - first beta release          

* The marshall workflow is now fully implemented within the marshall - an object can now be processed from the inbox and make it's way through the marshall, appearing in the relevant 'queues' at the correct time, see screencasts 001 and 002 for more details.          
* Ability to create a new object 'ticket' from scratch using the 'create new object' button.          

[[2012.09.07t15.02s52_mac_screengrab.png]]         

[[2012.09.07t15.05s15_mac_screengrab.png]]          

* Users now have the capability to classify objects within the marshall via a 'classify' button on the top left of the object ticket. This pulls down a dropdown form.          

[[2012.09.07t15.08s03_mac_screengrab.png]]        

* add ability to comment on candidates          

* Many bug fixes (I won't bore you with the details).          
<br><br>          

## 2012-08-08 : v0.2          

* 'Move' drop-down buttons added to object tickets - these provide the ability to push objects to the *inbox*, *obs queue* or *follow queue*.           
[[2012.08.09t22.48s44_mac_screengrab.png]]    
* Fixed : top navigation bar *marshall* link fixed.           
* Fixed (partially) : Marshall now displayed somewhat ok in Firefox (except for some strange image quirks to be ironed out).          
* Fixed : Issue of blocked links and images of PS1 objects - username and password now bypassed.          

## 2012-08-06 : v0.1          

* Marshall displayed correctly in webkit based browsers (chrome & safari).  


[1]: https://i.imgur.com/yPdj7Tq.png  
[2]: http://aladin.u-strasbg.fr/AladinLite  
[3]: https://i.imgur.com/l0vJI3G.png  
[4]: https://i.imgur.com/cD9viWD.png  
[5]: https://i.imgur.com/CUXrzOj.png  
[6]: Snoozed-Objects-and-Object-Resurrector  
[7]: https://i.imgur.com/vEMsfKI.png  
[8]: https://i.imgur.com/CCSSe68.png  
[9]: https://www.dropbox.com/s/xum8tge1v0fbj5y/Screenshot%202015-05-29%2012.43.32.PNG?raw=1  
[10]: http://www.astronomy.ohio-state.edu/~assassin/transients.html "ASAS-SN Transients"  
[11]: http://www.minorplanetcenter.net/iau/mpc.html "IAU Minor Planet Center"  
[12]: http://i.imgur.com/evgce93.png  
[13]: http://i.imgur.com/O3NOL5t.png  
[14]: http://i.imgur.com/rOwHeQ3.png  
[15]: http://i.imgur.com/tC1RQIm.png  
[16]: http://i.imgur.com/YJVDQDd.png  
[17]: http://i.imgur.com/hODhYut.png  
[18]: http://observ.pereplet.ru/sn_e.html  
[19]: http://www.cbat.eps.harvard.edu/unconf/tocp.html "CBAT "Transient Objects Confirmation Page""  
[20]: http://www.rochesterastronomy.org/snimages/ "Bright Supernova"  
[21]: http://i.imgur.com/xrXTWvi.png  
[22]: http://i.imgur.com/3CxgVNP.png  
[23]: http://i.imgur.com/saRiuvc.png  
[24]: http://i.imgur.com/ElUDaK4.png  
[25]: http://i.imgur.com/jHUepAK.png  
[26]: http://i.imgur.com/LgraDos.png  
[27]: http://i.imgur.com/7Nc4etj.png  
[28]: http://star.pst.qub.ac.uk/apollo/project%20notes%20for%20...%20generating%20native%20pessto%20marshall%20lightcurves.pessto%20marshall%20native%20lightcurves.py "Project Notes for ... Generating Native Pessto Marshall Lightcurves.PESSTO Marshall Native Lightcurves")  
[29]: http://star.pst.qub.ac.uk/apollo/project%20notes%20for%20...%20generating%20native%20pessto%20marshall%20lightcurves.cleaning%20up%20crts%20data.py "Project Notes for ... Generating Native Pessto Marshall Lightcurves.Cleaning Up CRTS Data")  
[30]: https://chrome.google.com/webstore/detail/one-window/papnlnnbddhckngcblfljaelgceffobn?hl=en  
[31]: http://www.skyalert.org  
## CKAN-Installation

**This section refers to an EAWAG-internal CKAN-installation that can't be reached from outside the EAWAG network. If that is an issue for you, you are probably not in the target-audience for this Wiki.**

### News
+ The [server](http://eaw-ckan-dev1.eawag.wroot.emp-eaw.ch) has been updated to the latest CKAN release (v2.5.1).
+ The current state of extension development is installed.
+ Some beautification has been performed.
+ <s>Contrary to the previous announcement, old "play"-data is still there. This gives you a chance to play around with the UI. Your old accounts should still work. Please go wild and don't hesitate to screw up datasets -- the database will be completely reset anyway in the near future.</s>
+ Database has been reset. Testing should happen under organization "TEST".

## Issues that are currently being worked on

1. <s>The maps only work when the full domainname (including `.eawag.wroot.emp-eaw.ch`) is used. Fix with an Apache rewrite-url rule.</s>    
Fixed using Redirect directive:

        <VirtualHost 127.0.0.1:8080>
        ServerName eaw-ckan-dev1
        Redirect 301 "/" "http://eaw-ckan-dev1.eawag.wroot.emp-eaw.ch/"
        </VirtualHost>

2. At certain zoom-levels the white background of the swisstopo-tiles shows at the border of Switzerland. Fix by setting the white background to transparent (how?) or by adding a control to switch layers off and on.
3. <s>The validation of time/time-range search- and input-fields doesn't fire an error-notification.</s>
4. <s>There is a irritating FOUC (flicker on unstyled content) for the dataset-search page.</s> **GOOD ENOUGH NOW**
5. <s>The dataset-input page needs to be updated:</s>
    + <s>multi-valued "Systems" field.</s>
    + <s>SOLR DateRange-field compatible "Timerange"-field (as for dataset-search) but multi-valued.</s>
    + <s>"Spatial" field.</s>
    + <s>Implement remaining meta-data entries according to EAWAG metadata-scheme draft (see 6.)</s>
6. Write EAWAG metadata-scheme draft.
7. <s>Rename: "Dataset(s) -> "Package(s)"</s>
8. <s>Rename: "Tags" (free tags) -> "Keywords"</s>
9. <s>Fix organization structure</s>
10. Fix behaviour of ckanext-hierarchy. Alternatively I am thinking about ditching the Hierarchy for now and go with one flat list of organizations.
11. Install ldap-extensions
12. Fix the Front-page About-text: What is this? Whom to contact? (me, Orga - Data Managers, Link to user-guide, Rights-statement in bold, link to project homepage, links to data management resources
13. <s>Selecting Variable "ALK" also yields "K".</s>
14. <s>Advanced search doesn't work with standard Lucene query language (wildcards, whitespace in expression).</s>
15. Integrate ckanext-datapackager
   
    > ckanext-datapackager does not work as expected.
    > find workaround for march 17./21.

16. Limit access to SOLR webinterface
17. <s>Rename "Groups" -> "Projects"</s>
18. Make DateRange field multi-valued.
19. Auto-fill <i>curator</i> and <i>usage_contact</i> from <i>first author</i> 
20. Add date-picker for <i>time-range</i>
21. Add prominent usage notes
22. Give proper feedback when not at least one resource has been added to new package
23. Add SwissTopo layer to **resource** - maps.
24. <s>Make datapusher work</s>
> Removed datapusher support for spreadsheet-files.<br />
> Removed auto-view to get rid of DataProxy mess.

25. Upload nice example datasets (NADUF, piezometer, Aquacross)
26. <s>Remove social-media links</s>





by Tim Lebo

### What is first

* The data dumps are back up! June 2014 http://gdeltproject.org (the original two sites were abruptly taken down, at the same time that a grumpy blog post announced such. Can't find them to reference, though -- they may not be up anymore...)
* We added a [datahub.io](http://datahub.io/dataset/gdelt) listing for the [Global Database of Events, Language, and Tone](http://gdelt.umn.edu) Dataset.

### What we will cover

This page provides an overview and some interpretation / guidance for the data available at http://gdeltproject.org/data.html (was http://gdelt.umn.edu/data.html).

### Let's get to it

There are five datasets:
* "Reduced" Events dataset has less information, so we'll skip it.
* "Full" Events falls into "historical" and "daily"
    * everything before April 2013 comes in bulk; 
    * everything after comes in daily updates files.
* CAMEO code labels
* The Global Knowledge Graph is a graph structure, unlike the tabular structure for all of the previous.

#### Dataset type #1: Events

The following two use the same tabular structure.

##### Reduced backfile 1979 to June 2012

This has less attributes, covers less time, and is deprecated -- so we'll skip it.

##### Historical backfile 1979 to March 2013

* The [file list](http://gdelt.umn.edu/data/backfiles/index.html?O=D) shouldn't have any more additions to it.

##### Daily releases April 2013 to present

* The [file list](http://gdelt.umn.edu/data/dailyupdates/index.html?O=D) should get a new file in it each day from now on.
    * Example: [20140105.export.CSV.zip](http://gdelt.umn.edu/data/dailyupdates/20140105.export.CSV.zip)
* The [data dictionary](http://gdelt.umn.edu/data/documentation/GDELT-Data_Format_Codebook.pdf) provides a quick overview of the fields in the GDELT data file.

Templates:
* `"[/s]id/event/[#1]"`


#### Dataset type #2: CAMEO codes

These two-column files contain labels for the "CAMEO" (Conflict and Mediation Event Observations) codes for Actors and Events that are referenced by the Event datasets above. See the [manual for CAMEO](http://gdelt.umn.edu/data/documentation/CAMEO.Manual.1.1b3.pdf).

* The [file list](http://gdelt.umn.edu/data.html#lookups) contains seven files.
* The [data dictionary](http://gdelt.umn.edu/data/documentation/GDELT-Data_Format_Codebook.pdf) provides a quick overview of the fields in the GDELT data file. (It's the same data dictionary as for the historical dataset above.)

"Goldstein Scale" is mentioned at the following locations:
* http://gdelt.umn.edu/data.html#lookups
* The [data dictionary](http://gdelt.umn.edu/data/documentation/GDELT-Data_Format_Codebook.pdf) for the two Event datasets above.
    * "a numeric score from -10 to +10, capturing the theoretical potential impact that type of event will have on the stability of a country. NOTE: this score is based on the type of event, not the specifics of the actual event record being recorded – thus two riots, one with 10 people and one with 10,000, will both receive the same Goldstein score."
* [International Studies Association paper, April 2013](http://gdelt.umn.edu/data/documentation/ISA.2013.GDELT.pdf)

### Dataset type #3: Global Knowledge Graph

A graph data structure, with accompanying counts.

* The [file list](http://gdelt.umn.edu/data/gkg/index.html?O=D) should get a new file in it each day from now on.
    * Example: [20140105.gkg.csv.zip](http://gdelt.umn.edu/data/gkg/20140105.gkg.csv.zip)
    * Example: [20140105.gkgcounts.csv.zip](http://gdelt.umn.edu/data/gkg/20140105.gkgcounts.csv.zip)
* The [data dictionary](http://gdelt.umn.edu/data/documentation/GDELT-Global_Knowledge_Graph_Codebook.pdf).
    * "Unlike the primary GDELT event stream, these records are not issued unique identifier numbers, nor are they dated."

We'll use template pattern `"[/sd]version/1.1b3/event-type/[#1]"` to produce URIs like:

```
<http://lod.sociam.org/source/gdelt-utdallas-edu/dataset/cameo-codes/version/1.1b3/event-type/011> 
   a owl:Class;
   dcterms:identifier "011";
   e1:goldstein "-0.1"^^xsd:decimal;
```

We'll use template patterns:

* `"[/s]id/cameo/1.1b3/country/[#1]"`
* `"[/s]id/cameo/1.1b3/ethnicity/[#1]"`
* `"[/s]id/cameo/1.1b3/event-type/[#1]"`
* `"[/s]id/cameo/1.1b3/event-type/[#1]"`
* `"[/s]id/cameo/1.1b3/group/[#1]"`
* `"[/s]id/cameo/1.1b3/religion/[#1]"`
* `"[/s]id/cameo/1.1b3/type/[#1]"`

to produce URIs like:

```
<http://lod.sociam.org/source/gdelt-utdallas-edu/id/cameo/1.1b3/group/ABD>
   a foaf:Group;
   dcterms:identifier "ABD";
   dcterms:title "Arab Bank for Economic Development in Africa";
...
<http://lod.sociam.org/source/gdelt-utdallas-edu/id/cameo/1.1b3/religion/ADR>
   a cameo-codes_vocab:Religion ;
   dcterms:identifier "ADR" ;
   dcterms:title "African Diasporic Religion" ;
```

### What is next

* http://projects.csail.mit.edu/workbench can be used to annotate narrative.

(note, this page was copied from [sociam-web-observatory](https://github.com/difrad/sociam-web-observatory/wiki/Global-Database-of-Events,-Language,-and-Tone/_history))
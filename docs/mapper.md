# Interactive Mapping

We're experimenting with [Peripleo](https://britishlibrary.github.io/locating-a-national-collection/Peripleo.html).

The installation instructions are simple and they work.
Provided you have a GitHub account, you can have a running interactive map in just a few minutes.
You then need to replace the example data with your own.

## Data

The data needs to be in [Linked Places format (LPF)](https://github.com/LinkedPasts/linked-places-format/blob/main/README.md).
An online tool, called [Locolligo](https://github.com/docuracy/Locolligo/blob/main/README.md), lets you create this format from a CSV file.
If you have geospatial data in a spreadsheet, then you can export it as CSV and run Locolligo.

We tend to keep geospatial data as [KML](https://developers.google.com/kml/documentation/kml_tut).
In the first place, we'll try converting KML to CSV, with an [XSLT](https://www.w3schools.com/xml/xsl_intro.asp) transform, for loading to Locolligo.
When we're more comfortable with LPF, we can cut out the middle-man by modifying the XSLT to transform KML to LPF.

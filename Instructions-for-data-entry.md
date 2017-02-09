# Guide for contributing data

This wiki page describes how to complete the survey template. 

You may contribute to the data gathering in the Open APC Sweden repository by downloading a template and filling in the fields in the template with data about the publication fees paid by your organisation. The filled template file is then uploaded to the Open APC Sweden GitHub site and your data is merged with other orgnisations' data and enriched with metadata from online services like DOAJ and CrossRef.

Lastly, the data is run through an analysis script and the result is presented at our [statistics page](https://github.com/Kungbib/openapc-se/blob/master/statistics.md)

## Templates

In the [template directory](https://github.com/Kungbib/openapc-se/tree/master/template) of the project GitHub there are three types of templates for download and use:

* template.csv - a comma-separated file. Each field is separated with a comma and each publication is to be a row of data
* template.tsv - a TAB-separated file with a TAB character separating each field
* template.xlsx - an Excel file

## Template definitions  

You may load the TAB-sparated (TSV) template into MS Excel to enter your information about publications and APC's.

When you are finished editing, save the Excel or data file as a .tsv (tab-separated) file. For questions, please contact: **ulf.kronman [at] kb.se**

Example:
(scroll sideways to see full table)  

| institution | period | cost | doi | is_hybrid | publisher | journal_full_title | issn | issn_print | issn_electronic| url |  
| ---------- |----- |----- |----- |----- |----- |----- |----- |----- |----- |----- |  
| mah | 2015 | 3000 | 10.1177/1468 | TRUE | Sage | Ethnicities | 1468-7968 | | 1741-2706 | http://etn.sagepub.com/815588620 |


### institution  
Institution code in [Swepub](http://bibliometri.swepub.kb.se/bibliometri), lower case. See the list of [contributors](https://github.com/Kungbib/openapc-se#pilot-contributors) (institution code in parenthesis).

Example: `kth`

### period
Financial year (four digits)

Example: `2015`

### cost
Article processing charge. The actual invoice amount for the APC payment (including value added tax) for the article in EUR. If the invoice was paid in a different currency please convert it to EUR. In case an article has been published with a discount (or a coupon), enter the actual invoice amount.

Recommended conversion between SEK and EUR:

* 2014: 0,11 EUR per SEK (multiply your SEK value with 0,11 to get EUR amount)
* 2015: 0,11 EUR per SEK
* 2016: 0,11 EUR per SEK

You may enter decimal data using a Swedish comma (,) as decimal delimiter or an English period (.) as delimiter, but please be consistent about this throughout the file.

Example: `328,5` or `328.5`

### doi  
Digital Object Identifier, without the http part. Use [shortDOI Service](http://shortdoi.org/) for validation.

Example: `10.1109/IPDPS.2006.1639502`

### is_hybrid
Enter upprcase TRUE if the article was published in a subscription based journal or upprcase FALSE if the article was published in a pure open access journal.

Example: `TRUE` or `FALSE`

### publisher  
Publisher name

Example: `Elsevier` or `Taylor & Francis`

### journal_full_title  
Journal title  
Please don't use abbreviated titles and don't add ending periods after titles.

Example: `Procedia Computer Science`

### issn  
International Standard Serial Numbers  
An 8-digit code to identify the resource uniquely in blocks of 4 characters each, separated by a hyphen.  
If it is known whether the ISSN is for the printed or the electronic journal, use the separate fields for issn_print and/or issn_electronic.

Example: `1877-0509`

### issn_print  
ISSN for a printed journal

### issn_electronic  
ISSN for an electronic journal

### url  
URL to the article (fulltextlänk)

Example: `http://www.sciencedirect.com/science/article/pii/S1877050915008108`



  




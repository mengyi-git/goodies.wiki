# Actuarial Jobs in Academia

## Where to look for?

### Sign up to the mailing lists
* Society of Actuaries [Public Listservs](https://www.soa.org/news-and-publications/listservs/list-public-listservs/)
  * Academic Listserv
  * Education & Research Section

* KU Leuven [Actuarial and Financial Mathematics Information mailing list](https://ls.kuleuven.be/cgi-bin/wa?SUBED1=AFMATH&A=1)

### Websites
* American Risk and Insurance Association [job postings](https://www.aria.org/rmi-academic-research-professional-job-postings/)
* American Mathematical Society [mathjobs](https://www.mathjobs.org/jobs)
  * Click [View Jobs](https://www.mathjobs.org/jobs/list) and search for the keywords, e.g. actuarial science
* Universities usually have their own websites for their job opportunities. Click [here](https://www.soa.org/Education/Resources/actuarial-colleges/actuarial-college-listings-details.aspx) for a list of universities and colleges with actuarial programs. 

# Manage Reference

## EndNote

The BibTeX Export style in EndNote uses the 'RN' Record Number as the key, making it hard to reference the entry. One solution is to download the [style](https://endnote.com/style_download/bibtex-export-using-en-label-field/) that uses the Label field as the key, and then [install](https://utas.libguides.com/EndNote/Styles) the style in EndNote. 

As of 18 Sept 2020, the style downloaded from [here](https://endnote.com/style_download/bibtex-export-using-en-label-field/) has a small bug. If you click `Templates` under `Bibliography` and scroll down the reference type of **Report**, you can see two `type` fields. It is safe to delete the second one and the comma followed by the `year` field, so the template of **Report** looks like something below. 
```
@techreport{|Label,|
|   `author = `{Author},
|   `title = `{Title},
|   `institution = `{Institution},
|   `note = `{Notes},
|   `number = `{Report Number},
|   `type = `{Type},
|   `month = `{Date},
|   `abstract = `{Abstract},
|   `keywords = `{Keywords},
|   `DOI = `{DOI},
|   `url = `{URL},
|   `year = `{Year}
```

# Prepare Documents

## LaTeX

Various templates can be downloaded from [here](http://www.latextemplates.com/).

### Excel2LaTeX
An efficient tool to convert excel spreadsheets to LaTeX tables. Download from [here](https://ctan.org/tex-archive/support/excel2latex) and [add](https://support.microsoft.com/en-us/office/add-or-remove-add-ins-in-excel-0af570c4-5cf3-4fa9-9b88-403625a0b460?ui=en-us&rs=en-us&ad=us) it to Excel.

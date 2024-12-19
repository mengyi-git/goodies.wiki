# Actuarial Jobs in Academia

## Where to look for?

### Sign up to the mailing lists
* Society of Actuaries [Public Listservs](https://www.soa.org/news-and-publications/listservs/list-public-listservs/)
  * Academic Listserv
  * Education & Research Section

* KU Leuven [Actuarial and Financial Mathematics Information mailing list](https://ls.kuleuven.be/cgi-bin/wa?SUBED1=AFMATH&A=1)

### Visit websites
* Professor Emiliano A. Valdez from the University of Connecticut compiles a list of academic positions on his [website](https://emiliano-valdez.scholar.uconn.edu/acadposts/). 
* American Risk and Insurance Association [job postings](https://aria.mcjobboard.net/jobs)
* American Mathematical Society [mathjobs](https://www.mathjobs.org/jobs)
  * Click [View Jobs](https://www.mathjobs.org/jobs/list) and search for the keywords, e.g. actuarial science
* Times Higher Education [job board](https://www.timeshighereducation.com/unijobs/)
* [ScholarshipDb.net](https://scholarshipdb.net/)
* Universities usually have their own websites for their job opportunities. Click [here](https://www.soa.org/Education/Resources/actuarial-colleges/actuarial-college-listings-details.aspx) for a list of universities and colleges with actuarial programs. 

<!-- a normal html comment 
## What to expect?

### Online application

### Video interview

### Onsite interview
-->

# Manage Reference

I strongly recommend managing your references in a centralised database early in your research career (e.g. after reading 10 journal articles). There is a lot of reference management software to achieve this goal. Click [here](https://en.wikipedia.org/wiki/Comparison_of_reference_management_software) for a comparison. Some popular choices are [EndNote](https://endnote.com/), [Mendeley](https://www.mendeley.com/) and [Zotero](https://www.zotero.org/). I ended up using EndNote. The software is not free, but many universities purchase the licenses for their students and staff. 

**Update** I have switched to Zotero because it is free to use without a storage subscription.

## Zotero
To integrate Zotero with [BibTeX](http://www.bibtex.org/), I recommend installing the [Better BibTeX](https://retorque.re/zotero-better-bibtex/) plugin. I changed my citation key formula to `auth.lower+year+shorttitle(1,0).lower`, so it is the same as that used by [Google Scholar](https://scholar.google.com/).

The [Better BibTeX](https://retorque.re/zotero-better-bibtex/) plugin can also scan the AUX file.

![image](https://github.com/user-attachments/assets/c580ba5e-3b60-401f-b35a-0badf9514d7c)


I use [ZotMoov](https://github.com/wileyyugioh/zotmoov), another plugin, to attach files to Zotero without using the Zotero storage. You can follow this [instruction](https://guides.lib.berkeley.edu/zotero/zotfile) to set it up.

## EndNote
EndNote works well with [BibTeX](http://www.bibtex.org/). My practice is to select all the entries in my EndNote library and export as a .txt file choosing the output style explained below. Then I copy and paste the entries in the .txt file to a .bib file to be used in my main .tex file. 

The BibTeX Export style in EndNote uses the 'RN' Record Number as the key, making it hard to reference the entry. My solution is to download the [style](https://endnote.com/style_download/bibtex-export-using-en-label-field/) that uses the Label field as the key, and then [install](https://utas.libguides.com/EndNote/Styles) the style in EndNote. 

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

## JabRef
Sometimes, say when submitting an accepted paper, you only want to include the cited references in your .bib file. My solution is to use [JabRef](https://www.jabref.org/). 

**Update** After you install the [Better BibTeX](https://retorque.re/zotero-better-bibtex/) plugin, you can also use Zotero to achieve the same goal.

* Open the .bib file in JabRef

![image](https://user-images.githubusercontent.com/40621074/93581730-e3ec5f00-f9e4-11ea-9f99-3328c9b9524c.png)

* Click `Tools` and choose `New sublibrary based on AUX file`

![image](https://user-images.githubusercontent.com/40621074/93581818-fe263d00-f9e4-11ea-9a09-8633fcde8de6.png)

* Choose the .aux file that has the same name as your .tex file and click `Parse` and then `Generate`
* Save the new library 

# Prepare Documents

## LaTeX

### Tutorial
If you are new to LaTeX, you can find some tutorials hosted by [Overleaf](https://www.overleaf.com/learn/latex/Tutorials).

### Templates
Various templates can be downloaded from [here](http://www.latextemplates.com/).

The following is a list of templates I find useful.
* [Thesis](https://www.latextemplates.com/template/masters-doctoral-thesis)
* [Presentation](https://www.latextemplates.com/template/beamer-presentation)
* [Poster](https://www.latextemplates.com/cat/conference-posters)
* [Problem Sheet](https://www.overleaf.com/latex/templates/oxford-mathematics-problem-sheet/srkrngbmqnxc): useful for preparing different versions (e.g., with and without solutions) of problem sets.

### Excel2LaTeX
An efficient tool to convert Excel spreadsheets to LaTeX tables. Download from [here](https://ctan.org/tex-archive/support/excel2latex) and [add](https://support.microsoft.com/en-us/office/add-or-remove-add-ins-in-excel-0af570c4-5cf3-4fa9-9b88-403625a0b460?ui=en-us&rs=en-us&ad=us) it to Excel.

### Packages
Popular packages for creating and enhancing tables
* [array](https://ctan.org/pkg/array): extend the options for column formats, useful for adjusting column width ([example](https://tex.stackexchange.com/questions/115668/wrapping-text-in-multicolumn)).
* [booktabs](https://ctan.org/pkg/booktabs): create professional-quality horizontal lines. Also useful for itemizing in table environment ([example](https://tex.stackexchange.com/questions/150492/how-to-use-itemize-in-table-environment)).
* [longtable](https://ctan.org/pkg/longtable?lang=en): write tables that span multiple pages ([example](https://www.overleaf.com/latex/examples/a-longtable-example/xxwzfxkxxjmc)).
* [multirow](https://ctan.org/pkg/multirow): create tabular cells spanning multiple rows.
  * Can be paired with `multicolumn` for complex table structures ([example](https://tex.stackexchange.com/questions/167366/combining-multirow-and-multicolumn)).
* [rotating](https://ctan.org/pkg/rotating): rotate tables, useful for fitting wide tables on portrait-oriented pages. 
* [threeparttable](https://ctan.org/pkg/threeparttable): create table footnotes ([example](https://tex.stackexchange.com/questions/54899/looking-for-a-style-guideline-to-put-many-references-in-a-table)).


Below is a list of more specialised packages.
* [actuarialsymbol](https://ctan.org/pkg/actuarialsymbol?lang=en): compose actuarial symbols of life contingencies and financial mathematics.
* [changes](https://ctan.org/pkg/changes?lang=en): manually markup changes of text, useful for paper revision.

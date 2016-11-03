# Welcome to the DirtyHarry ShinyApp wiki!
## Do I feel lucky?' Well, do ya, punk?
*I know what you’re thinking: 'Did he get all of the coding rigth?' Well, to tell you the truth, in all this excitement, I’ve lost track myself.... you’ve got to ask yourself one question: 'Do I feel lucky?' Well, do you, punk?*

### What is DH?
* A quick and dirty tool that map tabular data (think of spreadsheets) with different column-names into a [Darwin Core](https://github.com/gbif/ipt/wiki/DarwinCore.wiki) format. 
* Takes a spreadsheet workbook (.xlsx) with the [original data](https://github.com/andersfi/Shiny_DirtyHarry/wiki/Input-data) and [mapping and translation information](https://github.com/andersfi/Shiny_DirtyHarry/wiki/Input-mapping-and-translation-tables) and spits out a .zip archive with the data on the right format and the right columns in the right table (if you're lucky). 
* For the benefit of mankind we want data to be standardized as facilitate sharing, for the benefit of ourself we want them to be documented and structured in order to reuse them. 
* For biodiversity data, DwC is and the DwC-Archive are commonly used standards, e.g. by [GBIF](http://www.gbif.org/%22GBIF%22). We also use that internally for projects aggregating large amount of data, such the [INVAFISH](https://osf.io/xs97g/wiki/home/%22INVAFISH%22) project. However, data are not collected in this way, for many reasons. Some of them are actually quite good, such that quickly noting down results in a messy field/lab situation requires the use of codes and abbreviations. Each researcher, lab or institution tend to have their own way of doing this and DH is an attempt to make a tool that quickly can batch transform files with similar structure. 

### What it is not!
* This is not a data cleaning tool. Field values are parsed raw or translated, but without any sort of quality check. * Input data must be clean with line one being the header line and all fields supposed to be numeric and integers containing numeric and integers values etc. 
* If you are lucky, straight out errors in the input data will throw back errors and warning messages, or will cause the tool to happily crash. If you're not, errors are passed on to the output data and haunt mankind for eternity.
* Data quality check functionality may be included later if we decide that this tool is remotely resembling something useful. 

### Notes about current version
 
* Current implementation (version < 1.0) uses only the NOFA (NOrdic Freshwater Atlas) database structure and vocabulary as source for mapping terms and their placement into right tables. The logic is that we prefer to filter and store the data throughout a SQL database before either using them ourself, or publishing to the world through [GBIFs IPT](http://www.gbif.org/ipt) (long list of probably not very sound arguments for this that not is repeated here). 


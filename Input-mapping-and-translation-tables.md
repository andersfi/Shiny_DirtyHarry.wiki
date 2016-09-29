### Input mapping table requirements
A mapping table consist of five columns describing the term of the input data, what DwC term it should be mapped into, and possible translations and translation functions to apply. 

|source_term|destination_table|destination_term|translation_function|translation|
|---------------|--------------|----------------|-------------|-------------------|
|The column name as in the original data|The the table the data should be mapped to|The DwC term the data should be mapped to| The name of a translation function as described below. If this field is left blanc, the data are passed on raw (i.e. untransformed) to the output file| A string describing the translation function as described below|


### Translation function
|Function | Explanation |
|-------------------------------|-----------------------------------------------------------|
|| (left blanc) copies the original raw value of the column given in input_data_term into the new column given in in the column dwc_term|
|translate|Takes as input either a pipe separated list of replacements of the form ORIGINAL VALUE.1=REPLACEMENT VALUE.1&#124;ORIGINAL VALUE.2=REPLACEMENT VALUE.2, or a reference to a .csv file with replacements in tabular format. Indicate this by writing "translation_table.csv" in the tranlstion_function field. This file must consist of three columns named "destination_term" giving the name of the term mapped to, the original value and the translated value. Note, if the input consist of several variables the ORIGINAL VALUE must be given as a underscore (_) separated list of type value.column.1_value.column.2.|conditional_numeric_translation|the function "conditional_numeric_translation" takes as input a ifelse statement in R format. Note that character replacements must be in single quotes (i.e. ' instead of ") in order to make the internal R parsing to work properly - one of life's great mysteries. |
|fill_column_using| Fills all records in the new column with the text string given in translation|
|paste_values| Takes as input a column, or a pipe separated list of columns, that will be pasted into the new column. In case of multiple columns the output is a pipe separated list of values from the original columns. Additional arguments can be "prefix=SOME TEXT" or suffix=SOME TEXT" putting a fixed text string in front or back of the pasted values.| 
|generateUUID| generates and UUID to be used as ID field, based upon a column mapped to either "occurrenceID or "eventID" and unique across the respective input data tables.|
|xl_date_translate|Input values given as date formated spreadsheet cells are really only numbers (julian dates). To get this number into a data one have to assume a starting date. MS XL run on windows platform (also tested for LibreOffice Calc and gnumeric on ubuntu) assumes 1899-12-30 as the date of origin. This function simply tranform this number into a ISO formated date string. Warning - if you are on Mac rumors say that you have to readjust your dates one or two days backwards, or simply come up with a more inteligent way of handling your data (e.g. year,month,day format)|

### Input translation table requirements
A translation table consist of four columns describing the translation of data (i.e. using the "translate"" function), the usage of this is optional and are indicaded by setting translation_function field for the specific term to be translation_table. It's intended as a convinience tool where there are large lists of translation, e.g. species names or sampling protocols.   

|destination_term|source_table|orginal_value|translated_value|translation|
|---------------|--------------|----------------|-------------|-------------------|
|The column name the translation should map to|The column name the translation should map from (optional, this column does not do anything at the moment, but is good to have as a visual check)|the original|The orignal value as written in the input data| the value that the orginal value should be converted to|

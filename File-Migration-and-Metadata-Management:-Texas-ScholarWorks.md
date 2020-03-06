## Introduction and Project Overview
[Texas ScholarWorks (TSW)](https://repositories.lib.utexas.edu/) is a platform utilized by the University of Texas Libraries, where affiliates of the university may create communities and collections to serve as online repositories for their research products. Looking to archive some 40+ years worth of research products in various forms (including but not limited to articles, unpublished reports, electronic book files, and presentations), the Institute of Classical Archaeology created a community within Texas ScholarWorks for the archival of such data.
 
Prior to migration, the files lived on a departmental server. There were an estimated 930 GB of data flagged for potential migration and archival in a preliminary inventory of the server. Data was initially flagged for potential upload to TSW on the basis of folders separated by data type on an institutional server. This data was very messy and included many files that were not chosen for TSW. In the end, only about 1,000 files were staged for upload to TSW. These files represented 153 distinct research products. 

Due to the large size of the collection, a batch upload of materials to TSW was determined necessary. The process for batch uploading research products to the Texas ScholarWorks repository was researched, and an assistant at the Libraries was consulted on their preferred format for metadata `.CSV` files. A workflow was then determined for the migration of files from the server to a University of Texas enterprise Box account. [UT Box](https://utbox.utexas.edu/) is a cloud content-management service which offers sharing and syncing capabilities in addition to storage.

For more about the UT Library's batch upload process to Texas ScholarWorks, see [Batch Processes for Faculty Work](https://repositories.lib.utexas.edu/handle/2152/37795) by librarian Gilbert Borrego.

## Workflow for migration of research products.

### Inventory
Lists of the records on the server were created via Unix commands and the data cleaned using OpenRefine. The resulting CSVs were then turned into collaborative Google Sheets to be shared among project participants. These sheets included criteria for tracking the metadata collection, migration to Box, export to TSW, and deletion of original files on the server. These inventory sheets were continuously updated through the course of the processing.

### Metadata collection
A `.TXT` template for the collection of metadata attributes was established and used to create a separate metadata `.TXT` file for each record in the TSW collection. These templates made use of Dublin Core schema and were designed for import to `.CSV` files formatted for later bulk upload by the Libraries. Separate `.TXT` files were created for each record rather than directly inputting attributes into a `.CSV` for ease of editing, version control, and the ability to later archive stable `.TXT` files with their associated documents.

## File migration 
Migration from the departmental server to Box was necessary for several reasons:

* Files stored on Box could be easily shared with colleagues at the Library who would be performing the file uploads.

* The desktop sync functionality made it possible to create a linked `.CSV` that would automatically import metadata from the most recent files into a format compatible with the Library’s batch upload process.

* The departmental server storage allocation was nearly at capacity, and migrating these files to a cloud-based system with virtually unlimited storage available freed up valuable space.

Working on a file-by-file basis, separate folders were created on Box for each research project and named according to departmentally established conventions. Files were then uploaded from the server, conventionally renamed, and descriptions added for ease of identification. Metadata `.TXT` files, rather than being stored with the associated product files, were stored in a dedicated folder, with a Box Bookmark added to the appropriate product folder instead. This was necessary for the creation of a metadata `.CSV` for the Libraries. The `.CSV` was created from data synced from Box, which unfortunately only has the capability of syncing full folders rather than individual files. Bookmarks were created rather than simply copying the files to multiple locations to limit any changes made to one master file that would be linked to the `.CSV`.

## Syncing and consolidating metadata

Storing all metadata files in one dedicated folder, rather than in their respective product folders, was necessary due to limitations with the linked `.CSV` query functionality. In theory, it would have been possible to set the entire TSW collection on Box to sync to a desktop, and then used the top-level directory as the target for the queries. However, while attempting to create a `.CSV` in Microsoft Excel (2016), it was discovered that the queries were unable to extract the file data in the files were stored in multiple directories.

Once the dedicated metadata Box folder was synced to desktop, it was possible to create a linked `.CSV` in Excel following these directions:

1. Open Excel, and select *Data > New Query > From File > From Folder*. Select the synced metadata folder populated with `.TXT` files.

2. Choose the option to *Combine & Edit*. This will expand the binaries from the folder-level directory and query the data inside each folder. Set the delimitation and hit *OK*.

3. The Power Query Editor should open. At this point, the binaries have been expanded, but in a way that lists all extracted metadata attributes in a long list along the y-axis, rather than separated out into the Dublin Core schema along the X-axis. This can be fixed by changing the query steps and Excel coding.

4. First, delete these steps (from bottom to top):
```
Changed type
Expanded Table Column 1
Removed Other Columns 1
Renamed Columns 1
```

5. Go to *Home > Choose Columns* and select *Transform File from Folder* only.

6. Rename the resulting column to “Data,” then open the Advanced Editor. Make the following changes to the Excel code:

* Delete the last 2 lines
* Add a comma at the end of the new last step (`#Renamed Columns`)
* Copy and paste the following code after the last step:

```
splitByDelim = Table.TransformColumns(#"Renamed Columns",
    	{"Data", each Table.SplitColumn(_, "Column1", Splitter.SplitTextByDelimiter(">", QuoteStyle.Csv),
        	{"FieldName", "Value"}), type table}),
	fieldnameSorted = Table.TransformColumns(splitByDelim,
    	{"Data", each Table.Sort(_, {{"FieldName", Order.Ascending}}), type table}),
	tablesTransposed = Table.TransformColumns(fieldnameSorted,
    	{"Data", each Table.Transpose(_), type table}),
	headersPromoted = Table.TransformColumns(tablesTransposed,
    	{"Data", each Table.PromoteHeaders(_, [PromoteAllScalars=true]), type table}),
	nbDataColumns = Table.AddColumn(headersPromoted, "NbDataColumns",
    	each Table.ColumnCount(_[Data]), Int64.Type),
	firstPosOfMaxNbDataCols = List.PositionOf(nbDataColumns[NbDataColumns],
    	List.Max(nbDataColumns[NbDataColumns]), Occurrence.First),
	tablesColumnNames = Table.ColumnNames(headersPromoted[Data]{firstPosOfMaxNbDataCols}),
	#"Expanded Data" = Table.ExpandTableColumn(headersPromoted, "Data",
    	tablesColumnNames, tablesColumnNames)
in
	#"Expanded Data"
```

7. Load the data. Attributes from each files should be listed out under their corresponding Dublin Core elements. Refresh the document to continue updates of the changes made to the files in the synced Box folder.

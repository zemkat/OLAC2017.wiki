# Manipulating Data in OpenRefine

## Importing data
* MARC
* Excel/CSV
* XML

_Reformatting XML_
1. Facet by blank.
1. Remove matching rows.
1. Remove/Reorder Columns.

## Faceting
* Facet by Text
* Common facets	
* Custom Facets
* Delete faceted rows

## Adding columns
* New data
* Derived data “based on”

## Editing data
* Tranformations
* Common transforms
* Custom transforms

## Data Analysis example: Analyzing large data sets

_Scenario:_ Analyzing and cleaning data for over million items records to identify in-scope items for OCLC’s Sustainable Collections Services to input into [Green Glass](https://www.oclc.org/support/training/portfolios/library-management/sustainable-collections/tutorials/promo-what-is-greenglass.en.html) as part of FSU becoming a Retention Partner of the Eastern Academic Scholar’s Trust [(EAST)](https://eastlibraries.org ).

**Overall Workflow**

1.	An item report was run in ExLibris Aleph client Services outputting as XML.
2.	XSLT was used to parse out only needed data elements outputting as delimited text. (xml2csv_item_reports.xsl)
3.	The CSV was loaded into OpenRefine for editing.

**Increasing memory allocations**
1.	oXygen. Setting a Java Virtual Machine Parameter when Launching Oxygen XML Editor
<https://www.oxygenxml.com/doc/versions/19.1/ug-editor/topics/set-parameter-in-startup-script.html>
2.	OpenRefine. FAQ: Allocate More Memory <https://github.com/OpenRefine/OpenRefine/wiki/FAQ:-Allocate-More-Memory>

What follows are procedural notes for identifying in-scoe items.

**Editing Item Data **
1.	Open the TXT file in OpenRefine.
2.	Sort by **Item_Num**.
3.	Sort permanently.
4.	In **BIB_Num** column transform using this GREL: `if (value == '0',"",value)`.
5.	In **BIB_Num** column transform to **Fill down**.
6.	Add a column for **Multiple_ Bib** based on **Bib_No** keeping that column’s values:
    1.	Facet **Multiple_ Bib** by duplicates.
    1.	Select true then **Transform** blank cells to `“yes”`.
    1.	Close that facet, then re-facet for GREL `value != "yes"`.
    1.	Select true then **Transform** blank cells to `“no”`.
7.	Add a column for **In-Scope**.
8.	Facet by **Location**.
9.	Copy names for FSU Remote Storages and paste into the Collection cell.
10.	Rename FSU Remote Storages to FSU Strozier Library.
11.	Examine any values that are not locations and fix if possible.
12.	Select locations not in scope.
13.	**Transform** blank **In-Scope** cells to `“no”`.
14.	**Facet** **In-Scope** by **Customized Facets/Facet by Blank**.
15.	Choose `true`. (Leave this facet open and selected).
16.	**Facet** by **Location**.
17.	**Facet** by **Collection**.
18.	Choose each **Location** and then **Collection** to convert display to term.
    1.	For example, for Strozier Library, blank is General Collection
19.	If **Collection** is out of scope, **Transform** blank **In-Scope** cells to `“no”`.
20.	**Facet** by **Item Processing Status**.
21.	If **Item Processing Status** is out of scope, **Transform** blank **In-Scope** cells to `“no”`.
22.	**Facet** by **Item Sort Type**.
23.	If **Item Sort Type** is out of scope, **Transform** blank **In-Scope** cells to `“no”` Facet by **Item Sort Type**.
24.	**Facet** by **Bib Format Type**.
25.	If **Bib Format Type** is out of scope, **Transform** blank **In-Scope** cells to `“no”`.
26.	**Facet** by **Temp Location**.
27.	If **Temp Location** is `“yes”`, **Transform** blank In-Scope cells to `“no”`.
28.	Add a column for **Description** based on **Volume No**; keep same values.
29.	**Facet** by **In-Scope**, choose `“yes”`.
30.	**Facet** by **Volume No**:
    1.	Sort **Volume No** facet by **count**.
    1.	Criteria for editing:
        1.	If **Volume No** really is a **Description** for the print labels (e.g. %), select that **Volume No** facet then **Transform** to `“”`. Keep the description in case it is needed for matching to the call number.
        1.	If **Volume No** is a Description for something out of scope (e.g. CD Accompanying Book, map, media). 
            1.	Transform In-Scope cells to `“no”`. Keep potential language material accompanying materials, such as portfolio.
            1.	_Note:_ The facet disappears because **In-Scope** cells are now set to `“no”` where the **In-Scope** facet `“yes”` is selected.
    1.	Scan the text for patterns to add another layer of facets using GREL for **Customized facets**.
        1.	First example: Custom Facet by `value.startsWith(‘c’)`.
            1.	Select `True` then **Facet by Text**.
            2.	Scan to confirm the facet retrieves what was expected.
            3.	With `True` still selected, transform to `“”` then close the facet.
        1.	Second example: Custom Facet by `value.contains(‘cop.’)` to find text in the pattern of “v.1 cop.1”
            1.	Select `True` then **Facet by Text**.
            2.	Scan to confirm the facet retrieves what was expected.
            3.	With `True` still selected, **Transform** with this GREL: `value.replace(/\scop\.[\d]{1}/,"")` to any facet with `cop.[any number]`.
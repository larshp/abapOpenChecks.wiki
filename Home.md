abapOpenChecks is a collection of checks for [SAP Code Inspector](http://wiki.scn.sap.com/wiki/display/ABAP/Code+Inspector). The checks can be customized to match your scenario and requirements, some checks might not be applicable for your applications.

Do note that some checks might give wrong results or be [[very slow|Performance]], submit an issue if you find an error, pull requests are also welcome.

## Installation
Install using [abapGit](http://www.abapgit.org), or copy the source code manually into your system. Installing via abapGit requires an empty package to be created use eg. $AOC

## SCI setup
- Activate checks in transaction SCI(Goto -> Management Of -> Tests)
- Configure check variant

## Updating
Run abapGit, click "pull". Note that the option will only show up if new code has been added to the repository.

Or click "import zip" if using the offline project feature in abapGit.

## Uninstall
Run abapGit, click "uninstall".

## Bugs/Questions/Feature requests
Please create a [new issue](https://github.com/larshp/abapOpenChecks/issues). Make sure to look into the ABAP unit tests for the check, it might clarify some issues.

## Checks
* [[CHECK_01 - IF in IF|ZCL_AOC_CHECK_01]]
* [[CHECK_02 - EXIT or CHECK outside of loop|ZCL_AOC_CHECK_02]]
* [[CHECK_03 - Wrong use of TRY-CATCH|ZCL_AOC_CHECK_03]]
* [[CHECK_04 - Line length|ZCL_AOC_CHECK_04]]
* [[CHECK_05 - 7 bit ASCII|ZCL_AOC_CHECK_05]]
* [[CHECK_06 - Check for use of pretty printer|ZCL_AOC_CHECK_06]]
* [[CHECK_07 - Functional writing style for CALL METHOD|ZCL_AOC_CHECK_07]]
* [[CHECK_08 - Obsolete statement|ZCL_AOC_CHECK_08]]
* [[CHECK_09 - Tab instead of spaces|ZCL_AOC_CHECK_09]]
* [[CHECK_10 - Use icon_ constants|ZCL_AOC_CHECK_10]]
* [[CHECK_11 - Max one statement per line|ZCL_AOC_CHECK_11]]
* [[CHECK_12 - Specify SORT order|ZCL_AOC_CHECK_12]]
* [[CHECK_13 - Sequential blank lines|ZCL_AOC_CHECK_13]]
* [[CHECK_14 - Commented code|ZCL_AOC_CHECK_14]]
* [[CHECK_15 - Kernel CALL|ZCL_AOC_CHECK_15]]
* [[CHECK_16 - Line contains only "." or ")."|ZCL_AOC_CHECK_16]]
* [[CHECK_17 - Definitions in top of routine|ZCL_AOC_CHECK_17]]
* [[CHECK_18 - Empty branch|ZCL_AOC_CHECK_18]]
* [[CHECK_19 - Use LINE OF|ZCL_AOC_CHECK_19]]
* [[CHECK_20 - Bad indentation|ZCL_AOC_CHECK_20]]
* [[CHECK_21 - Unused FORM parameter|ZCL_AOC_CHECK_21]]
* [[CHECK_22 - Conditions contain identical code|ZCL_AOC_CHECK_22]]
* [[CHECK_23 - Chained Statements|ZCL_AOC_CHECK_23]]
* [[CHECK_24 - Identical code blocks|ZCL_AOC_CHECK_24]]
* [[CHECK_25 - Selection screen data not referenced statically|ZCL_AOC_CHECK_25]]
* [[CHECK_26 - No direct changes to standard tables|ZCL_AOC_CHECK_26]]
* [[CHECK_27 - Last statement is obsolete|ZCL_AOC_CHECK_27]]
* [[CHECK_28 - Space before . or ,|ZCL_AOC_CHECK_28]]
* [[CHECK_29 - Naming, Local test classes|ZCL_AOC_CHECK_29]]
* [[CHECK_30 - EXPORTING can be omitted|ZCL_AOC_CHECK_30]]
* [[CHECK_31 - Extended Program Check, Filterable|ZCL_AOC_CHECK_31]]
* [[CHECK_32 - Database access|ZCL_AOC_CHECK_32]]
* [[CHECK_33 - Append structure field names|ZCL_AOC_CHECK_33]]
* [[CHECK_34 - Large WHEN construct|ZCL_AOC_CHECK_34]]
* [[CHECK_35 - Message not in use|ZCL_AOC_CHECK_35]]
* [[CHECK_36 - Exception text not in use|ZCL_AOC_CHECK_36]]
* [[CHECK_37 - Define message texts in SE91|ZCL_AOC_CHECK_37]]
* [[CHECK_38 - Avoid use of SELECT-ENDSELECT|ZCL_AOC_CHECK_38]]
* [[CHECK_39 - Smartforms global definitions naming conventions|ZCL_AOC_CHECK_39]]
* [[CHECK_40 - Check SY-SUBRC|ZCL_AOC_CHECK_40]]
* [[CHECK_41 - Empty line in statement|ZCL_AOC_CHECK_41]]
* [[CHECK_42 - Identical WHEN code|ZCL_AOC_CHECK_42]]
* [[CHECK_43 - Parameter name can be omitted|ZCL_AOC_CHECK_43]]
* [[CHECK_44 - EXPORTING can be changed to RETURNING|ZCL_AOC_CHECK_44]]
* [[CHECK_45 - Use expressions|ZCL_AOC_CHECK_45]]
* [[CHECK_46 - Shadowed variable|ZCL_AOC_CHECK_46]]
* [[CHECK_47 - RFC call error handling|ZCL_AOC_CHECK_47]]
* [[CHECK_48 - Internal tables|ZCL_AOC_CHECK_48]]
* [[CHECK_49 - Double space|ZCL_AOC_CHECK_49]]
* [[CHECK_50 - ASSERT and unit test ASSERT|ZCL_AOC_CHECK_50]]
* [[CHECK_51 - Open SQL - Escape host variables|ZCL_AOC_CHECK_51]]
* [[CHECK_52 - Pragma placement|ZCL_AOC_CHECK_52]]
* [[CHECK_53 - Function module recommendations|ZCL_AOC_CHECK_53]]
* [[CHECK_54 - CALL TRANSACTION authority check|ZCL_AOC_CHECK_54]]
* [[CHECK_55 - Statements can be chained|ZCL_AOC_CHECK_55]]
* [[CHECK_56 - Method parameters|ZCL_AOC_CHECK_56]]
* [[CHECK_57 - MESSAGE or list processing in global classes|ZCL_AOC_CHECK_57]]
* [[CHECK_58 - Method or constant not referenced statically|ZCL_AOC_CHECK_58]]
* [[CHECK_59 - Logical expression structure|ZCL_AOC_CHECK_59]]
* [[CHECK_60 - Concatenation of string templates|ZCL_AOC_CHECK_60]]
* [[CHECK_61 - WIP|ZCL_AOC_CHECK_61]]
* [[CHECK_62 - LOOP simplification/performance|ZCL_AOC_CHECK_62]]
* [[CHECK_63 - ABAP Doc - Check parameter consistency|ZCL_AOC_CHECK_63]]
* [[CHECK_64 - Unit test not covering class|ZCL_AOC_CHECK_64]]

## Utilities
* [[ZAOC_CLONES|ZAOC_CLONES]] Find cloned methods
* [[ZAOC_PERFORMANCE|ZAOC_PERFORMANCE]] Performance Test
* [[ZAOC_OPEN_TRANSPORT|ZAOC_OPEN_TRANSPORT]] Errors in open transports
* [[ZAOC_DATE_ANALYSIS|ZAOC_DATE_ANALYSIS]] Date Analysis
* [[ZAOC_CLEARANCE|ZAOC_CLEARANCE]]
* [[ZAOC_LINE_LENGTH|ZAOC_LINE_LENGTH]]
* [[ZAOC_LINES_TREE|ZAOC_LINES_TREE]]
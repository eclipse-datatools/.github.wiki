

DTP 1.0 Useful Bugzilla Queries
===============================

← [Back to DTP Main Page](./Data_Tools_Platform_Project "Data Tools Platform Project")

Contents
--------

*   [1 Bugs by Target Milestone](#Bugs-by-Target-Milestone)
*   [2 Other Useful Queries](#Other-Useful-Queries)
    *   [2.1 Unprocessed Bugs](#Unprocessed-Bugs)
    *   [2.2 Bugs Older Than 6 Months](#Bugs-Older-Than-6-Months)
    *   [2.3 Bugs Older Than 6 Months and Unprocessed](#Bugs-Older-Than-6-Months-and-Unprocessed)
    *   [2.4 Severity Equal To or Greater than 'Major'](#Severity-Equal-To-or-Greater-than-.27Major.27)
    *   [2.5 Bugs without a Target Milestone Set](#Bugs-without-a-Target-Milestone-Set)
    *   [2.6 Enhancements for DTP 1.0](#Enhancements-for-DTP-1.0)
    *   [2.7 Remaining Bugs for DTP 1.0](#Remaining-Bugs-for-DTP-1.0)

Bugs by Target Milestone
------------------------

At the end of the [DTP 1.0 Project Plan](https://www.eclipse.org/datatools/pmc/project_plans/dtp_1_0_project_plan.html), a number of queries for finding open and closed bugs for each DTP 1.0 target milestone is listed. Only present and future milestones should have bugs open, and all past milestones should return only closed bugs. If you notice any bugs open against previous target milestones, please notify [dtp-dev@eclipse.org](mailto:dtp-dev@eclipse.org) to alert committers of this oversight.

Other Useful Queries
--------------------

### Unprocessed Bugs

According to the [DTP Development Guidelines](./DTP_Development_Guidelines "DTP Development Guidelines"), project leads should ensure that new bugs are processed as soon as possible. The following [query](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=UNCONFIRMED&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&emailassigned_to1=1&emailtype1=substring&email1=@eclipse.org&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) displays a list of all DTP bugs that have yet to be processed.

### Bugs Older Than 6 Months

This [query](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=UNCONFIRMED&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&emailtype1=substring&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=2005-01-01&chfieldto=2006-04-30&chfield=%5BBug+creation%5D&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) lists open bugs older than 6 months on 11/1/06.

### Bugs Older Than 6 Months and Unprocessed

And here's [the list](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=UNCONFIRMED&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&emailassigned_to1=1&emailtype1=substring&email1=@eclipse.org&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=2005-01-01&chfieldto=2006-04-30&chfield=%5BBug+creation%5D&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) of open bugs older than 6 months and still unprocessed.

### Severity Equal To or Greater than 'Major'

This [query](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=UNCONFIRMED&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&bug_severity=blocker&bug_severity=critical&bug_severity=major&emailtype1=substring&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) lists open bugs with a severity of blocker, critical, or major.

### Bugs without a Target Milestone Set

For planning purposes, every bug should be given a target milestone when processed. [Here's a query](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&target_milestone=---&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=UNCONFIRMED&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&emailtype1=substring&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) that lists all the open DTP bugs without a target milestone.

### Enhancements for DTP 1.0

What enhancements were added to DTP 1.0? [This query](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&target_milestone=1.0&target_milestone=1.0M1&target_milestone=1.0M2&target_milestone=1.0M3&target_milestone=1.0RC0&target_milestone=1.0RC1&target_milestone=1.0RC2&target_milestone=1.0RC3&target_milestone=1.0RC4&target_milestone=1.0RC5&target_milestone=1.0RC6&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_severity=enhancement&emailtype1=substring&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) gives the answer.

### Remaining Bugs for DTP 1.0

[This query](https://bugs.eclipse.org/bugs/buglist.cgi?query_format=advanced&short_desc_type=allwordssubstr&short_desc=&classification=DataTools&target_milestone=1.0&target_milestone=1.0M1&target_milestone=1.0M2&target_milestone=1.0M3&target_milestone=1.0RC0&target_milestone=1.0RC1&target_milestone=1.0RC2&target_milestone=1.0RC3&target_milestone=1.0RC4&target_milestone=1.0RC5&target_milestone=1.0RC6&long_desc_type=allwordssubstr&long_desc=&bug_file_loc_type=allwordssubstr&bug_file_loc=&status_whiteboard_type=allwordssubstr&status_whiteboard=&keywords_type=allwords&keywords=&bug_status=NEW&bug_status=ASSIGNED&emailtype1=substring&email1=&emailtype2=substring&email2=&bugidtype=include&bug_id=&votes=&chfieldfrom=&chfieldto=Now&chfieldvalue=&cmdtype=doit&order=Reuse+same+sort+as+last+time&field0-0-0=noop&type0-0-0=noop&value0-0-0=) produces a list of all bugs open against DTP 1.0.


(Migrated from [https://wiki.eclipse.org/DTP_1.0_Useful_Bugzilla_Queries](https://wiki.eclipse.org/DTP_1.0_Useful_Bugzilla_Queries)

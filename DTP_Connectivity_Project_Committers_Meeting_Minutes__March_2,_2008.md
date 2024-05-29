

DTP Connectivity Project Committers Meeting Minutes: March 2, 2008
==================================================================

← [Back to DTP Connectivity Project Committers' Meeting Page](./DTP_Connectivity_Project_Committers_Meeting "DTP Connectivity Project Committers Meeting")

Contents
--------

*   [1 Attendees](#Attendees)
*   [2 Regrets](#Regrets)
*   [3 Agenda](#Agenda)
*   [4 Minutes](#Minutes)
*   [5 Action Items](#Action-Items)

Attendees
---------

*   Brian Fitzpatrick
*   Linda Chan
*   Larry Dunnell

Regrets
-------

Agenda
------

*   Status
*   JNDI work
*   Open discussion

Minutes
-------

*   BIRT/ODA handles it like this...
*   if it can find a JNDI-based connection, it uses it, but if not, it creates a warning and then falls back to the JDBC connection
*   Possibilities
    *   extra properties just added to existing profiles or new profile
    *   might be better to spin off to make it easier to see whether a connection comes from the JNDI pool vs. a new connection
    *   possibly create a separate JNDI connection profile that gathers the necessary properties and creates (via a different connection factory) a JDBC connection from the pool

Action Items
------------


(Migrated from [https://wiki.eclipse.org/DTP_Connectivity_Project_Committers_Meeting_Minutes:_March_2,_2008](https://wiki.eclipse.org/DTP_Connectivity_Project_Committers_Meeting_Minutes:_March_2,_2008)

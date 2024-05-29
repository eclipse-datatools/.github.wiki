

DTP PMC and Project Lead Meeting Minutes: January 26, 2009
==========================================================

← [Back to DTP PMC and Project Lead Meeting page](./DTP_Project_Lead_Meeting "DTP PMC and Project Lead Meeting")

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
*   Hung Hsi
*   John Graham
*   Brian Payton
*   Emily Kapner

Regrets
-------

*   Hemant Kolwalkar
*   Larry Dunnell

Agenda
------

*   Deadlines coming fast
    *   1.6.2
        *   1.6.2 RC1 I-Build on January 30, 2009 SH time -- anything after that and before the RC2 build requires team lead approval for checkin
        *   1.6.2 RC2 I-Build on February 6, 2009 SH time -- anything after that requires PMC approval
        *   Though we would like to have our final RC3 candidate build ready by February 13, we can perform builds as late as February 20th to be ready for EPP packaging on February 23rd. We would prefer to have a RC3 candidate done by February 17th at the latest, but can build (if a critical, showstopper bug appears) as late as February 20th.
    *   1.7 (Galileo)
        *   1.7 M5 I-Build on January 27, 2009 SH time -- then we enter a test& fix phase until Monday February 2, 2009 SH time
        *   Nightly builds continue, so any fixes for broken things need to be delivered -- hold off on post-M5 deliveries until February 6, 2009 SH time

*   There are still 15 bugs in the 1.6.2 list that should be dispositioned... Running out of time for 1.6.2 -- bump to future or Galileo please [\[Here's the query.](http://tinyurl.com/9hcx8q)\]

*   New and Noteworthy reminder - nobody has anything that's been added to Galileo so far that's noteworthy? We don't have much so far... [DTP\_1.7\_M5\_New\_and_Noteworthy](./DTP_1.7_M5_New_and_Noteworthy)

*   On the cross-project-issues-dev mailing list, a recent thread on "com.ibm.icu requirement" describes that the com.ibm.icu bundle should be included using the "Import-Package" directives instead of "Require-Bundle". Most, if not all, of the DTP plugins have been using "Require-Bundle" for ICU. Should we change all our plugin manifests to use "Import-Package" instead? (You can see the thread on the cross-projects list here: [http://dev.eclipse.org/mhonarc/lists/cross-project-issues-dev/msg02947.html](http://dev.eclipse.org/mhonarc/lists/cross-project-issues-dev/msg02947.html))

*   \[Weekly Nag\] We are back up to ~22 bugs with no target milestone set that need to be dispositioned. Please keep at this list daily if at all possible. [\[Here's the query.](http://tinyurl.com/6robrj)\]

*   Open discussion

Minutes
-------

Action Items
------------


(Migrated from [https://wiki.eclipse.org/DTP_PMC_and_Project_Lead_Meeting_Minutes:_January_26,_2009](https://wiki.eclipse.org/DTP_PMC_and_Project_Lead_Meeting_Minutes:_January_26,_2009)

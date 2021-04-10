# Sprint 4 Overview
In this sprint, we will be focusing on feature testing. The features we will implement will be..

Product Owner: Elias Shaeffer
Scrum Master: Nam Le
Scribe: Mahmood Asad
Functional Testing Goat: Zeshan Ahmed
UI Lead: Santhosh

## Team Capacity
We believe our team's capacity for Sprint 4 is 62 Story Points

## Resources Needed
- pylint
- Outside jquery for calendar

## Burndown Chart
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Burndown_Sprint4.png?token=AQXGL4HMDU4INFNJP3CKF33API3ZG)
As you can see, many features were left at the end to complete/merge, but we managed to get it all done. There was an issue with one story that prevented its completion. We were unable to download the outlook calendar events as a csv so couldn't parse one. Therefore the 'Upload Existing Event' issue was impossible to complete.

## Code Coverage
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Code_Coverage_Sprint4.png?token=AQXGL4DL3FADHAQ5HZSGKMLAPI32G)

## Features Completed
### We added new and better filters for admin, so they can easily filter users by category.
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/New_Filters.png?token=AQXGL4G2MVL5RF5LMXGJCIDAPI34U)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Filter_Expanded.png?token=AQXGL4CUDPFCITBTWO6JNIDAPI4XS)
### A new announcement feature so that Admins can make sure Allies never miss an event/ can receive updates.
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Admin_Announcement.png?token=AQXGL4CETTGTKLW33JFESQDAPI3WO)
### Ally View of announcements (notice create announcement is not there)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Allies_View_Announcement.png?token=AQXGL4DLYTKUFPXAP42BI7DAPI3W6)
### Better Ally Profile Editing for Admin/Ally. Here is Admin View of edit allies:
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Admin_AllyEditing.png?token=AQXGL4FCGFGWBRUSGX5AE6LAPI3VU)
### Here is the Allies view:
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/AllyEditProfile_1.png?token=AQXGL4ANRKCIADQTUPYUBDLAPI3XO)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/AllyEditProfile_2.png?token=AQXGL4FYBVSVKPGESQK6RHLAPI3X4)
Notice that the email is greyed out - that is because it would defeat the purpose of verifying their email. They can also choose to change their answer to the information release question while the admins cannot.
### We added a calendar Feature so that Admins and allies can view events. Allies can only see events that are relevant to them (one of their categories was selected when the event was created)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Calendar.png?token=AQXGL4FT7TQNGUIB2PDKAJTAPI3ZW)
### Pop-up when an event is selected. We plan on implementing The edit and delete event in a future sprint
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Event_Popup.png?token=AQXGL4D7HK5ZVEGFI2ICOTLAPI6JW)
### Ally pop-up, we plan on implementing the sign-up button later so admins can track who attended what event.
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Ally_Sign-up_Calendar.png?token=AQXGL4DDIXUMC44SA5WFWZDAPI6BS)
### New Filters added to create event for the year of student
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/New_Event_filters.png?token=AQXGL4EIALZZRXCYQACYKF3API34E)
### Created a dynamically generated analytics page with charts displaying students per category, per class, and how many of each user type signed up per year for the last 10 years:
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Analytics.png?token=AQXGL4APW4TWN25GKYJYROTAPI3YS)
### Hovering over areas in Chart shows more information
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Chart_with_Hover.png?token=AQXGL4CNZ2WC34DWRD2IH3LAPI7NM)
### Finally we implemented pylint so that we can integrate it into our CI/CD pipeline to improve our code quality
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Linters.png?token=AQXGL4CWYN2WW7D5WTT35A3API33E)

## Meeting Minutes

- [2021-03-27 Sprint 4 Kickoff Meeting](https://github.com/UIOWAjohnsonhj/001_SEP2021/wiki/01_MeetingMinutes)
- [2021-04-09 Sprint 4 Retrospective](https://github.com/UIOWAjohnsonhj/001_SEP2021/wiki/Sprint4_Retrospective)


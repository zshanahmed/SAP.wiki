# Sprint 5 Overview
In this sprint, we will be focusing on events feature, improvising signup and UI and making changes to existing features as per the customer needs

Product Owner: Elias Shaeffer
Scrum Master: Asad
Scribe: Nam
Functional Testing Goat: Santhosh
UI Lead: Zeeshan

## Team Capacity
We believe our team's capacity for Sprint 4 is 69 Story Points

## Resources Needed
- AWS s3/ Azure blob
- Background service to send email- celery, rabbitmq (kafka)
- linters

## Burndown Chart
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Burndown_Sprint5.png?token=AQXGL4HBER7PMVTXEPLE6YDARSKOY)
We bit off a bit more than we could choose with this sprint. Many of our team members were extremely busy and didn't have time to work on everything.

## Code Coverage
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Coverage_Sprint5.png?token=AQXGL4GUYNY3KINPOYQCT4DARSKL2)
Our code coverage was lower because of some overly-specific test cases that we didn't have time to implement. We plan on excluding lines in the future.

## Sprints Velocity
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/sprint_velocity.png?token=AQXGL4FE35TDTAB764JC76LARSKSY)
Our sprint velocity was on track to exceed last time, but there was really too much to do.

## Features/ Enhancements implemented
### Visual Enhancements
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/new_sidebar.png?token=AQXGL4GV5OK35TCZJBEIOC3ARSLAA)
We replaced the IBA logo with a science alliance logo. We also gave the sidebar a nice dark color to contrast better with its text.

### Viewing Ally Events
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/view_ally_events.png?token=AQXGL4CPDY2PS46PUF5CP73ARSLI4)
A new table that can be reached from view ally profile that shows the events attended by allies

### Editing Ally Categories
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/Edit_categories.png?token=AQXGL4CDTHGHOR6WXGFBUH3ARSLOM)
Editing of allies' categories for admin and the corresponding ally account

### Improved view ally info
This was done by making admin/ally view profile different and by making grad/staff/faculty view the same

### Ally Event options implemented
Edit, delete for admin added to calendar feature. Sign-up/not-attending buttons now activate functions which change the persistence layer

### Improved Time for Announcements
Announcements are now saved in central standard time and show differently depending on browser time.

### Added linters to the CI/CD pipeline
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/001_SEP2021/master/documentation/images/linters_in_Pipeline.png?token=AQXGL4F73RDQXKJA4XMB2XLARSMES)
Ensures we are writing quality code, and only quality code gets pushed to master.


## Meeting Minutes
- [4/12/21-4/23/21](https://github.com/UIOWAjohnsonhj/001_SEP2021/wiki/01_MeetingMinutes)

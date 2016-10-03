
JumboCode
Project Specification
Boston Athletic Association | Fall 2016

Yuki Zaninovich
Shanshan Duan
Andrew Hoiberg
Julia Grace
Jenna Kubiak
Dani Kupfer
Ian Luo
Michael Morisi
Ryan Osgood
Spencer Perry






Purpose Statement

BAA’s current check-in system is entirely manual; volunteers check-in and check-out by filling out paper forms, which all have to be manually processed by employees in BAA. This can be extremely time-consuming, especially for large events such as the Boston Marathon. There is also less work on the team captains (individuals in charge of a group of volunteers) if they can easily lookup the contact information about a specific volunteer on the fly. The solution is to create a mobile/web app that allows team captains to search and update volunteer status digitally. 

Client Information

Established in 1887, the Boston Athletic Association is a non-profit organization with a mission of promoting a healthy lifestyle through sports, especially running. They have offices in Boston and Hopkinton, MA. They are willing to financially commit to this project, e.g. pay for servers we may need. 

Team Information

Project Lead:
Yuki Zaninovich
Design Lead:
Shanshan Duan
Web Developers (BAA Employee Module):
Andrew Hoiberg
Michael Morisi
Ryan Osgood
Mobile Developers (Team Captain Module):
Julia Grace
Jenna Kubiak
Dani Kupfer
Ryan Osgood
Backend Developers (Volunteer Module):
	Dani Kupfer
Ian Luo	
Spencer Perry
Project Scope

The app will function to be a repository of all volunteer info and check-in status for recent events. For each event, a BAA employee will upload a csv file detailing the team captains and the volunteers each is in charge of. Each volunteer will also have a profile, detailing information such as phone number, address, etc. When the event begins, all volunteers involved will also have a “status” assigned to them, representing whether they have checked-in or checked-out. Team captains will be able to edit this through a mobile application as volunteers approach them, as well as write any qualitative comments about individual volunteers. When a given event is over, information on check-in behavior of volunteers get saved to a file, which super admins (BAA employees) can reference.

End Users & Use Cases

End Users: BAA employees, team captains

BAA Employees Use Cases:
BAA employees may create new events.
BAA employees may upload csv files to create volunteer profiles and assign them to team captains.
BAA employees may access files detailing all volunteer information for a past event.
BAA employees may create or delete users for other BAA employees.

Team Captains Use Cases:
Team captains may log onto the mobile app using a username and password sent by app.
Team captains may view the profile of any volunteer they are in charge of.
Team captains may change the check-in status of a given volunteer at any point during an event.
Team captains may note anything about a particular volunteer in a free text field.

Overview of Requirements

BAA Employee Module:
BAA employees can create new events with only 3 pieces of information: a string representing the title of the event, an end date/time and a csv file with all data on volunteers.
BAA employees can view information on past events saved in pdf files, which are searchable by file name and time stamp.
New BAA employee accounts can be made by providing a new, unique username and password. 

Team Captains Module:
Team captains can search through their own volunteers by first or last name
Team captains can view the entire list of volunteers at once, and toggle the status of each on that one screen.
A profile page will pop up if a team captain clicks on the name of a volunteer. 
Team captains can make notes about a specific volunteer’s behavior by clicking a button next to the volunteer’s name, write in the text, and clicking save.
Delete accounts when the event they are in charge of is over. 

Volunteer Module:
For each volunteer, we will store information on their name, email address, phone number, city, state, years of working with BAA, jacket (yes/no), jacket size, status (ok, cancel, no show) and their team captain. 
Will have separate table for their check-in status (checked in, checked out, not checked in yet) and their free text feedback. 
Delete data when the event they are volunteering in is over. 

Technology Stack

JQuery: Allow for interactive interfaces.
JSON: Used to communicate between front-end and back-end for querying data.
Django: Has many useful packages, such as user authentication.
Ionic: Mobile framework, allows for cross-deployment with iOS/Android.
mySQL: Generic, reliable database

Implementation Overview

For backend, there will be three schemas, one for each module described in section 6, and will be accessible by both the mobile and web apps. The data extracted from the csv files will be used to populate the volunteers database, create new users for team captains, and restrict user access of the team captains to only their volunteers. All backend data is static, except the check in status of volunteers and the free text space associated with them, from creation to deletion.  

Other

Testing and Test Cases

N/A

Maintenance

The project as of now is not very modular in that it is heavily reliant on the formatting of the csv to be precisely as specified. Because we are deleting user profiles as soon as events are over and not storing anything expensive permanently other than small-sized PDFs (we can send PDFs in an email instead of saving them in the database if this becomes a concern), we have little worries about scalability.

Security

This part will be updated later. 


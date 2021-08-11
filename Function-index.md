The below operations have been implemented as individual functions in the Linx sample.

If there are specific Microsoft Graph API operations that you would like to see in the sample, contact support@linx.software.

The index below is organized according to the [Microsoft Graph REST API v1.0 reference](https://docs.microsoft.com/en-us/graph/api/overview?view=graph-rest-1.0) documentation. This structure matches that of the Linx Solution, for more information about the specific organizing of functions and the general Solution Explorer structure, take a look at the [wiki page](https://github.com/linx-software/microsoft-graph-api-connectors/wiki/Solution-structure).

The index table below contains the name of the request/function in readable format with a link to the Microsoft Graph REST API reference page for each request. A description as well as the permission scopes required to perform each request is also included. For a full list of permission scopes, see the [Microsoft Graph permissions reference](https://docs.microsoft.com/en-us/graph/permissions-reference).

---


## Applications 

| Operation | Description|  Permissions (Work account) | Permissions (Personal account) |
| --- | ---  | --- | --- |
| Application |  |  |  |
| [List applications](https://docs.microsoft.com/en-us/graph/api/application-list?view=graph-rest-1.0&tabs=http) | Get the list of applications in this organization.| _Application.Read.All_ | _Application.Read.All , User.Read_|

---

## Sites and Lists 

The SharePoint API in Microsoft Graph supports the following core scenarios:

Access to SharePoint sites, lists, and drives (document libraries)
Read-only support for site resources (no ability to create new sites)
Read-write support for lists, listItems, and driveItems
Address resources by SharePoint ID, URL, or relative path.

The SharePoint API exposes three major resource types:

- Site (top-level object)
- List
- ListItem

| Operation | Description|  Permissions (Work account) | Permissions (Personal account) |
| --- | ---  | --- | --- |
| Sites |  |  |  |
| [Get a root site](https://docs.microsoft.com/en-us/graph/api/site-get?view=graph-rest-1.0&tabs=http#get-the-tenants-root-site)   | To access the root SharePoint site within a tenant. |  _Sites.ReadWrite.All_ | _Not supported_
| [Get a site](https://docs.microsoft.com/en-us/graph/api/site-get?view=graph-rest-1.0&tabs=http#request)   | To access a site for a a SiteId. |  _Sites.ReadWrite.All_ | _Not supported_
| [Get a group team site](https://docs.microsoft.com/en-us/graph/api/site-get?view=graph-rest-1.0&tabs=http#access-a-group-team-site)   | To access the team site for a group. |  _Sites.ReadWrite.All_ | _Not supported_
| [List subsites](https://docs.microsoft.com/en-us/graph/api/site-list-subsites?view=graph-rest-1.0&tabs=http#http-request)   | Get a collection of subsites defined for a site.|  _Sites.ReadWrite.All_ | _Not supported_
| [List followed sites](https://docs.microsoft.com/en-us/graph/api/sites-list-followed?view=graph-rest-1.0&tabs=http#http-request)   | List the sites that have been followed by the signed in user.|  _Sites.ReadWrite.All_ | _Not supported_
| Lists |  |  |  |
| [Get list by Id](https://docs.microsoft.com/en-us/graph/api/list-get?view=graph-rest-1.0)   |Returns the metadata for a list. |  _Sites.ReadWrite.All_ | _Not supported_
| [Get list by Title](https://docs.microsoft.com/en-us/graph/api/list-get?view=graph-rest-1.0)   |Returns the metadata for a list. |  _Sites.ReadWrite.All_ | _Not supported_
| [Get lists](https://docs.microsoft.com/en-us/graph/api/list-list?view=graph-rest-1.0&tabs=http#http-request)   |Returns the metadata for a list. |  _Sites.ReadWrite.All_ | _Not supported_
| [Create list](https://docs.microsoft.com/en-us/graph/api/list-get?view=graph-rest-1.0)   |Create a new list in a site. |  _Sites.Manage.All_ | _Not supported_
| List Items |  |  |  |
| [Get list items](https://docs.microsoft.com/en-us/graph/api/listitem-list?view=graph-rest-1.0&tabs=http#http-request)   |Get the collection of items in a list. |  _Sites.ReadWrite.All_ | _Not supported_
| [Get list item](https://docs.microsoft.com/en-us/graph/api/listitem-get?view=graph-rest-1.0&tabs=http#http-request)   |Returns the metadata for an item in a list. |  _Sites.ReadWrite.All_ | _Not supported_


---

## Users 

You can use Microsoft Graph to build compelling app experiences based on users, their relationships with other users and groups, and their mail, calendar, and files.

You can access users through Microsoft Graph in two ways:

- By their ID, /users/{id | userPrincipalName}
- By using the /me alias for the signed-in user, which is the same as /users/{signed-in user's id}

| Operation | Description|  Permissions (Work account) | Permissions (Personal account) |
| --- | ---  | --- | --- |
| Calendar |  |  |  |
| [Create calendar](https://docs.microsoft.com/en-us/graph/api/user-post-calendars?view=graph-rest-1.0&tabs=http)   | Creates a new calendar for a user. |  _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| [Create calendar group](https://docs.microsoft.com/en-us/graph/api/user-post-calendargroups?view=graph-rest-1.0&tabs=http) | Creates a new calendar group.  |   _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| [Create event](https://docs.microsoft.com/en-us/graph/api/user-post-events?view=graph-rest-1.0&tabs=http) |  Create an event in the user's default calendar or specified calendar. |    _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| [Find meeting times](https://docs.microsoft.com/en-us/graph/api/user-findmeetingtimes?view=graph-rest-1.0&tabs=http) |  Suggest meeting times and locations based on organizer and attendee availability, and time or location constraints specified as parameters. |  _Calendars.ReadWrite.Shared_ | _Not supported_
| [Get free/busy schedule](https://docs.microsoft.com/en-us/graph/api/calendar-getschedule?view=graph-rest-1.0&tabs=http) |  Get the free/busy availability information for a collection of users, distributions lists, or resources (rooms or equipment) for a specified time period. |  _Calendars.ReadWrite_| _Not supported_
| [List calendars](https://docs.microsoft.com/en-us/graph/api/user-list-calendars?view=graph-rest-1.0&tabs=http) |  Get all the user's calendars. |  _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| [List calendar groups](https://docs.microsoft.com/en-us/graph/api/user-list-calendargroups?view=graph-rest-1.0&tabs=http) |  Get the user's calendar groups. |  _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| [List calendar view](https://docs.microsoft.com/en-us/graph/api/user-list-calendarview?view=graph-rest-1.0&tabs=http) |  Get the occurrences, exceptions, and single instances of events in a calendar view defined by a time range, from the user's default calendar, or from some other calendar of the user's. |  _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| [List events](https://docs.microsoft.com/en-us/graph/api/user-list-events?view=graph-rest-1.0&tabs=http) |  Get a list of event objects in the user's mailbox. |   _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| [Reminder view](https://docs.microsoft.com/en-us/graph/api/user-reminderview?view=graph-rest-1.0&tabs=http) |  Return a list of event reminders in a user calendar within the specified start and end times. |  #Scope# |  _Calendars.ReadWrite_ | _Calendars.ReadWrite_
| Contacts |  |  |  |
| [Create contact](https://docs.microsoft.com/en-us/graph/api/user-post-contacts?view=graph-rest-1.0&tabs=http)  | Add a contact to the root Contacts folder. | _Contacts.ReadWrite_ | _Contacts.ReadWrite_
| [List contacts](https://docs.microsoft.com/en-us/graph/api/user-list-contacts?view=graph-rest-1.0&tabs=http)  | Get a contact collection from the default contacts folder of the signed-in user | _Contacts.ReadWrite_ | _Contacts.ReadWrite_
| Drive |  |  |  |
| [Get drive for user](https://docs.microsoft.com/en-us/graph/api/drive-get?view=graph-rest-1.0&tabs=http) | Retrieve the properties and relationships of a Drive resource for the user. | _Files.Read_ | _Files.Read_
| Groups |  |  |  |
| [List joined teams](https://docs.microsoft.com/en-us/graph/api/user-list-joinedteams?view=graph-rest-1.0&tabs=http) | Get the teams in Microsoft Teams that the user is a direct member of. | _Team.ReadBasic.All_ | _Not supported_
| [List member of](https://docs.microsoft.com/en-us/graph/api/user-list-memberof?view=graph-rest-1.0&tabs=http) | Get groups, directory roles, and administrative units that the user is a direct member of. | _User.Read_ | _Not supported_
| Insights |  |  |  |
| [List shared](https://docs.microsoft.com/en-us/graph/apiinsights-list-shared?view=graph-rest-1.0) | Calculated insight that includes the list of documents shared with a user.  | _Sites.Read.All_ | _Not supported_
| [List trending](https://docs.microsoft.com/en-us/graph/apiinsights-list-trending?view=graph-rest-1.0) | Calculated insight that includes a list of documents trending around the user.  | _Sites.Read.All_ | _Not supported_
| Mail |  |  |  |
| [Create mail folder](https://docs.microsoft.com/en-us/graph/api/user-post-mailfolders?view=graph-rest-1.0&tabs=http) |  Create a new mail folder in the root folder of the user's mailbox. | _Mail.ReadWrite_ | _Mail.ReadWrite_
| [Create message](https://docs.microsoft.com/en-us/graph/api/user-post-messages?view=graph-rest-1.0&tabs=http) | Create a draft of a new message in either JSON or MIME format.  |  _Mail.ReadWrite_ | _Mail.ReadWrite_
| [Create message rule](https://docs.microsoft.com/en-us/graph/api/mailfolder-post-messagerules?view=graph-rest-1.0&tabs=http) | Create a message filter rule by specifying a set of conditions and actions.  | _MailboxSettings.ReadWrite_ | _MailboxSettings.ReadWrite_
| [Get mail tips](https://docs.microsoft.com/en-us/graph/api/user-getmailtips?view=graph-rest-1.0&tabs=http) | Get the mail tips of one or more recipients as available to the signed-in user.  | _Mail.Read_ | _Mail.Read_
| [List mail folders](https://docs.microsoft.com/en-us/graph/api/user-list-mailfolders?view=graph-rest-1.0&tabs=http) | Get the mail folder collection directly under the root folder of the signed-in user.   | _Mail.ReadWrite_ | _Mail.ReadWrite_
| [List messages](https://docs.microsoft.com/en-us/graph/api/user-list-messages?view=graph-rest-1.0&tabs=http) | Get the messages in the signed-in user's mailbox.  |  _Mail.ReadWrite_ | _Mail.ReadWrite_
| [List message rules](https://docs.microsoft.com/en-us/graph/api/mailfolder-list-messagerules?view=graph-rest-1.0&tabs=http) | Get all the messageRule objects defined for the user's Inbox.  | _MailboxSettings.Read_ | _MailboxSettings.Read_
| [Send mail](https://docs.microsoft.com/en-us/graph/api/user-sendmail?view=graph-rest-1.0&tabs=http) | Send an email from the signed-in user's account.  | _Mail.Send_ | _Mail.Send_
| Notes |  |  |  |
| [Create notebook](https://docs.microsoft.com/en-us/graph/api/onenote-post-notebooks?view=graph-rest-1.0&tabs=http) | Create a new OneNote notebook. | _Notes.ReadWrite_ |  _Notes.ReadWrite_ |
| [List notebooks](https://docs.microsoft.com/en-us/graph/api/onenote-list-notebooks?view=graph-rest-1.0&tabs=http) | Retrieve a list of notebook objects. | _Notes.ReadWrite_ |  _Notes.ReadWrite_ |
| Outlook settings |  |  |  |
| [Get mailbox settings](https://docs.microsoft.com/en-us/graph/api/user-get-mailboxsettings?view=graph-rest-1.0&tabs=http) | Get the user's Outlook mailbox settings. | _MailboxSettings.Read_ | _MailboxSettings.Read_ |
| [Update mailbox settings](https://docs.microsoft.com/en-us/graph/api/user-get-mailboxsettings?view=graph-rest-1.0&tabs=http) | Enable, configure, or disable one or more of the user's mailbox setting. | 	_MailboxSettings.ReadWrite_ | _MailboxSettings.ReadWrite_ |
| [Create outlook category](https://docs.microsoft.com/en-us/graph/api/outlookuser-post-mastercategories?view=graph-rest-1.0&tabs=http) | Create an outlookCategory object in the user's master list of categories. | _MailboxSettings.ReadWrite_ | _MailboxSettings.ReadWrite_ |
| [List outlook categories](https://docs.microsoft.com/en-us/graph/api/outlookuser-list-mastercategories?view=graph-rest-1.0) | Get all the categories that have been defined for the user. | _MailboxSettings.Read_ | _MailboxSettings.Read_ |
| [Get language choices](https://docs.microsoft.com/en-us/graph/api/outlookuser-supportedlanguages?view=graph-rest-1.0&tabs=http) | Get the list of locales and languages that are supported for the user. | _User.Read_  | _User.Read_ |
| [Get time zone choices](https://docs.microsoft.com/en-us/graph/api/outlookuser-supportedtimezones?view=graph-rest-1.0) | Get the list of time zones that are supported for the user. | _User.Read_  | _User.Read_ |
| People |  |  |  |
| [List people](https://docs.microsoft.com/en-us/graph/api/user-list-people?view=graph-rest-1.0) | Retrieve a collection of person objects ordered by their relevance to the user. | _People.Read_ | _People.Read_  |
| To-do Tasks |  |  |  |
| [Create task](https://docs.microsoft.com/en-us/graph/api/todotasklist-post-tasks?view=graph-rest-1.0&tabs=http) | Create a new task object in a specified todoTaskList. | _Tasks.ReadWrite_ | _Tasks.ReadWrite_ |
| [Create task list](https://docs.microsoft.com/en-us/graph/api/todo-post-lists?view=graph-rest-1.0&tabs=http) | Create a new task lists object. | _Tasks.ReadWrite_ | _Tasks.ReadWrite_ |
| [List tasks](https://docs.microsoft.com/en-us/graph/api/todotasklist-list-tasks?view=graph-rest-1.0) | Get the todoTask resources from the tasks navigation property of a specified todoTaskList. | _Tasks.ReadWrite_ | _Tasks.ReadWrite_ |
| [List tasks lists](https://docs.microsoft.com/en-us/graph/api/todo-list-lists?view=graph-rest-1.0) | Get a list of the todoTaskList objects and their properties. |  _Tasks.ReadWrite_ | _Tasks.ReadWrite_ |scri | scope1 | scope2 |
| User |  |  |  |
| [List users](https://docs.microsoft.com/en-us/graph/api/user-list?view=graph-rest-1.0&tabs=http) | Retrieve a list of user objects. | _User.ReadBasic.All_  |  _Not supported_ |
| [Create user](https://docs.microsoft.com/en-us/graph/api/user-post-users?view=graph-rest-1.0&tabs=http) | Create a new user. | _User.ReadWrite.All_  |  _Not supported_ |
| [Get signed in user](https://docs.microsoft.com/en-us/graph/api/user-get?view=graph-rest-1.0&tabs=http) | Retrieve the properties and relationships of the signed in user. | _User.Read_  |  _User.Read_ |
| [Get user](https://docs.microsoft.com/en-us/graph/api/user-get?view=graph-rest-1.0&tabs=http) | Retrieve the properties and relationships of user object. | _User.Read_  |  _User.Read_ |
| [Update user](https://docs.microsoft.com/en-us/graph/api/user-update?view=graph-rest-1.0&tabs=http) | Update the properties of a user object. | _User.ReadWrite_  |  _User.ReadWrite_ |
| [Delete user](https://docs.microsoft.com/en-us/graph/api/user-delete?view=graph-rest-1.0&tabs=http) | Delete user. | _Directory.AccessAsUser.All_ | _Not supported_|


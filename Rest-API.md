## Base objects Rest API

This part of the Rest API can be navigated through the website by going to /api/. Filtering and other basic options are available.
If you wish to get the JSON version, click on the "GET" button and choose "json".

Here is a list of available objects:

* users: "/api/users/"
* projects: "/api/projects/"
* accounts: "/api/accounts/"
* tools: "/api/tools/"
* reservations: "/api/reservations/"
* usage_events: "/api/usage_events/"
* area_access_records: "/api/area_access_records/"
* tasks: "/api/tasks/"
* scheduled_outages: "/api/scheduled_outages/"


## Billing API

The billing API provides a consistent view of the following billable items in NEMO:
* tool usage
* area access
* consumables
* missed reservations
* staff charges
* training sessions

The billing API is accessible by going to "/api/billing?start=9/1/2019&end=9/30/2019"
Accepted parameters are:

* start (required): date in format "MM/DD/YYYY"
* end (required): date in format "MM/DD/YYYY"
* username: username of a user to get billing for
* account_name: name of the account to get billing for
* account_id: id of the account to get billing for
* project_name: name of the project to get billing for
* project_id: id of the project to get billing for

The result will contain the following data:
* type: type of billable item
* name: name of billable item
* details: more details about the billable item
* account: account name
* account_id: id of the account
* project: project name
* project_id: id of the project
* application: application identifier
* username: username of the billed user
* user_id: id of the billed user
* start: start date
* end: end date
* quantity: quantity (minutes of tool usage, area access, staff charge or training, number of consumables, etc.)

## Excel import
This data can be imported directly in Excel.

1. Using json file:
    * Find the data you want in NEMO, then:
    * click "GET" and choose "json". 
    * right click and "Save as" to save the file.
    * open Excel and create a new blank workbook
    * navigate to "Data" and click "Get Data" > "From File", "JSON" and select the previously saved file.

2. Using web query:
    * Open Excel and create a blank workbook
    * Navigate to the "Data" tab and choose "From Web"
    * Enter the full URL like https://nemo.nist.gov/api/billing?start=9/1/2019&end=9/30/2019
    * Authenticate using the authentication method you set up in NEMO
    * Click "Connect"
    * Click "To Table", then "ok"
    * Click on the expand icon next to "Column1"
    * Uncheck "Use original column as prefix"
    * Confirm
    * Make any transformations you like, then click on "Close and load"

Before running chamberlain, you will need to host and populate a database for it. Below are the instructions for how to host the database on AWS's RDS service.

## Hosting the Database
1. Log into your AWS account and navigate to the RDS section. (make sure your account has full RDS permissions)
2. Click "Databases" on the lefthand menu.
3. In the top right, click "Create database".
    1. Click the "Easy create" option on top, and select "MySQL" for the engine type. 
    2. For now, we use a free tier instance size, but please change this to fit your needs.
    3. Name your database and set your username and password. 
    4. Click "Create".
4. If you had AWS generate the password for you, please make sure to **click "View credentials details"** in the blue loading box at the top of the screen to copy your password.
5. You can now access this database via the terminal.
    1. Click the database you just created and look under the "Connectivity and security" tab to find the database endpoint and port.
    2. Run `mysql -h {endpoint} -P {port} -u {username} -p` and then enter your password in the terminal to access your database.
6. Now, you must populate the database.


## Populating the database
1. First connect to your database and run the SQL script included in the repo called `chamberlain-creation-script.sql` to create the necessary schemas/tables.
2. The following are the tables that will be created:

`cardinals` (all existing cardinal servers and their internal IDs):
| cardinalId (STRING) | cardinalIp (STRING)   | description (STRING)     |
| ------------------- | ----------------------| ------------------------ |
| {some unique string}| {IP address/host name}| {some description string}|

`datasets` (all available datasets and their schemas):
| id (INT)            | pid (INT)      | datasetId (STRING) | datasetSchema (STRING)                   | sourceBucket (STRING)  | sourceKey (STRING)   | backend (STRING) | parameters {STRING}                    | description (STRING)       |
| ------------------- | -------------- |------------------- | ---------------------------------------- | ---------------------  | ---------------------| ---------------- | -------------------------------------- | -------------------------- |
| {unique id of entry}| {party number} |{some unique string}| {comma-separated column names of dataset}| {cloud provider bucket}| {data path on bucket}|  {name of backend}| {comma separated string of parameters} |{dataset description string}| 

`workflow` (all available workflows):
| id (INT)            | workflowId (STRING) | operationName (STRING)        | datasetId (STRING) | sourceBucket (STRING)  | sourceKey (STRING)    | description        |
| ------------------- | ------------------- | ------------------------------|------------------- | ---------------------  | --------------------- | ----------------------- |
| {unique id of entry}| {unique string}     | {which operation (e.g. "sum")}|{some unique string}| {cloud provider bucket}| {data path on bucket} | {some description string}|

`workflowRelationships` (which workflows can be run on which datasets):
| workflowRelationshipId (STRING)| datasetId (STRING)    | workflowId (STRING)   | description (STRING)    |
| ------------------------------ | --------------------- | --------------------  | ----------------------- |
| {unique string}                | {ID of dataset}       | {internal ID workflow}|{some description string}|

`storageRelationships` (which cardinal servers have access to which datasets):
| storageRelationshipId (STRING) | datasetId (STRING)    | cardinals (STRING)                     | description (STRING)     |      
| ------------------------------ | --------------------- | -------------------------------------- | ------------------------ | 
| {unique string}                | {ID of dataset}       | {comma separated string of cardinalIds}| {some description string}| 

3. For **each** of these tables, prepare a **separate .csv or .xlsx file** where the headers match the table's column names, that includes all the rows you would like to include in the database. The `cardinals` and `storageRelationship` tables are especially important for running workflows with cardinal. `cardinals` should be filled in or updated with the IPs of your active deployments of cardinal.
4. Open a terminal and make sure you are in the top level directory of the chamberlain repo. Make sure you have a .env file here, filled out as shown below and then run the following command on each of your .csv/.xlsx files to populate the database:

**.env file:**
```
MYSQL_HOST= "{endpoint}"
MYSQL_PORT= {port}
MYSQL_USER= "{username}"
MYSQL_PASSWORD= "{password}"
MYSQL_DB= "{database name}"
```

**Populate command:** `python csv_script.py {path_to_csv}`

5. You are now ready to run workflows with chamberlain.

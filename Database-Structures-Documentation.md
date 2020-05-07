# Database Structures Documentation

This page will give an overview of the various database structures that are created and utilized by the PowerJiraSqlRefresh module.

# Contents
* [Tables](#tables)
     * [Live Tables](#live-tables)
     * [Staging Tables](#staging-tables)
     * [Lookup Tables](#lookup-tables)
     * [Logging Tables](#logging-tables)
* [Views](#views)
* [Functionality](#functionality)
     * [Stored Procedures](#stored-procedures)
     * [Functions](#functions)

## Tables
### Live Tables
As the name implies, the live tables are where the extracted Jira data is ultimately stored for use in reporting.
#### tbl_Jira_Component
|Column|Type|Length|Nullable|
|---|---|---|---|
Component_Id|int|4|No|
Project_Key|varchar|255|No|
Project_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Lead_User_Id|char|43|Yes|
Lead_User_Name|varchar|100|Yes|
Assignee_Type|varchar|50|No|
Real_Assignee_Type|varchar|50|No|
Assignee_Type_Valid|bit|1|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Id|int|4|No|
Issue_Key|varchar|260|No|
Issue_Type_Id|int|4|No|
Project_Id|int|4|No|
Project_Key|varchar|255|No|
Time_Spent|int|4|Yes|
Aggregate_Time_Spent|int|4|Yes|
Resolution_Date|datetime|8|Yes|
Work_Ratio|bigint|8|Yes|
Created_Date|datetime|8|No|
Time_Estimate|int|4|Yes|
Aggregate_Time_Original_Estimate|int|4|Yes|
Updated_Date|datetime|8|No|
Time_Original_Estimate|int|4|Yes|
Description|text|16|Yes|
Aggregate_Time_Estimate|int|4|Yes|
Summary|varchar|500|Yes|
Due_Date|datetime|8|Yes|
Flagged|bit|1|No|
External_Reporter_Name|varchar|500|Yes|
External_Reporter_Email|varchar|500|Yes|
External_Reporter_Department|varchar|500|Yes|
Desired_Date|datetime|8|Yes|
Chart_Date_Of_First_Response|datetime|8|Yes|
Start_Date|datetime|8|Yes|
Story_Points|int|4|Yes|
Epic_Key|varchar|260|Yes|
Resolution_Id|int|4|Yes|
Priority_Id|int|4|Yes|
Assignee_User_Id|char|43|Yes|
Assignee_User_Name|varchar|200|Yes|
Status_Id|int|4|No|
Creator_User_Id|char|43|No|
Creator_User_Name|varchar|200|Yes|
Reporter_User_Id|char|43|No|
Reporter_User_Name|varchar|200|Yes|
Votes|int|4|Yes|
Parent_Id|int|4|Yes|
Parent_Key|varchar|260|Yes|
Epic_Name|varchar|200|Yes|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue_Component
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Id|int|4|No|
Component_Id|int|4|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue_Fix_Version
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Id|int|4|No|
Version_Id|int|4|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue_Label
|Column|Type|Length|Nullable|
|---|---|---|---|
Label|varchar|255|No|
Issue_Id|int|4|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue_Link
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Link_Id|int|4|No|
Link_Type_Id|int|4|No|
In_Issue_Id|int|4|No|
In_Issue_Key|varchar|300|No|
Out_Issue_Id|int|4|No|
Out_Issue_Key|varchar|300|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue_Link_Type
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Link_Type_Id|int|4|No|
Name|varchar|100|No|
Inward_Label|varchar|100|No|
Outward_Label|varchar|100|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue_Sprint
|Column|Type|Length|Nullable|
|---|---|---|---|
Sprint_Id|int|4|No|
Issue_Id|int|4|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Issue_Type
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Type_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Icon_Url|varchar|200|Yes|
Subtask_Type|bit|1|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Priority
|Column|Type|Length|Nullable|
|---|---|---|---|
Priority_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Icon_Url|varchar|200|Yes|
Status_Color|varchar|50|Yes|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Project
|Column|Type|Length|Nullable|
|---|---|---|---|
Project_Id|int|4|No|
Project_Key|varchar|255|No|
Project_Name|varchar|100|No|
Description|text|16|Yes|
Lead_User_Id|char|43|No|
Lead_User_Name|varchar|100|No|
Category_Id|int|4|Yes|
Project_Type_Key|varchar|50|No|
Simplified|bit|1|No|
Style|varchar|50|No|
Private|bit|1|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Project_Category
|Column|Type|Length|Nullable|
|---|---|---|---|
Project_Category_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Resolution
|Column|Type|Length|Nullable|
|---|---|---|---|
Resolution_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Sprint
|Column|Type|Length|Nullable|
|---|---|---|---|
Sprint_Id|int|4|No|
Rapid_View_Id|int|4|No|
State|varchar|50|No|
Name|varchar|100|No|
Goal|varchar|500|Yes|
Start_Date|datetime|8|Yes|
End_Date|datetime|8|Yes|
Complete_Date|datetime|8|Yes|
Sequence|int|4|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Status
|Column|Type|Length|Nullable|
|---|---|---|---|
Status_Id|int|4|No|
Status_Catgory_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Icon_Url|varchar|200|Yes|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Status_Category
|Column|Type|Length|Nullable|
|---|---|---|---|
Status_Category_Id|int|4|No|
Name|varchar|100|No|
Key|varchar|50|No|
Color_Name|varchar|50|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_User
|Column|Type|Length|Nullable|
|---|---|---|---|
Account_Id|char|43|No|
Account_Type|varchar|50|No|
DisplayName|varchar|100|Yes|
Name|varchar|100|Yes|
Avatar_16|varchar|500|Yes|
Avatar_24|varchar|500|Yes|
Avatar_32|varchar|500|Yes|
Avatar_48|varchar|500|Yes|
Active|bit|1|No|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Version
|Column|Type|Length|Nullable|
|---|---|---|---|
Version_Id|int|4|No|
Project_Id|int|4|No|
Name|varchar|100|No|
Archived|bit|1|No|
Released|bit|1|No|
Start_Date|datetime|8|Yes|
Release_Date|datetime|8|Yes|
User_Start_Date|datetime|8|Yes|
User_Release_Date|datetime|8|Yes|
Update_Refresh_Id|int|4|No|
#### tbl_Jira_Worklog
|Column|Type|Length|Nullable|
|---|---|---|---|
Worklog_Id|int|4|No|
Issue_Id|int|4|No|
Time_Spent|varchar|50|No|
Time_Spent_Seconds|int|4|No|
Start_Date|datetime|8|No|
Create_Date|datetime|8|No|
Update_Date|datetime|8|No|
Create_User_Id|char|43|No|
Create_User_Name|varchar|100|No|
Update_User_Id|char|43|No|
Update_User_Name|varchar|100|No|
Comment|text|16|Yes|
Update_Refresh_Id|int|4|No|
### Staging Tables
The staging tables are used to store retrieved data while a refresh is in progress. After all data has been successfully retrieved, the staging tables are synced to the live tables.  As such, their sc
#### tbl_stg_Jira_Component
|Column|Type|Length|Nullable|
|---|---|---|---|
Component_Id|int|4|No|
Project_Key|varchar|255|No|
Project_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Lead_User_Id|char|43|Yes|
Lead_User_Name|varchar|100|Yes|
Assignee_Type|varchar|50|No|
Real_Assignee_Type|varchar|50|No|
Assignee_Type_Valid|bit|1|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Id|int|4|No|
Issue_Key|varchar|260|No|
Issue_Type_Id|int|4|No|
Project_Id|int|4|No|
Project_Key|varchar|255|No|
Time_Spent|int|4|Yes|
Aggregate_Time_Spent|int|4|Yes|
Resolution_Date|datetime|8|Yes|
Work_Ratio|bigint|8|Yes|
Created_Date|datetime|8|No|
Time_Estimate|int|4|Yes|
Aggregate_Time_Original_Estimate|int|4|Yes|
Updated_Date|datetime|8|No|
Time_Original_Estimate|int|4|Yes|
Description|text|16|Yes|
Aggregate_Time_Estimate|int|4|Yes|
Summary|varchar|500|Yes|
Due_Date|datetime|8|Yes|
Flagged|bit|1|No|
External_Reporter_Name|varchar|500|Yes|
External_Reporter_Email|varchar|500|Yes|
External_Reporter_Department|varchar|500|Yes|
Desired_Date|datetime|8|Yes|
Chart_Date_Of_First_Response|datetime|8|Yes|
Start_Date|datetime|8|Yes|
Story_Points|int|4|Yes|
Epic_Key|varchar|260|Yes|
Resolution_Id|int|4|Yes|
Priority_Id|int|4|Yes|
Assignee_User_Id|char|43|Yes|
Assignee_User_Name|varchar|200|Yes|
Status_Id|int|4|No|
Creator_User_Id|char|43|No|
Creator_User_Name|varchar|200|Yes|
Reporter_User_Id|char|43|No|
Reporter_User_Name|varchar|200|Yes|
Votes|int|4|Yes|
Parent_Id|int|4|Yes|
Parent_Key|varchar|260|Yes|
Epic_Name|varchar|200|Yes|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue_All_Id
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Id|int|4|No|
#### tbl_stg_Jira_Issue_Component
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Id|int|4|No|
Component_Id|int|4|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue_Fix_Version
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Id|int|4|No|
Version_Id|int|4|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue_Label
|Column|Type|Length|Nullable|
|---|---|---|---|
Label|varchar|255|No|
Issue_Id|int|4|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue_Link
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Link_Id|int|4|No|
Link_Type_Id|int|4|No|
In_Issue_Id|int|4|No|
In_Issue_Key|varchar|300|No|
Out_Issue_Id|int|4|No|
Out_Issue_Key|varchar|300|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue_Link_Type
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Link_Type_Id|int|4|No|
Name|varchar|100|No|
Inward_Label|varchar|100|No|
Outward_Label|varchar|100|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue_Sprint
|Column|Type|Length|Nullable|
|---|---|---|---|
Sprint_Id|int|4|No|
Issue_Id|int|4|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Issue_Type
|Column|Type|Length|Nullable|
|---|---|---|---|
Issue_Type_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Icon_Url|varchar|200|Yes|
Subtask_Type|bit|1|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Priority
|Column|Type|Length|Nullable|
|---|---|---|---|
Priority_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Icon_Url|varchar|200|Yes|
Status_Color|varchar|50|Yes|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Project
|Column|Type|Length|Nullable|
|---|---|---|---|
Project_Id|int|4|No|
Project_Key|varchar|255|No|
Project_Name|varchar|100|No|
Description|text|16|Yes|
Lead_User_Id|char|43|No|
Lead_User_Name|varchar|100|No|
Category_Id|int|4|Yes|
Project_Type_Key|varchar|50|No|
Simplified|bit|1|No|
Style|varchar|50|No|
Private|bit|1|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Project_Category
|Column|Type|Length|Nullable|
|---|---|---|---|
Project_Category_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Resolution
|Column|Type|Length|Nullable|
|---|---|---|---|
Resolution_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Sprint
|Column|Type|Length|Nullable|
|---|---|---|---|
Sprint_Id|int|4|No|
Rapid_View_Id|int|4|No|
State|varchar|50|No|
Name|varchar|100|No|
Goal|varchar|500|Yes|
Start_Date|datetime|8|Yes|
End_Date|datetime|8|Yes|
Complete_Date|datetime|8|Yes|
Sequence|int|4|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Status
|Column|Type|Length|Nullable|
|---|---|---|---|
Status_Id|int|4|No|
Status_Catgory_Id|int|4|No|
Name|varchar|100|No|
Description|text|16|Yes|
Icon_Url|varchar|200|Yes|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Status_Category
|Column|Type|Length|Nullable|
|---|---|---|---|
Status_Category_Id|int|4|No|
Name|varchar|100|No|
Key|varchar|50|No|
Color_Name|varchar|50|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_User
|Column|Type|Length|Nullable|
|---|---|---|---|
Account_Id|char|43|No|
Account_Type|varchar|50|No|
DisplayName|varchar|100|Yes|
Name|varchar|100|Yes|
Avatar_16|varchar|500|Yes|
Avatar_24|varchar|500|Yes|
Avatar_32|varchar|500|Yes|
Avatar_48|varchar|500|Yes|
Active|bit|1|No|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Version
|Column|Type|Length|Nullable|
|---|---|---|---|
Version_Id|int|4|No|
Project_Id|int|4|No|
Name|varchar|100|No|
Archived|bit|1|No|
Released|bit|1|No|
Start_Date|datetime|8|Yes|
Release_Date|datetime|8|Yes|
User_Start_Date|datetime|8|Yes|
User_Release_Date|datetime|8|Yes|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Worklog
|Column|Type|Length|Nullable|
|---|---|---|---|
Worklog_Id|int|4|No|
Issue_Id|int|4|No|
Time_Spent|varchar|50|No|
Time_Spent_Seconds|int|4|No|
Start_Date|datetime|8|No|
Create_Date|datetime|8|No|
Update_Date|datetime|8|No|
Create_User_Id|char|43|No|
Create_User_Name|varchar|100|No|
Update_User_Id|char|43|No|
Update_User_Name|varchar|100|No|
Comment|text|16|Yes|
Refresh_Id|int|4|No|
#### tbl_stg_Jira_Worklog_Delete
|Column|Type|Length|Nullable|
|---|---|---|---|
Worklog_Id|int|4|No|
### Lookup Tables
The lookup tables store translations of code values used by the logging tables into readable values.
#### tbl_lk_Jira_Refresh_Status
|Column|Type|Length|Nullable|
|---|---|---|---|
Refresh_Status_Code|char|1|No|
Refresh_Status|varchar|50|No|
#### tbl_lk_Jira_Refresh_Type
|Column|Type|Length|Nullable|
|---|---|---|---|
Refresh_Type_Code|char|1|No|
Refresh_Type|varchar|50|No|
### Logging Tables
For now, the only logging table is tbl_Jira_Refresh, which stores audit information about executions of the refresh job.
#### tbl_Jira_Refresh
|Column|Type|Length|Nullable|
|---|---|---|---|
Refresh_ID|int|4|No|
Refresh_Start|datetime|8|No|
Refresh_Start_Unix|int|4|No|
Refresh_End|datetime|8|Yes|
Refresh_End_Unix|int|4|Yes|
Type|char|1|No|
Status|char|1|No|
Deleted|bit|1|No|

## Views

## Functionality

### Stored Procedures

### Functions
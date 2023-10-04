## Settings for IIS for session timeout
### 1. Websites & Domains --> <Your Domain> --> Dashboard --> ASP.NET Settings --> Set "Session timeout (minutes)" value to 20 under session settings section.
![image](https://github.com/DevOpsSpiders/Operations/assets/45309669/25b7608a-c2b7-4985-912b-5436e684cc95)

### 2. Websites & Domains --> <Your Domain> --> Hosting & DNS --> Dedicated IIS Application --> Set "Idle timeout (minutes)" value to 20 under "Performance Settings" section
![image](https://github.com/DevOpsSpiders/Operations/assets/45309669/85181278-d7fc-43b5-8611-ead07ff92304)

## Name of SPs that needs special attention
In these stored procedures (SPs), we are using the 'GetCurrentDateTimeInTimeZone' function, which requires a username before its name. The username depends on the different database environments, i.e., local, dev, and prod.

1. spUpdatePatientWaitingCount
1. spUpdatePatientFlowActivity
1. spJob_AutoEndActivities
1. spGetFrontDeskDetails

## List of Scheduled Jobs
**spJob_AutoEndActivities**: This job is used to automatically end ongoing progress activities in the PatientFlowActivity table when their ideal time exceeds the threshold value.
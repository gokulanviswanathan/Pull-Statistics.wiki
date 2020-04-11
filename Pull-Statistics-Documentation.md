## Page overview

This page provides overall information about,

1. How to write a Shell script to extract timestamp from any log file for the given time interval.
2. How to project the data into valuable statistical format using MS-Excel


## Why this repository

While solving day-to-day tasks in my project, got a chance to face a requirement where we have to find the number of users logged in the application for the given point of time. All we had in hand was a log file and there was no monitoring tool maintained in the project. This made my team to write a shell script which will automate the process of pulling the number of users logged in the application.


## Implementation Insights
1. pullStatistic.sh - Shell file used to read the start and end date in yyyy-mm-dd format
2. Uses 'awk' commmand internally and lookup for the keyword 'Login application' in the log file (sample.log)
3. Provides us a CSV file containing the timestamp of the occurrences of the keyword 'Login application'

## Running this code in any Linux based environment
1.	Checkout the repository
2.	Place the pullStatistic.sh, sample.log files in /opt directory of server using WinSCP
3.	Open Terminal or Putty in server
4.	Navigate to /opt directory and type "sh pullStatistic.sh" to execute the script
5.	Provide start and end date accordingly (Format: yyyy-mm-dd)
6.	CSV file will be generated in /opt/export directory

## Project CSV file in an excel Sheet using Pivotal table option

1. Copy the CSV file from server to local machine
2. Open CSV file in MS-Excel and save it in .XLS format
3. Open the recently saved .XLS file in MS-Excel
4. Select all the records
5. Go to 'DATA' tab and click 'Text to columns' button
6. Follow the steps as mentioned in the screenshots mentioned below
7. Now the data should be converted into the columns in MS-Excel
8. Select all the records and click on 'INSERT' tab and then 'Pivotal' button

## Screenshots
### DATA tab
![DATA tab](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sample_1.JPG)

### Wizard Step 1
![Wizard Step 1](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sample_2.JPG)

### Wizard Step 2
![Wizard Step 2](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sample_3.JPG)

### Wizard Step 3
![Wizard Step 3](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sample_4.JPG)

### Pivotal Step 1
![Pivotal Step 1](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sample_5.JPG)

### Pivotal Step 2
![Pivotal Step 2](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sample_6.JPG)

### Sample data
![Sample data](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sam1.JPG)

### Sample Pivotal data projection
![Sample Pivotal](https://github.com/gokulanviswanathan/Pull-Statistics/blob/master/Screenshots/Sam2.JPG)

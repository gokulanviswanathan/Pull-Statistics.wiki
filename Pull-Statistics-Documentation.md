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

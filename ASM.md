# Screens:-

***
### 1. Login
* Admin User
    * Configuration Step
      * [Ticket Categorization](https://github.com/kumaravels/asm/wiki/Ticket_Categorization)
      * ASM Template
      * ASM Automation Controls
      * Database
        * H2
        * MySql
        * Sql Server
* General User
### 2. Account & Ticket Dump

### 3. ASM Template Mapping

### 4. Data Storage

### 5. Reporting
  * Volumetric Analysis
  * 3 R Analysis
  * Automation Analysis
  * Performance Analysis
  * Technology Analysis
  * Estimation Analysis
   
***

# Database:-

Account -> Account_Actual_Ticket_Dump -> Account_ASM_Ticket_Dump 

CREATE TABLE `asm_ticket_dump` (
  `Asm_Id` int(11) AUTO_INCREMENT,
  `Incident` varchar(15) NOT NULL,
  `Type_Col` varchar(50) DEFAULT NULL,
  `Priority` varchar(50) DEFAULT NULL,
  `Created` datetime,
  `Resolved` datetime,
  `Closed` datetime,
  `Status` varchar(50),
  `Assigned_To` varchar(75),
  `Assignment_Group` varchar(75),
  `Tower` varchar(50),
  `Severity` varchar(50),
  `Reassignment_count` int(3),
  `Short_Description` varchar(150),
  `Description` varchar(250),
  `Causing_CI` varchar(50),
  `Efforts` decimal(11,1),
  `KeDB_referred` varchar(5),
  `Rd_Mon` varchar(6),
  `CR_Mon` varchar(6),
  `ASM_MON` varchar(6),
  `ASM_DAY` varchar(6),
  `ASM_TIME` varchar(6),
  `MTTR (Duration - Days)` int(6),
  `Rd_MTTR` int(6),
  `Product_Type` varchar(50),
  `Technology` varchar(50),
  `Reason_Code` varchar(50),
  `Secondary_Category` varchar(50),
  `Primary_Category` varchar(50),
  `3R_Analysis` varchar(50),
  `L1_Scope` varchar(50),
  PRIMARY KEY (`Asm_Id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;


CREATE TABLE TEST1 AS SELECT * FROM CSVREAD('C:\work\workspace\projects\asm_analysis\asm_analysis\test.csv');


ALTER TABLE ASM_TICKET_DUMP ALTER COLUMN TYPE RENAME TO TYPE_COL;


CREATE TABLE TEST1(Incident_id VARCHAR(255) PRIMARY KEY)
    AS SELECT [Incident_ID] FROM CSVREAD(ticket_Analysis.csv');
	
	FROM CSVREAD('Consolidated_Incidents.csv') 
	
	select count(key) FROM CSVREAD('Consolidated_Incidents.csv') 

select count(key), priority FROM CSVREAD('Consolidated_Incidents.csv')  group by priority


select count(key) number_of_tickets, assignee FROM CSVREAD('Consolidated_Incidents.csv')  group by assignee order by number_of_tickets desc

select key, Call Timestamp updated. - Timestamp(created) from CSVREAD('Consolidated_Incidents.csv')

select key, description from CSVREAD('Consolidated_Incidents.csv') where description like '%password reset%' 


select key, description from CSVREAD('Consolidated_Incidents.csv') where description like '%outlook%' 

select key, description from CSVREAD('Consolidated_Incidents.csv') where description like '%sharepoint%' OR description like '%share point%'

select distinct(description) from CSVREAD('Consolidated_Incidents.csv')

select count(key) from CSVREAD('Consolidated_Incidents.csv') where description like '%access%'  or description like '%login%' or description like '%authentication%' or description like '%password%' or description like '%connectivity%' or description like '%permission%' or description like '%network%'  or description like '%vpn%' or description like '%authorization%' 

select count(description) from test where description like '%access%'  or description like '%login%' or description like '%authentication%' or description like '%password%' or description like '%connectivity%' or description like '%permission%' or description like '%network%'  or description like '%vpn%' or description like '%authorization%' 
 
 
select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%access%' ; 


select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%login%';


select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%authentication%' ;

select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%password%' ;


select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%connectivity%' ;


select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%permission%' ;


select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%network%'  ;

select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%vpn%';


select count(description) from CSVREAD('Consolidated_Incidents.csv') where description like '%authorization%' ;

show columns from test;


select convert(parseDateTime(DOB,'yyyy/MM/dd hh:mm:ss'), timestamp)
     from CSVREAD('file.csv')

	 
	 insert into YOURTABLE 

    (

     select convert(parseDateTime(DOB,'yyyy/MM/dd hh:mm:ss'), timestamp)
     from CSVREAD('file.csv')

    )

	
	select parseDateTime('20140101000000','yyyyMMddHHmmss')



***

# Technologies:-

* Sprint Boot
* Hibernate
* JSF, Prime faces, JSP, Spring MVC, Servlets
* H2, MySql, Sql Server
* Maven
* Junit
* Jasper Reports
* Libraries
  * Open CSV
  * H2 db
  * Apache poi
  * Jasper Reports


***

# Package:-

com.asm.automation

com.asm.automation.model

com.asm.automation.controller

com.asm.automation.service


***




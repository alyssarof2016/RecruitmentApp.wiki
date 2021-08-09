Welcome to the RecruitmentApp wiki!

# Metadata and Documentation

## Users
Alyssa Reed - System Admin - SVP Human Resources <br/>
Ian Adminyes - HR Manager - HR Manager <br/>
Iam Notadmin - HR Recruiter - HR Recruiter (Not active) <br/>

## Profiles
Create, Read, Edit, Delete Access (CRED)

### HR Recruiter:
Object Permissions <br/>
Candidate - C.R.E. <br/>
Interviewers - C.R.E.D. <br/>
Job Applications - C.R.E.D. <br/>
Job Postings - C.R.E.D. <br/>
Job Posting Sites - C.R.E.D. <br/>
Positions - C.R.E. <br/>
Reviews - C.R.E.D. <br/>

### HR Manager:
Object Permissions <br/>
Candidate - C.R.E. <br/>
Interviewers - C.R.E.D. <br/>
Job Applications - C.R.E.D. <br/>
Job Postings - C.R.E.D. <br/>
Job Posting Sites - C.R.E.D. <br/>
Positions - C.R.E. <br/>
Reviews - C.R.E.D. <br/>

## Permission Sets
**Hiring Manager** <br/>
### Object Permissions <br/>
Interviewers - C.R.E. <br/>
Job Applications - C. <br/>
Job Postings - C. <br/>
Job Posting Sites - C. <br/>
Positions - C.R.E. <br/>
Reviews - C.R.E.D. <br/>

### Field Permissions
Salary Range - Read and Edit access

## Sharing Settings
### OWDs
All Grant access through hierarchy <br/>
Candidate - Private <br/>
Interviewers - Private <br/>
Job Applications - Private <br/>
Job Posting Sites - Public Read Only <br/>
Positions - Private <br/>

### Role Hierarchy
SVP, Human Resources (Alyssa Reed) < HR Manager (Ian Adminyes) < HR Recruiter (Iam Notadmin)

## Email Templates
Position Approval <br/>
Position Rejection

## Approval Process
### Initial
Approval Status to Pending

### Single step process
Goes to Manager of Owner (manager must be assigned to user first)

### Upon Approval
Update Approval Status to Approved <br/>
Update Status to Open <br/>
Email Alert - Email Position Approval Template <br/>

### Upon Rejection
Update Approval Status to Not Approved <br/>
Update Status to Closed <br/>
Email Alert - Email Position Rejection Template <br/>

### Upon Recall
Update Approval Status to Recalled

## Process Builder
**Submit Positions for Approval** <br/>
### Object: <br/>
Position, when created or edited <br/>
### Criteria: <br/>
Status = New <br/>
Job Description, Department, Education, Hiring Manager does not equal $GlobalConstant.Null <br/>
### Immediate Actions: <br/>
Submit for Approval - New Position Approval

## Flows
**New Review** 
Screen Flow with Radio Buttons (Rate 1 - 5 for Experience, Leadership and Core Competencies and ability to leave comments) <br/>
Can also check Recommend and write a reason for recommendation <br/>
Assigned to the New Review Button on the Job Application Record Page <br/>


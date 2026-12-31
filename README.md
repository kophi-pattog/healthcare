Serverless Patient Records System on AWS

Author: Patrick Kofi Toglah
Project Domain: Healthcare
Project Type: AWS Cloud Computing Project

1. Project Overview

The Serverless Patient Records System is a cloud-based healthcare application developed using Amazon Web Services (AWS). The project is designed to help healthcare facilities manage patient information more efficiently through a centralized web application.

The system is based on a fictional healthcare organisation called Riverside General Hospital, where front-desk nurses and admissions staff previously relied on paper folders and shared spreadsheets to manage patient records.

The application provides a digital platform that allows authorised users to register new patients, search for existing patient records, update patient information, and delete records entered by mistake.

This project demonstrates how serverless cloud computing can support healthcare information management through scalable, cost-effective and managed AWS services.

2. Project Objectives

The main objectives of this project are to:

* Develop a cloud-based patient records management system.
* Reduce reliance on manual and paper-based record management.
* Enable healthcare staff to register new patients.
* Allow users to search for patient records using unique patient IDs.
* Support updating and deleting patient information.
* Implement a serverless architecture using AWS services.
* Apply Identity and Access Management (IAM) to control service permissions.
* Demonstrate how cloud computing can improve healthcare information management.
* Monitor application activities and errors using Amazon CloudWatch.

3. Problem Statement

Healthcare facilities often manage patient information using paper-based files and spreadsheets. These approaches can make it difficult to locate records quickly, maintain accurate information and coordinate patient admissions.

At Riverside General Hospital, the manual approach creates several challenges:

* Difficulty locating patient information when needed.
* Risk of errors during manual data entry.
* Delays when updating patient records.
* Difficulty maintaining organised patient information.
* Limited monitoring and centralised management.
* Security concerns associated with handling sensitive healthcare information.

The proposed system addresses these challenges by providing a centralised cloud-based application for managing patient records.

4. Proposed Solution

The proposed solution is a serverless patient records management application hosted on AWS.

The application provides four major functions:

1. Create: Register a new patient and save their information.
2. Read: Search for and retrieve an existing patient record.
3. Update: Modify patient information, including ward and admission status.
4. Delete: Remove a patient record entered by mistake.

These operations are commonly known as CRUD operations, meaning Create, Read, Update and Delete.

The system uses Amazon DynamoDB to store patient information, AWS Lambda to process application requests, Amazon API Gateway to connect the frontend to the backend, and Amazon S3 to host the web application.

5. AWS Architecture

The project uses a serverless architecture consisting of the following components:

             HEALTHCARE STAFF
                    |
                    |
              WEB BROWSER
                    |
                    |
                AMAZON S3
           Static Web Hosting
                    |
                    |
              API GATEWAY
                REST API
                    |
          ---------------------
          |         |         |
          |         |         |
       CREATE     GET      UPDATE
       PATIENT   PATIENT   PATIENT
          |         |         |
          |         |         |
          -------- DELETE -----
                    |
                    |
                AWS LAMBDA
          Serverless Processing
                    |
                    |
              AMAZON DYNAMODB
               PatientRecords
                    |
                    |
                CLOUDWATCH
            Logs and Monitoring
                  IAM
        Permissions and Access Control

AWS Services Used

AWS Service	Purpose
Amazon S3	Hosts the static healthcare web application.
Amazon API Gateway	Provides REST API endpoints for communication between the frontend and backend.
AWS Lambda	Executes the application logic for creating, retrieving, updating and deleting patient records.
Amazon DynamoDB	Stores patient information in a NoSQL database.
AWS IAM	Manages permissions and controls access to AWS resources.
Amazon CloudWatch	Collects Lambda logs and supports monitoring and troubleshooting.

6. Technologies Used

The project uses the following technologies:

* Amazon Web Services (AWS): Cloud infrastructure and managed services.
* HTML5: Structures the web application.
* CSS3: Provides the visual design and layout.
* JavaScript: Handles frontend interactions and API requests.
* Python: Implements the AWS Lambda functions.
* Boto3: Python SDK used by Lambda to interact with AWS services.
* Amazon DynamoDB: NoSQL database for patient records.
* API Gateway: Connects the web application to backend functions.
* Visual Studio Code: Used for project development and file management.
* Git and GitHub: Used for source code management and project documentation.

7. Patient Information Structure

The system stores patient information in an Amazon DynamoDB table named:

PatientRecords

The partition key is:

patientId

Each patient record contains the following fields:

Field	Description
patientId	Unique patient identification number.
firstName	Patient’s first name.
lastName	Patient’s last name.
dateOfBirth	Patient’s date of birth.
bloodType	Patient’s blood group.
primaryDiagnosis	Primary medical diagnosis.
attendingPhysician	Name of the attending physician.
ward	Hospital ward assigned to the patient.
admissionDate	Date the patient was admitted.
status	Patient’s current status.
weightKg	Patient’s weight in kilograms.
createdAt	Date and time the record was created.
updatedAt	Date and time the record was last updated.

All sample patient information used in this project is fictional.

8. Application Features

The application provides the following features:

Patient Registration

Healthcare staff can enter patient information through a web form and save the information to the DynamoDB database.

Patient Search

Users can search for a patient using the patient’s unique identification number.

Patient Record Update

Healthcare staff can update patient information, including the assigned ward and admission status.

Patient Record Deletion

The application allows users to remove incorrect patient records.

Input Validation

The backend checks required fields and validates incoming requests before saving information.

Duplicate Record Prevention

The application prevents a new patient from being registered with an existing patient ID.

Error Handling

The system returns appropriate HTTP response codes when requests succeed or fail.

9. API Endpoints

The application uses the following REST API endpoints:

HTTP Method	Endpoint	Function	Description
POST	/patients	CreatePatient	Registers a new patient.
GET	/patients/{patientId}	GetPatient	Retrieves a patient record.
PUT	/patients/{patientId}	UpdatePatient	Updates an existing patient record.
DELETE	/patients/{patientId}	DeletePatient	Deletes a patient record.

Expected HTTP Response Codes

Status Code	Meaning
200	Request completed successfully.
201	Patient record created successfully.
400	Invalid request or missing required information.
404	Patient record not found.
409	Duplicate patient record.
500	Internal server error.

10. Implementation Methodology

The project was implemented in six major phases.

Phase 1: Database Configuration

* Created an Amazon DynamoDB table named PatientRecords.
* Configured patientId as the partition key.
* Used String as the partition key data type.
* Retrieved the table’s Amazon Resource Name (ARN).

Phase 2: Permissions and Access Management

* Created an IAM policy named PatientRecordsTableAccess.
* Configured permissions for the required DynamoDB operations.
* Created an IAM role named patient-records-lambda-role.
* Attached the necessary permissions to the Lambda execution role.

Phase 3: Lambda Function Development

Four AWS Lambda functions were created using Python:

* CreatePatient
* GetPatient
* UpdatePatient
* DeletePatient

Each function performs a specific operation on the patient records stored in DynamoDB.

Phase 4: API Gateway Configuration

* Created a REST API named patient-records-api.
* Configured the required patient resources.
* Connected the API methods to their respective Lambda functions.
* Enabled Cross-Origin Resource Sharing (CORS).
* Deployed the API using the prod stage.

Phase 5: Frontend Development

The frontend was developed using:

* index.html
* styles.css
* app.js

The frontend communicates with API Gateway to perform patient registration, searching, updating and deletion.

Phase 6: Application Deployment

* Created an Amazon S3 bucket for the website.
* Uploaded the frontend files.
* Enabled static website hosting.
* Configured the website access policy.
* Tested the deployed application through its S3 website endpoint.

11. Testing and Results

The application is evaluated using a test matrix containing eight test cases.

The tests verify whether the system can successfully register, retrieve, update and delete patient records while handling duplicate and missing records correctly.

Test Matrix

No.	Test Action	Expected Result	Expected Status
1	Add Kwame Mensah (PT-1001).	Patient record created successfully.	201
2	Add the other two sample patients.	Both patient records created successfully.	201
3	Add PT-1001 again.	Duplicate patient record rejected.	409
4	Search for PT-1001 using lowercase letters.	Kwame’s patient details displayed.	200
5	Search for PT-1009.	Patient record not found.	404
6	Update the patient’s status to Discharged and ward to General.	Patient information updated successfully.	200
7	Delete PT-1001.	Patient record deleted successfully.	200
8	Search for PT-1001 again.	Patient record not found.	404

Note: The table shows the expected test results. Actual results should be confirmed against the tests performed before submission.

Evidence of Testing

The following screenshots should be added to demonstrate the application’s functionality:

* Screenshot of the completed test matrix.
* Screenshot showing successful patient registration.
* Screenshot showing patient search results.
* Screenshot showing successful patient record updates.
* Screenshot showing successful patient deletion.
* Screenshot showing the deployed healthcare application.

12. Security Considerations

Healthcare information is sensitive and requires appropriate protection.

The project demonstrates some important security practices:

* IAM permissions are restricted to the required DynamoDB table operations.
* Lambda functions use an IAM execution role instead of hard-coded AWS access keys.
* Backend validation checks required patient information.
* Duplicate patient records are rejected.
* Error handling helps identify unsuccessful operations.
* CloudWatch provides logs for troubleshooting.
* The application avoids printing complete patient records to CloudWatch logs.

Production Security Improvements

The current learning project is not a production-ready healthcare information system.

Before using a similar application in a real healthcare environment, additional security controls would be required, including:

* Amazon Cognito for staff authentication.
* API Gateway authorisation to restrict access to authenticated users.
* AWS Key Management Service (KMS) for customer-managed encryption keys.
* AWS CloudTrail data events for auditing access to patient records.
* DynamoDB point-in-time recovery for data protection.
* CloudFront and AWS Certificate Manager for secure HTTPS delivery.
* Appropriate backup, retention and access-control policies.

The project also considers the Ghana Data Protection Act, 2012 (Act 843), as an important legal consideration when handling personal and healthcare information.

13. Challenges and Lessons Learned

Challenges

Some of the technical areas that require careful configuration include:

* Configuring AWS services in the correct region.
* Setting up IAM policies and execution roles.
* Connecting Lambda functions to DynamoDB.
* Configuring API Gateway resources and methods.
* Enabling CORS for frontend and backend communication.
* Deploying the frontend through Amazon S3.
* Troubleshooting errors during integration and testing.

Lessons Learned

Through this project, I gained practical experience in:

* Building applications using serverless cloud architecture.
* Working with AWS managed services.
* Creating and configuring a NoSQL database.
* Implementing REST APIs.
* Developing backend functions using Python.
* Applying least-privilege access control.
* Testing application functionality.
* Monitoring cloud applications using CloudWatch.
* Understanding the importance of protecting sensitive healthcare information.

14. Future Improvements

The system can be improved by introducing additional features and AWS services.

Potential improvements include:

1. Amazon Cognito: Introduce secure authentication for healthcare staff.
2. AWS KMS: Improve encryption key management.
3. AWS CloudTrail: Provide an audit trail of access to patient records.
4. DynamoDB Point-in-Time Recovery: Support recovery of patient information.
5. Amazon CloudFront: Improve website delivery and support secure HTTPS configuration.
6. Amazon SNS: Send notifications when important patient events occur.
7. Appointment Management: Introduce a module for scheduling patient appointments.
8. Ward Dashboard: Allow staff to view patients grouped by hospital ward.
9. AWS SAM or CloudFormation: Automate the deployment of AWS resources.
10. Role-Based Access Control: Give nurses, administrators and other healthcare staff different permissions.

15. Project Scope and Limitations

This project focuses exclusively on healthcare and patient records management.

It demonstrates the use of AWS serverless services in developing a basic patient records application.

The project is an educational demonstration and is not intended for storing or processing real patient information.

The application should not be considered a fully compliant hospital information management system without additional security, privacy, auditing, operational and regulatory controls.

All sample organisations, patients and patient records used in the project are fictional.

16. Conclusion

The Serverless Patient Records System demonstrates how AWS cloud services can be combined to develop a healthcare information management application.

By integrating Amazon S3, API Gateway, AWS Lambda, DynamoDB, IAM and CloudWatch, the project provides a practical demonstration of serverless application development.

The system supports the basic operations required to manage patient records, including registration, retrieval, updating and deletion.

The project also highlights the importance of access control, monitoring, data protection and responsible handling of sensitive healthcare information.

Overall, this project has provided practical experience in cloud computing, serverless architecture, database management, API development and healthcare information security.

17. Project Reference

Project Guide: AWS Cloud Practitioner Final Project, Healthcare Track.

Healthcare Scenario: Riverside General Hospital.

Project Architecture: Amazon S3 + API Gateway + AWS Lambda + Amazon DynamoDB + IAM + CloudWatch.

Documentation: Healthcare Patient Records System Guide

Project Website: AWS Cloud Practitioner Final Project

⸻

Author

Patrick Kofi Toglah

Cybersecurity and Digital Forensics Student

Project: Serverless Patient Records System on AWS

Domain: Healthcare
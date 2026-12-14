

# n8n Lead Qualification & CRM Routing | HubSpot & Google Sheets

**Automated lead capture, lead scoring, qualification, and CRM routing using n8n, HubSpot, and Google Sheets.**

## Project Overview

I built and tested an n8n workflow that collects new leads through a registration form, evaluates their contact and business requirements, calculates a lead score, and routes each lead based on its qualification status.

The workflow has two main paths:

- **Qualified Leads:** Created or updated as contacts in HubSpot CRM.
- **Nurture Leads:** Added to Google Sheets for tracking and future follow-up.

This project demonstrates practical **n8n workflow automation, lead scoring, conditional logic, HubSpot CRM integration, and Google Sheets automation**.

## How the Workflow Works

### 1. New Lead Registration Form

A registration form collects contact information and business requirements from potential customers. This information provides the data needed for lead evaluation.

### 2. Lead Scoring and Qualification

The n8n workflow evaluates the submitted information and calculates a lead score. This helps determine whether a lead meets the qualification criteria.

### 3. Conditional Routing with IF Logic

An IF condition checks the lead score and qualification status, then directs the lead to the correct workflow path:

- **Qualified:** Continue to HubSpot CRM.
- **Nurture:** Continue to Google Sheets.

### 4. HubSpot CRM Contact Creation

Qualified leads are created or updated as contacts in HubSpot, helping keep potential customers organized in the CRM.

### 5. Google Sheets Nurture Tracking

Leads that do not meet the qualification criteria are recorded in Google Sheets for future review and follow-up.

### 6. Workflow Execution and Testing

The complete n8n workflow was executed and tested using sample lead information to verify both routing paths and their integration results.

## Workflow Test Results

Both workflow paths were tested successfully using sample lead data.

| Test Example | Lead Score | Qualification | Workflow Result |
|---|---:|---|---|
| Qualified lead | 100 | Qualified | Contact created in HubSpot |
| Nurture lead | 20 | Nurture | Record added to Google Sheets |

These tests demonstrate that the workflow can evaluate leads and send them to the appropriate destination based on the configured conditions.

## Project Evidence – Screenshots

The following screenshots show the practical implementation, workflow logic, and integration results.

### 1. Completed n8n Workflow Execution – Lead Qualification & CRM Routing

Shows the complete n8n workflow, including lead capture, scoring, conditional routing, and the two destination paths.

![main Completed Projects](main%20Completed%20Projects.jpg)

### 2. New Lead Registration Form – Contact and Business Requirements

Shows the form used to collect new lead contact details and business requirements before processing the information through n8n.

![New Lead Registration Form – Contact and Business Requirements](New%20Lead%20Registration%20Form%20%E2%80%93%20Contact%20and%20Business%20Requirements.jpg)

### 3. Lead Scoring and IF Condition – Qualified vs Nurture

Shows the lead-scoring logic and IF condition used to separate qualified leads from nurture leads and route them accordingly.

![Lead Scoring and IF Condition – Qualified vs Nurture](Lead%20Scoring%20and%20IF%20Condition%20%E2%80%93%20Qualified%20vs%20Nurture.jpg)

### 4. HubSpot Contact Created and Google Sheets Nurture Records

Shows the integration results: qualified leads in HubSpot CRM and nurture leads recorded in Google Sheets.

![HubSpot Contact Created and Google Sheets Nurture Records](HubSpot%20Contact%20Created%20and%20Google%20Sheets%20Nurture%20Records.jpg)

## Tools and Technologies

- **Workflow Automation:** n8n
- **CRM Platform:** HubSpot
- **Lead Capture:** Registration form
- **Lead Qualification:** Lead scoring and IF conditions
- **Data Management:** Google Sheets
- **Integration:** CRM contact creation and automated data routing

## Business Value

This automation provides a more organized way to manage incoming leads.

It helps businesses:

- Collect lead information through a structured form.
- Identify qualified prospects using lead-scoring rules.
- Separate qualified and nurture leads automatically.
- Keep qualified contacts organized in HubSpot CRM.
- Track nurture leads in Google Sheets.
- Reduce manual lead sorting and repetitive data entry.

The workflow can also serve as a starting point for more advanced CRM and sales automation systems.

## About This Project

**Role:** n8n Automation Developer | HubSpot CRM Integration Specialist  
**Project:** n8n Lead Qualification & CRM Routing with HubSpot and Google Sheets  
**Published on Upwork:** December 13, 2026

**Project Note:** This is a tested portfolio demonstration using sample data, not a claim of a live production deployment.

## Let's Connect

Need help with n8n workflow automation, HubSpot CRM integration, automated lead qualification, or Google Sheets workflows?

Feel free to connect and discuss your project.

## SEO Keywords

n8n automation, n8n workflow automation, HubSpot CRM integration, automated lead qualification, lead scoring automation, CRM workflow automation, Google Sheets integration, lead management automation, conditional routing, business process automation, n8n HubSpot integration.

## Upwork Portfolio

Explore my completed Upwork projects and client work:

[View My Completed Upwork Projects](https://www.upwork.com/freelancers/~010472b5935fc59690?p=1952349948856664064)

## Connect With Me

- **Upwork:** [View My Freelancer Profile](https://www.upwork.com/freelancers/~010472b5935fc59690)
- **LinkedIn:** [Connect With Me](https://www.linkedin.com/in/zerihun-abera13/)

Interested in n8n workflow automation, lead qualification, HubSpot CRM integration, or Google Sheets automation? Let's connect and build smarter business workflows!

## Project Hashtags

#n8n #HubSpot #CRMAutomation #WorkflowAutomation #LeadQualification #GoogleSheets #NoCodeAutomation #BusinessAutomation


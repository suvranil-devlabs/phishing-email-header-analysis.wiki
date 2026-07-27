Welcome to the SOAR Automation Workflows wiki!

MIR-SOAR Security Automation Playbooks
Overview
This repository documents a collection of MIR-SOAR (Security Orchestration, Automation and Response) automation playbooks developed to streamline Security Operations Center (SOC) workflows through integration with enterprise security platforms, email infrastructure, SIEM solutions, and threat intelligence services.
The automation framework enables rapid incident analysis, IOC enrichment, phishing investigation, sandbox-based malware analysis, and automated QRadar reference set management with minimal analyst intervention.
________________________________________
Key Capabilities
•	Automated IOC extraction from multiple data sources 
•	QRadar API integration for real-time offense ingestion 
•	Microsoft Graph API integration for automated mailbox monitoring 
•	GTI (VirusTotal) threat intelligence enrichment 
•	IBM X-Force Exchange reputation lookups 
•	Trend Micro DDAN sandbox integration 
•	Email authentication analysis (SPF, DKIM, DMARC) 
•	Automated IOC enrichment and scoring 
•	Automated verdict generation 
•	CSV parsing and IOC processing 
•	QRadar Reference Set automation 
•	Automated email reporting 
•	Service Desk notification workflows 
________________________________________
Platform Integrations
Platform	Purpose
IBM QRadar SIEM	Offense retrieval & Reference Set updates
Microsoft Graph API	Outlook mailbox ingestion
VirusTotal (GTI)	IOC reputation analysis
IBM X-Force Exchange	IP reputation enrichment
Trend Micro DDAN	Malware sandbox analysis
Outlook Report Spam Mailbox	User phishing submission
Service Desk	Automated incident notification
________________________________________
Implemented Playbooks
1. SIEM IP Threat Intelligence Playbook
Objective
Automatically retrieves VPN and DDI-related offenses from IBM QRadar, extracts IP indicators, performs threat intelligence enrichment, and generates analyst-ready reports.
Workflow
QRadar API
      │
      ▼
Retrieve VPN/DDI Offenses
      │
      ▼
Extract Source IPs
      │
      ▼
VirusTotal
IBM X-Force
      │
      ▼
Threat Enrichment
      │
      ▼
Automated Verdict Email
Features
•	Continuous QRadar polling 
•	Automated IOC extraction 
•	Reputation scoring 
•	Geo-location enrichment 
•	Historical IP analysis 
•	Automated reporting 
________________________________________
2. Phishing Domain Analysis Playbook
Objective
Automates domain extraction from user-reported phishing emails and evaluates malicious domains using GTI VirusTotal.
Supported Submission Methods
•	Outlook forwarded emails 
•	.eml attachments 
•	.msg attachments 
Processing Pipeline
User Reports Email
        │
        ▼
Report Spam Mailbox
        │
Microsoft Graph API
        │
        ▼
Email Parsing
        │
        ▼
Domain Extraction
        │
        ▼
VirusTotal Lookup
        │
        ▼
Consolidated Verdict Report
Included Analysis
•	SPF Validation 
•	DKIM Validation 
•	DMARC Validation 
•	Domain Reputation 
•	IOC Risk Score 
•	ASN 
•	Country 
•	Owner 
•	Last Analysis 
•	File Analysis 
•	DDAN Sandbox Results 
________________________________________
3. External IP Threat Intelligence Playbook
Automates ingestion of scheduled QRadar-generated CSV reports containing external IP addresses.
Workflow
QRadar
      │
Daily CSV
      │
      ▼
Report Spam Mailbox
      │
Microsoft Graph API
      │
      ▼
CSV Parsing
      │
      ▼
Extract External IPs
      │
      ▼
GTI Lookup
      │
      ▼
Consolidated Report
Features
•	Scheduled execution 
•	CSV processing 
•	GTI enrichment 
•	Automated reporting 
•	Service Desk integration 
•	Conditional SR creation 
________________________________________
4. Phishing IP Analysis Playbook
Extracts suspicious IP addresses from phishing emails and evaluates them using GTI VirusTotal.
Detection Sources
•	Email Headers 
•	Email Body 
•	Attachments 
•	Forwarded Emails 
•	.eml/.msg files 
Output
•	Threat Verdict 
•	Risk Score 
•	Geolocation 
•	ASN 
•	Severity 
•	Overall Risk Level 
________________________________________
5. Phishing URL Analysis Playbook
Automates malicious URL detection from reported phishing emails.
Workflow
Email Submission
      │
      ▼
Mailbox Monitoring
      │
      ▼
URL Extraction
      │
      ▼
Threat Intelligence Lookup
      │
      ▼
Consolidated Security Report
Intelligence Included
•	URL Reputation 
•	Risk Score 
•	Owner 
•	Country 
•	Historical Analysis 
•	Overall Verdict 
________________________________________
6. Attachment Hash Analysis (DDAN Sandbox)
Performs automated malware analysis on suspicious email attachments using Trend Micro DDAN Sandbox.
Supported Files
•	PDF 
•	DOC 
•	DOCX 
•	XLSX 
•	CSV 
•	ZIP 
•	TAR 
•	GZIP 
•	Executables 
•	Other supported attachment formats 
Workflow
Email Attachment
        │
        ▼
Attachment Extraction
        │
        ▼
Trend Micro DDAN
        │
        ▼
Sandbox Execution
        │
        ▼
Malware Verdict
        │
        ▼
Email Report
Output
•	SHA1 
•	File Hash 
•	Malware Name 
•	Detection Result 
•	Sandbox Report 
•	Overall Risk Level 
________________________________________
7. QRadar Reference Set Automation
Automates ingestion of IOC feeds into IBM QRadar Reference Sets.
Supported IOC Types
•	IP 
•	Domain 
•	URL 
•	MD5 
•	SHA1 
•	SHA256 
Supported Sources
•	CERT-In 
•	NCIIPC 
•	GSOC 
•	CSIRT-Fin 
•	IBCART 
•	CSITE 
•	Visa MISC Advisories 
Supported Methods
Manual Upload
Threat Advisory
        │
        ▼
CSV Preparation
        │
        ▼
MIR-SOAR Upload
        │
        ▼
QRadar Reference Set
Automated Upload
Threat Advisory Email
        │
CSV Attachment
        │
        ▼
Report Spam Mailbox
        │
Microsoft Graph API
        │
        ▼
IOC Parsing
        │
        ▼
QRadar API
        │
        ▼
Reference Set Update
________________________________________
Supported IOC Types
•	IPv4 
•	Domains 
•	URLs 
•	MD5 
•	SHA1 
•	SHA256 
Private IP addresses are excluded during automated IOC ingestion.
________________________________________
Supported File Formats
•	CSV 
•	XLSX 
•	PDF 
•	DOC 
•	DOCX 
•	TXT 
•	ZIP 
•	TAR 
•	TAR.GZ 
•	TGZ 
________________________________________
Email Authentication Validation
Each phishing investigation validates:
•	SPF 
•	DKIM 
•	DMARC 
These authentication results are included in the final consolidated security verdict.
________________________________________
Automation Workflow
User / QRadar / Advisory
          │
          ▼
Microsoft Graph API
          │
          ▼
MIR-SOAR Ingestion
          │
          ▼
IOC Extraction
          │
          ▼
Threat Intelligence
(VirusTotal / X-Force / DDAN)
          │
          ▼
IOC Enrichment
          │
          ▼
Risk Evaluation
          │
          ▼
Automated Verdict Report
          │
          ▼
SOC Analysts
________________________________________
Automation Highlights
•	Fully automated email ingestion 
•	Microsoft Graph API integration 
•	QRadar REST API integration 
•	Threat intelligence correlation 
•	IOC extraction from multiple sources 
•	Automated enrichment 
•	Dynamic malware sandbox analysis 
•	Automated reporting 
•	Reference Set synchronization 
•	Service Desk workflow integration 


________________________________________
Benefits
•	Reduced manual SOC effort 
•	Faster threat investigation 
•	Standardized incident response 
•	Automated IOC enrichment 
•	Improved phishing detection 
•	Centralized threat intelligence 
•	Real-time QRadar updates 
•	Consistent reporting 
•	Scalable automation framework 
•	Enhanced SOC operational efficiency 
________________________________________
Repository Highlights
•	End-to-end SOC automation workflows 
•	QRadar and Microsoft Graph API integrations 
•	Threat intelligence enrichment 
•	IOC extraction and validation 
•	Automated phishing investigation 
•	Attachment sandbox analysis 
•	Automated QRadar Reference Set management 
•	Consolidated security reporting 
•	Reduced manual SOC effort through orchestration and automation

________________________________________
Technology Stack

The MIR-SOAR automation framework integrates with multiple enterprise security technologies to orchestrate threat detection, enrichment, and incident response.

| Category | Technologies |
|----------|--------------|
| **SOAR Platform** | MIR-SOAR |
| **SIEM** | IBM QRadar |
| **Email Integration** | Microsoft Graph API |
| **Threat Intelligence** | VirusTotal, Google Threat Intelligence (GTI), IBM X-Force Exchange |
| **Malware Analysis** | Trend Micro DDAN |
| **APIs** | REST APIs |
| **Data Exchange** | CSV, JSON |
| **Authentication** | OAuth 2.0, API Authentication |
| **Reporting** | Automated Email Notifications |


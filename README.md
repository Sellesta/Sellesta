# Moses Wanjema — Engineering Portfolio

**Role Focus:** Senior Full-Stack & Cloud Software Engineer (TypeScript, Python, AWS, AI-Assisted Development)\
**Location:** Nanyuki / Nairobi, Kenya\
**GitHub:** [github.com/Sellesta](https://github.com/Sellesta)\
**LinkedIn:** [linkedin.com/in/moses-wanjema-a43253133](https://linkedin.com/in/moses-wanjema-a43253133)\
**Contact:** chegemoses2@gmail.com | +254 708 960 230

---

## Overview

I build full-stack web applications, backend APIs, data/analytics pipelines, and cloud-hosted services using **TypeScript, JavaScript, Python, Next.js, Django, FastAPI, Flask, PostgreSQL, and AWS**. My work spans product shipping and institutional rollouts, third-party and healthcare API integrations, containerized CI/CD workflows, production incident root-cause analysis (RCA), and AI-assisted development backed by structured code verification.

> **Note for Hiring Teams & Reviewers (including brightTARS Technologies):** This portfolio organizes concrete engineering artifacts across five core areas, clearly distinguishing production/pilot systems from reference/PoC architectures and coursework labs.

---

## 1. Full-Stack Product Architecture & Institutional Rollout — Garrison

* **Repository:** [github.com/Sellesta/SemaSmart](https://github.com/Sellesta/SemaSmart)
* **Stack:** Next.js, TypeScript, PostgreSQL, Drizzle ORM, Clerk

### Architecture & Key Contributions

* **Application & Data Modeling:** Adapted and extended full-stack web workflows backed by PostgreSQL, Drizzle ORM schemas, and Clerk authentication.
* **System & Business Process Design:** Produced UML diagrams to document domain models and BPMN workflows to map school onboarding and administrative operations.
* **Commercial Licensing Transition:** Re-architected billing and access workflows from individual student subscriptions to institutional school licensing and direct school invoicing.
* **End-to-End Rollout & Sign-Off:** Led deployment, user acceptance testing, and iterative post-release fixes across a **565-student school pilot**, carrying the rollout through to **school board sign-off**.

---

## 2. Healthcare & Regulated-Data Workflows

### Featured Projects

* **Softheon Integration Sandbox** ([github.com/Sellesta/Softheon-Integration-Sandbox](https://github.com/Sellesta/Softheon-Integration-Sandbox)) — Python and SQL integration pipeline extracting member records from PostgreSQL and pushing normalized JSON payloads to the Softheon API around healthcare marketplace enrollment and billing workflows.
* **CheckUp! Health-Tracking App** ([github.com/Sellesta/CheckUp-Android-Health-Tracking-App](https://github.com/Sellesta/CheckUp-Android-Health-Tracking-App)) — Java/Android personal health-tracking application with Firebase authentication, provider lookup, health logs, and appointment preparation workflows, piloted and iteratively maintained across **50+ test users**.

### Data Safety & Engineering Practices

* **Synthetic Fixtures Only:** All public repositories and walkthroughs rely strictly on synthetic, non-production test records—isolating sensitive and health-related fields from source control and demo environments.
* **Integration Discipline:** Emphasizes explicit payload schema mapping, HTTP status and retry/error handling, and clear boundaries around sensitive data.

---

## 3. AWS Cloud Hosting, IaC & Data Pipeline Architecture

### Production Experience & Repositories

* **Cloud Data & Reporting Engineering (Amazon):** Built, deployed, and supported cloud data pipelines and reporting services using Apache Airflow, Celery, Django, PostgreSQL, SQL Server, and AWS (**S3, Glue, Athena, Redshift**), including root-cause analysis (RCA) and incident response for production workloads.
* **AWS EC2 Application Hosting & Modernization:** Migrated and hosted a Flask (WSGI) and MySQL Multi-Layer Perceptron web application on AWS EC2 (`Ubuntu 22.04 LTS`), configuring Elastic IP, Security Groups (ports `22`, `80`, `443`), Python virtual environments, and AWS CloudWatch CPU/instance health monitoring.
* **AWS Data Pipeline & EC2 Infrastructure (Reference/PoC)** ([github.com/Sellesta/aws-data-pipeline-ec2-infra](https://github.com/Sellesta/aws-data-pipeline-ec2-infra) & [github.com/Sellesta/AWS-Batch-Data-Processing-Pipeline](https://github.com/Sellesta/AWS-Batch-Data-Processing-Pipeline)) — Codified modular Terraform PoC templates (`networking`, `ec2`, `rds`, `s3`), parameterized EC2 bootstrap scripts (`scripts/bootstrap.sh.tpl`), Docker Compose Apache Airflow (`CeleryExecutor` + Redis), `dbt` transformations (`staging` and `marts`), and `Great Expectations` validation suites.
* **Reddit Data Pipeline** ([github.com/Sellesta/Reddit-Data-Pipeline-with-Airflow-Celery-PostgreSQL-S3-AWS-Glue-Athena-and-Redshift](https://github.com/Sellesta/Reddit-Data-Pipeline-with-Airflow-Celery-PostgreSQL-S3-AWS-Glue-Athena-and-Redshift)) — Containerized Airflow, Celery, and PostgreSQL pipeline integrated with AWS S3, Glue, Athena, and Redshift, paired with a TypeScript CLI companion.

### Scope & Transparency Boundaries

* **AWS Architecture & IaC Scope:** Production AWS experience centers on data pipelines/warehouse services (`S3`, `Glue`, `Athena`, `Redshift`) and single-instance `EC2`/IaaS hosting with `CloudWatch` monitoring. The Terraform modules in `aws-data-pipeline-ec2-infra` and `AWS-Batch-Data-Processing-Pipeline` are self-authored reference/PoC templates rather than legacy enterprise production IaC.
* **GCP & External Systems:** Earlier GCP HTTP load balancing and Stackdriver/Cloud Monitoring artifacts reflect guided coursework/lab exercises. External public-sector health engagements (such as Laikipia County Health System) are omitted from active claims pending verified personal contribution scope, dates, and reference confirmation.

---

## 4. CI/CD Pipelines & Engineering Quality

* **Automated Pull Request Gates:** Uses GitHub Actions workflows (e.g., `.github/workflows/ci.yml`) to run linting (`flake8`), automated unit/DAG integrity tests (`pytest`), and transformation validation (`dbt parse`) on pull requests prior to merge.
* **Controlled Release Workflows:** Separates validation jobs from deployment execution (`.github/workflows/deploy.yml` and `scripts/deploy.sh`) to support repeatable rolling updates and safe rollbacks.
* **Operational Reliability Habits:** Combines strict typing, schema contracts, `Great Expectations` data checks, reproducible run/decision logs, and structured root-cause analysis (RCA) to maintain system stability.

---

## 5. AI-Assisted Development & Quality Verification

* **ReportNow** ([github.com/Sellesta/Instant-Anonymous-Incident-Reporting](https://github.com/Sellesta/Instant-Anonymous-Incident-Reporting)) — Next.js, TypeScript, Docker, and NextAuth web application integrating the Gemini API to analyze uploaded images and draft structured incident reports with mandatory human-in-the-loop review and editing before submission.
* **AI Development Tooling:** Uses LLM assistants and APIs—including Claude, Gemini, Groq/Llama 3, Replit, and Lovable—to accelerate prototyping, boilerplate scaffolding, refactoring, and test generation.

### Verification Protocol for AI-Generated Code

1. **Control Flow & Edge-Case Review:** Manually trace business logic, authentication/authorization boundaries, error handling, and failure states.
2. **Type, Schema & Contract Validation:** Enforce TypeScript types, API request/response schemas, SQL/ORM constraints, and environment variable isolation.
3. **Automated Build & Test Execution:** Run linters, unit/integration tests, and Docker/application builds in CI before merging any AI-assisted changes.

---

## Education & Credentials

* **Master of Science in Artificial Intelligence** — The University of Texas at Austin (Jan 2026 – Present)
* **Bachelor of Science in Information Technology (Honours)** — Kibabii University, Kenya (2019 | GPA: 3.8/5.0, Dean's List)
* **Certifications & Honors:**
  * **AWS Certified Machine Learning – Specialty**
  * **Master Data Engineering** — LinkedIn Learning (Nov 2026; 21h across Python, Data Engineering, Apache Kafka, Big Data, Scalable Web Applications) — [Verify Certificate](https://www.linkedin.com/learning/certificates/8313682678e5abca3cd936991221bfda8f07f832b6ab3193b5ee97bb171890df)
  * **Practical GitHub Actions** — LinkedIn Learning (2026)
  * **1st Place, DevPost Hackathon** — AI-powered social "Talk" application

I won the Vet2TechChatbox AI Chatbot Hackathon, and contributed to a Guinness World Records™ title for the Largest Online AI Hackathon at the Kanz AI Hackathon (July 2026) [certificate](https://try.ka.nz/certificate/KANZ-GWR-B972C33B59?certificate_type=gwr2&recipient_name=Moses+Wanjema&issue_date=July+15%2C+2026&certificate_id=KANZ-GWR-B972C33B59).

I build in the open at [github.com/Sellesta](https://github.com/Sellesta) and share work on [Hugging Face](https://huggingface.co/sellestas).

🌍 Interested? Let's connect & discuss:

[linkedin](https://www.linkedin.com/in/moses-wanjema-a43253133/) • [portfolio](https://datascienceportfol.io/brilliantpenman) • [devpost](https://devpost.com/Sellesta)

![Profile Views](https://komarev.com/ghpvc/?username=Sellesta&color=1f6feb&style=flat-square&label=)

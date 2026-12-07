# CAREER-OPS: BUILD A COMPLETE AUTONOMOUS CAREER RESEARCH, JOB DISCOVERY, MATCHING AND APPLICATION SYSTEM

## PRIMARY INSTRUCTION

You are working inside the existing Career-Ops repository:

https://github.com/career-ops-hq/career-ops

Your task is to transform the existing project into a comprehensive AI-powered career research, job discovery, eligibility assessment, networking, application preparation and job tracking system.

**CRITICAL: Work directly inside the ROOT of the existing Career-Ops repository.**

I am NOT asking you to create:
- A new standalone application.
- A separate repository.
- A second dashboard unrelated to the existing system.
- A duplicate implementation of functionality that already exists.

You must extend the existing Career-Ops architecture, reuse existing agents, skills, workflows, scripts, integrations and storage mechanisms wherever possible.

You may create additional directories, files, modules, databases, integrations and configuration files when genuinely necessary, but they must integrate into the existing project structure.

Do not rewrite functioning components simply because you prefer another implementation.

First understand the existing codebase. Then design and implement the expansion.

The ultimate objective is to create an AI career agent that independently researches companies, finds jobs for which I am eligible, evaluates my competitiveness, identifies networking opportunities, prepares applications and manages my entire job search.

---

# PART 1: UNDERSTAND MY CANDIDATE PROFILE

Before conducting any job research, inspect all available candidate information.

Look for:
- My resume.
- Existing resume versions.
- Portfolio and GitHub projects.
- Existing application documents.
- Career-related notes.
- Existing candidate profiles and configuration files.
- Relevant project documentation.

Use the actual documents as the primary source of truth.

Do not invent or exaggerate qualifications.

### Education

- Bachelor's degree in Computer Science Engineering.
- Master's degree in Business Analytics with an AI specialization.
- University of Louisville and Anurag University.

### Professional experience

Data Analyst Intern — Sri Sindhu Infra.

Relevant experience:
- Processed approximately 15,000 operational and financial records.
- Python and Pandas data cleaning and transformation.
- Data validation and quality improvements.
- Financial and operational analysis.
- Power BI dashboards.
- Reporting automation.

### Technical background

Python, SQL, Java, JavaScript/TypeScript, Pandas, Scikit-learn, Power BI, Tableau, machine learning, NLP, Generative AI, LLMs, RAG, data analytics and application development.

Cloud background:
- AWS Certified AI Practitioner.
- AWS Developer Associate training.
- Foundational understanding of AWS cloud services and application development.
- Learning-level familiarity with EC2, Lambda, Docker and Kubernetes.

Clearly distinguish:
1. Professional experience.
2. Internship experience.
3. Independent projects.
4. Academic projects.
5. Certifications actually obtained.
6. Training and coursework.
7. Technologies I am familiar with but have not professionally used.

### Relevant projects

Inspect the actual project files and documentation for:

1. Smart Customer Support Assistant — Python, Microsoft Foundry, GPT-5 mini, RAG and evaluation.
2. Financial Risk Analytics Dashboard — SEC EDGAR, Yahoo Finance, Streamlit and financial risk analysis.
3. AI-Based Resume Screening — NLP, TF-IDF, K-Means, LDA and classification.
4. Other projects found in my repositories and resume.

Create a structured candidate profile that can be updated without editing source code.

The profile should contain skills, experience, education, certifications, projects, preferred industries, job titles, locations, compensation and work preferences.

---

# PART 2: BUILD A CONFIGURABLE CAREER PREFERENCE SYSTEM

Create a configuration system for my job search.

Initial preferences:

- Base location: Louisville, Kentucky, USA.
- Work authorization: US citizen.
- Desired annual base salary: $80,000 minimum initial target.
- Seniority: Entry-level, junior, associate and new graduate.
- Work arrangements: Remote, hybrid and suitable on-site roles.
- Employment preference: Full-time.
- Also consider internships and contract opportunities when relevant.

These must be editable preferences, not hardcoded restrictions.

Create configurable fields for:

- Minimum salary.
- Target salary.
- Maximum salary.
- Location preferences.
- States and metropolitan areas.
- Remote/hybrid/on-site.
- Willingness to relocate.
- Employment type.
- Experience level.
- Preferred industries.
- Preferred company sizes.
- Job titles.
- Technologies.
- Companies to prioritize.
- Companies to exclude.
- Benefits and other preferences.

Do not automatically assume that I am willing to relocate anywhere. Provide a configurable relocation preference.

Allow salary comparisons to distinguish base salary, total compensation, bonuses and equity.

---

# PART 3: BUILD AN INTELLIGENT JOB TITLE DISCOVERY ENGINE

Do not restrict the system to the titles already listed in my profile.

Identify relevant roles based on the actual responsibilities and skills required.

Explore these categories:

### AI and Generative AI
- AI Engineer.
- Junior AI Engineer.
- Applied AI Engineer.
- Generative AI Engineer.
- AI Analyst.
- AI Implementation Specialist.
- AI Automation Engineer.
- LLM Engineer.
- Associate AI Consultant.
- Forward Deployed AI Engineer.
- Forward Deployed AI Analyst.

### Data and Analytics
- Data Analyst.
- Business Analyst.
- Business Intelligence Analyst.
- Junior Data Engineer.
- Associate Data Engineer.
- Analytics Engineer.
- Financial Data Analyst.
- Risk Analyst.
- Product Analyst.

### Cloud and Software
- Associate Cloud Engineer.
- Junior Cloud Engineer.
- AWS Engineer.
- Associate Software Engineer.
- Junior Python Developer.
- Application Developer.
- Technical Analyst.
- Cloud Support Engineer.

### Consulting and Technology
- AI Transformation Consultant.
- Technology Consultant.
- Associate Technology Consultant.
- Data and AI Consultant.
- Technical Business Analyst.
- AI Solutions Analyst.

Discover additional relevant titles.

Do not recommend jobs solely because their titles sound relevant. Evaluate their actual responsibilities and technical requirements.

Prioritize positions that are realistic for an early-career candidate.

---

# PART 4: AUTONOMOUS COMPANY RESEARCH

This is a major part of the system.

I want the agent to discover companies independently, not just search for individual job advertisements.

Build a company research engine that identifies organizations likely to hire someone with my background.

Research companies across three categories:

### A. Small companies and startups
- Early-stage startups.
- Small technology companies.
- AI startups.
- SaaS companies.
- Healthcare technology startups.
- Data and analytics companies.
- AI consulting firms.
- Technology service providers.

### B. Mid-sized organizations
- Growing technology companies.
- Mid-sized consulting firms.
- AI and data companies.
- Cloud service providers.
- Financial technology companies.
- Healthcare technology companies.

### C. Large organizations
- Established technology companies.
- Enterprise software organizations.
- Financial institutions.
- Consulting companies.
- Healthcare organizations.
- Major corporations with graduate and associate hiring programs.

Give particular attention to small and mid-sized companies because I want to discover opportunities beyond the most obvious large employers.

Do not exclude large organizations.

For every company, collect:

- Company name.
- Official website.
- Careers page.
- Headquarters.
- Office locations.
- Company size.
- Industry.
- Main products and services.
- Relevant technology stack, when publicly documented.
- Current hiring activity.
- Relevant departments.
- Relevant job openings.
- Application links.
- Publicly available hiring contacts.
- Company LinkedIn page.
- Research source.
- Date last verified.

Identify companies even when they do not currently have a suitable vacancy, but clearly mark them as prospective networking targets rather than active job opportunities.

---

# PART 5: AUTONOMOUS JOB DISCOVERY

Build a job discovery engine that continuously searches for new openings.

Use legitimate and permitted sources, including:

- Official company career pages.
- Greenhouse.
- Lever.
- Ashby.
- Workday.
- Other accessible ATS platforms.
- Public job feeds.
- LinkedIn and Indeed through permitted integrations.
- Other relevant job boards.

Requirements:

1. Search multiple job titles and keyword variations.
2. Retrieve the full job description.
3. Extract all required and preferred qualifications.
4. Extract location and work arrangement.
5. Extract salary information.
6. Extract experience requirements.
7. Identify certifications and education requirements.
8. Identify work authorization restrictions.
9. Identify application deadlines.
10. Check whether the posting is still active.
11. Detect duplicates.
12. Preserve the original application URL.
13. Record the source and date discovered.

Do not rely on one job board.

Do not bypass CAPTCHAs, access controls, authentication requirements or website restrictions.

Where APIs are unavailable, use permitted public sources and clearly report coverage limitations.

Create scheduled searches so the agent can discover new opportunities without requiring me to start every search manually.

---

# PART 6: ELIGIBILITY ASSESSMENT ENGINE

This is one of the most important features.

I do not want a list of jobs that merely sound relevant.

I want a list of jobs for which I am genuinely eligible.

For each position, compare my candidate profile against every relevant requirement in the job description.

Classify requirements into:

- Mandatory qualifications.
- Preferred qualifications.
- Technical requirements.
- Educational requirements.
- Experience requirements.
- Certifications.
- Location requirements.
- Work authorization.
- Security clearance.
- Other eligibility restrictions.

For every requirement, determine:

- Fully satisfied.
- Partially satisfied.
- Not satisfied.
- Unknown / requires verification.

Distinguish between:

1. Hard disqualifiers.
2. Significant gaps.
3. Preferred skills.
4. Skills that can reasonably be learned.
5. Requirements that are not actually mandatory.

Do not automatically reject a job because I do not have every preferred skill.

However, do not recommend jobs requiring mandatory qualifications I clearly lack.

Generate an eligibility assessment for every job.

---

# PART 7: JOB MATCHING AND APPLICATION PRIORITIZATION

Build a transparent scoring engine.

Each job should receive:

### 1. Resume match score
Measures how well my actual background aligns with the job.

### 2. Eligibility score
Measures whether I satisfy the mandatory requirements.

### 3. Technical match score
Measures alignment between required technologies and my experience.

### 4. Experience match score
Measures whether my professional, internship and project experience is appropriate.

### 5. Compensation match
Measures whether the salary aligns with my preferences.

### 6. Application priority score
Determines whether spending time applying is worthwhile.

Use configurable weights.

For every job, explain:

- Why I match.
- Which resume experiences support the match.
- Which requirements I lack.
- Whether those gaps are critical.
- Whether I am overqualified or underqualified.
- Potential rejection reasons.
- Whether the company appears suitable.
- Whether I should apply.

Classify opportunities:

- Excellent match.
- Strong match.
- Moderate match.
- Weak match.
- Not eligible.

Do not confuse a resume match score with the probability of receiving an interview or offer.

Only estimate hiring or shortlisting probabilities when there is sufficient historical outcome data. Show uncertainty and sample size.

---

# PART 8: COMPANY AND CONTACT RESEARCH

For relevant companies, identify publicly available professional contacts.

Prioritize:

- Recruiters.
- Talent acquisition specialists.
- University recruiters.
- Hiring managers.
- Engineering managers.
- AI team leads.
- Data team leads.
- Technical recruiters.
- Relevant employees who may provide career guidance.

Collect publicly available information only:

- Name.
- Professional role.
- Company.
- Public professional profile.
- Public business contact information, if explicitly available.
- Relevant department.
- Source URL.
- Date verified.

Do not guess email addresses or present inferred contact information as verified.

Do not collect sensitive personal information.

For each contact, explain why the person is relevant to the opportunity.

Prioritize meaningful professional connections rather than mass outreach.

---

# PART 9: NETWORKING AND COFFEE-CHAT SYSTEM

Create a networking workflow.

For selected companies, generate personalized outreach drafts for:

- Coffee-chat requests.
- LinkedIn connection requests.
- Recruiter introductions.
- Hiring manager introductions.
- Informational interviews.
- Follow-up messages.
- Job inquiry emails.

Personalize each message using:

- The person's professional role.
- The company's work.
- Relevant job opportunities.
- My background.
- Shared professional interests, when genuinely supported.

Messages should be concise, natural and specific.

Do not send messages automatically without my approval.

Track:

- Contact identified.
- Connection requested.
- Message drafted.
- Message sent.
- Response received.
- Follow-up due.
- Conversation completed.
- Referral received.

---

# PART 10: APPLICATION PREPARATION AGENT

For every high-priority opening:

1. Retrieve the job description.
2. Identify important requirements and keywords.
3. Select the most relevant resume version.
4. Generate a tailored resume.
5. Generate a cover letter where appropriate.
6. Prepare an application message.
7. Identify potential screening questions.
8. Prepare interview topics.
9. Identify technical skills to revise.
10. Store the complete application package.

Maintain an untouched master resume.

Never invent achievements, experience, certifications, employment history or technical skills.

Keep all application materials organized by company, job title and application date.

---

# PART 11: APPLICATION AUTOMATION

Create an application assistant that can navigate supported job application portals where permitted.

It should be capable of:

- Opening application links.
- Reading application forms.
- Identifying required fields.
- Populating information from my verified candidate profile.
- Selecting appropriate resume and cover letter files.
- Preparing screening question responses based on my actual experience.
- Identifying missing information.
- Saving an application draft where supported.

IMPORTANT:

Never submit an application without my explicit approval.

Never accept legal declarations, consent agreements or terms on my behalf without approval.

Never fabricate answers.

Never misrepresent my experience.

Provide a final review screen before submission.

Application workflow:

DISCOVERED → ELIGIBILITY CHECK → ANALYZED → PRIORITIZED → SHORTLISTED → MATERIALS PREPARED → AWAITING APPROVAL → APPLIED → ASSESSMENT → INTERVIEW → OFFER / REJECTED.

---

# PART 12: DATABASE AND EXCEL EXPORT

I specifically want a structured database and exportable Excel workbook.

Create separate but linked datasets or sheets.

### Sheet 1: Company Master Database

Company name, size, industry, headquarters, locations, website, careers page, company description, hiring activity and research date.

### Sheet 2: Job Opportunities

Company, job title, location, salary, employment type, seniority, experience requirements, application URL, posting date, source and status.

### Sheet 3: Eligibility Assessment

Job ID, mandatory requirements, satisfied requirements, missing requirements, eligibility decision and explanation.

### Sheet 4: Job Matching

Resume match, technical match, experience match, salary match, priority score and recommendation.

### Sheet 5: Professional Contacts

Name, designation, company, professional profile, public contact details, source and relevance.

### Sheet 6: Networking Tracker

Contact, outreach type, message status, response, follow-up date and notes.

### Sheet 7: Application Tracker

Company, role, application date, resume version, cover letter, application stage, assessment and interview details.

### Sheet 8: Rejections and Outcomes

Company, role, outcome, rejection reason, feedback and lessons.

### Sheet 9: Skill Gap Analysis

Frequently required skills, my current proficiency, missing skills, priority and learning recommendations.

Provide filters, sorting, deduplication and export functionality.

Do not overwrite existing data when updating the database.

---

# PART 13: DASHBOARD

Integrate the functionality into the existing Career-Ops interface.

Do not create a disconnected dashboard.

The dashboard should show:

### Job discovery
- Jobs discovered today.
- New openings this week.
- Active opportunities.
- Duplicate or expired listings.

### Eligibility
- Fully eligible jobs.
- Partially eligible jobs.
- Ineligible jobs.
- Jobs requiring manual verification.

### Matching
- Best matching opportunities.
- Highest priority applications.
- Jobs by category.
- Jobs by salary.
- Jobs by location.

### Company research
- Companies discovered.
- Small companies.
- Mid-sized companies.
- Large companies.
- Companies currently hiring.

### Networking
- Contacts identified.
- Outreach drafts.
- Pending responses.
- Follow-ups.

### Applications
- Applications submitted.
- Upcoming assessments.
- Interviews.
- Offers.
- Rejections.

### Career intelligence
- Most frequently required skills.
- Emerging skill gaps.
- Best-performing job categories.
- Resume performance.
- Application conversion rates.

---

# PART 14: FEEDBACK AND LEARNING ENGINE

The system must learn from actual application outcomes.

Track:

- Applications submitted.
- Assessment invitations.
- Recruiter responses.
- Interview invitations.
- Rejections.
- Offers.
- Time to response.
- Job category performance.
- Company size performance.
- Location performance.
- Resume version performance.

Use the data to identify:

- Which job categories produce the best results.
- Which company sizes respond most often.
- Which resume versions perform better.
- Which technical skills repeatedly appear.
- Which application strategies should change.

Do not claim statistical significance from small datasets.

Do not automatically change my preferences without allowing me to review the change.

---

# PART 15: AGENT ARCHITECTURE

Inspect the current Career-Ops agent architecture before introducing new agents.

Where appropriate, implement specialized capabilities for:

1. Candidate Profile Agent.
2. Company Research Agent.
3. Job Discovery Agent.
4. Eligibility Assessment Agent.
5. Job Matching Agent.
6. Professional Contact Research Agent.
7. Networking Agent.
8. Resume and Cover Letter Agent.
9. Application Preparation Agent.
10. Application Tracking Agent.
11. Career Analytics Agent.

These do not necessarily need to be separate deployed agents. Reuse the existing agent and skill architecture where that is more efficient.

Create a shared candidate profile and persistent memory so all components use consistent information.

Ensure agents can communicate through structured data rather than repeatedly generating unstructured text.

---

# PART 16: TECHNICAL IMPLEMENTATION

Follow the existing repository's conventions and technology stack.

Before adding infrastructure, determine what the current project already supports.

Requirements:

- Modular architecture.
- Persistent storage.
- Reliable job deduplication.
- API integrations.
- Scheduled background execution.
- Retry handling.
- Rate limiting.
- Logging.
- Error handling.
- Secure credentials management.
- Environment variables.
- Automated testing.
- Data validation.
- Documentation.
- Export functionality.
- Backup and recovery.

Evaluate whether existing storage can support the new workflows.

If a database is necessary, choose one compatible with the existing architecture.

If a background task queue or scheduler is needed, integrate it without introducing unnecessary complexity.

Do not introduce expensive services or paid APIs without documenting the cost and requesting approval.

Support different LLM providers where practical.

---

# PART 17: TESTING AND RELIABILITY

Create tests for:

- Resume parsing.
- Candidate profile extraction.
- Job discovery.
- Job deduplication.
- Eligibility assessment.
- Job scoring.
- Salary filtering.
- Location filtering.
- Company categorization.
- Contact data validation.
- Application document generation.
- Application tracking.
- Database updates.
- Export functionality.
- Error recovery.

Test using sample job descriptions.

Include examples of:
- A strong match.
- A partially eligible job.
- A job with a mandatory missing qualification.
- A job with no disclosed salary.
- A duplicate listing.
- An expired opening.
- A job with unclear eligibility requirements.

Never use fabricated test results as actual hiring outcomes.

---

# PART 18: IMPLEMENTATION PROCESS

Follow this order.

### Phase 1: Repository audit

- Inspect all files.
- Read the README.
- Read architecture documentation.
- Understand existing agents and workflows.
- Identify existing job discovery functionality.
- Identify existing application tracking.
- Identify reusable components.
- Identify missing capabilities.

Produce a concise implementation plan.

### Phase 2: Candidate profile and preferences

Build a persistent candidate profile and configurable preference system.

### Phase 3: Company research

Build company discovery, segmentation and company databases.

### Phase 4: Job discovery

Implement multi-source job discovery and deduplication.

### Phase 5: Eligibility and matching

Implement mandatory requirement checks, scoring and application prioritization.

### Phase 6: Networking

Implement professional contact research and outreach preparation.

### Phase 7: Application preparation

Implement resume tailoring, cover letters and application packages.

### Phase 8: Application workflow

Implement approval-based application assistance and tracking.

### Phase 9: Dashboard and analytics

Integrate all functionality into the existing interface.

### Phase 10: Testing and documentation

Run tests, fix issues, document configuration and prepare the system for actual use.

Do not stop after writing the plan.

Continue implementing the phases.

If the task is too large for one execution, preserve progress in the repository, update a persistent implementation checklist and continue from the next incomplete task.

---

# PART 19: CODING AGENT OPERATING RULES

These rules are mandatory.

1. Work in the current repository root.
2. Do not create another project or repository.
3. Preserve all existing functionality.
4. Do not delete existing features without a demonstrated reason.
5. Do not overwrite user data or existing configuration.
6. Inspect before modifying.
7. Reuse existing functionality wherever possible.
8. Add files only when necessary.
9. Do not leave core functionality as TODO comments or placeholder implementations.
10. Do not claim a feature works until it has been tested.
11. Do not invent API integrations.
12. Clearly identify services that require credentials.
13. Never expose secrets.
14. Do not submit job applications or contact people without approval.
15. Do not bypass website restrictions.
16. Keep implementation documentation updated.
17. Maintain a persistent progress checklist.
18. Run tests after meaningful changes.
19. Explain architectural decisions.
20. Report incomplete features honestly.

Before modifying the repository, inspect its Git status and existing changes. Do not discard or overwrite unrelated work.

Create a dedicated feature branch if appropriate.

---

# FINAL SUCCESS CRITERIA

The finished Career-Ops system should allow me to:

1. Open the existing project.
2. Maintain my candidate profile and preferences.
3. Start or schedule an autonomous job search.
4. Discover companies I might never have found manually.
5. Separate small, mid-sized and large companies.
6. Find relevant openings across multiple sources.
7. Determine which jobs I am actually eligible for.
8. Rank jobs according to my real qualifications.
9. Identify the strongest opportunities to pursue.
10. Research relevant recruiters and professional contacts.
11. Prepare personalized networking messages.
12. Generate tailored application documents.
13. Review and approve applications.
14. Track every application and outcome.
15. Export all findings to Excel.
16. Learn from my application results and improve future recommendations.

**The final system should function as my personal AI career research and job-hunting infrastructure, not merely a resume matcher or job-board search tool.**

Start by auditing the existing repository root. Then implement this system in place, preserving and extending the current Career-Ops project.
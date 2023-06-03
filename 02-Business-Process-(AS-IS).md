# Process Profile

To achieve success, a service-oriented company like Digisailors must showcase high standards and innovation in various ways. Among the many factors influencing this, employees play a crucial role. The recruitment of employees is thus a strategic process and a fundamental aspect of the company. Hence, it is vital to thoroughly analyze the recruitment process and ensure it aligns with the organization's strategy, vision, and long-term goals. To this end, we have create the following process profile.

<img src="https://github.com/DigiBP/Team-Bananas/blob/c629f70c34942f9a79b2590a34978be624ba9e47/docs/Process%20Profile%20-%20Employee%20recruitment.png" style="width:100%; max-width:600px; height:auto;"/>

In that case, we choose the employee recruitment process as our business process to digitalize, where each job vacancy will be represented as a process instance and applicants that apply to the job will be treated in paralell as subtasks of the main process.

Description of the process: A typical use case for an employee recruitment process in a company involves identifying the need for a new employee, creating a job description and job advertisement, posting the advertisement on various job boards, receiving and reviewing resumes and cover letters from applicants, conducting phone and in-person interviews, selecting the most suitable applicant, making an offer of employment, and onboarding the new employee. During the process, the recruitment team may also conduct background checks, reference checks, and skill assessments to ensure the applicant is qualified and suitable for the role. The entire process may be managed through a recruitment software or applicant tracking system, which allows for efficient tracking and communication with applicants throughout the process. The ultimate goal of the process is to attract, evaluate, and hire the best possible applicant for the position while ensuring fairness, efficiency, and compliance with relevant laws and regulations.

# Process Participants

The process has 3 participants: the hiring manager, an HR Staff, and applicants.

* **Hiring Manager**: person who triggers the process with the need for increased staffing by requesting a recruitment process. The hiring manager starts the process instance by requesting the recruitment, participates in the second interview rounds, and makes the final hiring decisions.
* **HR Staff**: person acting as the process owner and receiving requests for recruitments, and processes the job vacancy through administrative stages (job posting, applicant screening, scheduling interviews, etc.).
* **Applicants**: outside party that sends their application for job vacancies, participates interviews, and may receive a job offer towards the end of the process.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/Employee%20recruitment_asis.png" style="width:100%; height:auto;" />

# Problems in Current Process

We have reviewed the AS-IS process and found the following issues that we should tackle in the digitalization project:

1. The whole AS-IS recruitment process is performed manually.
1. There are many process steps that require human involvement (from the HR staff or the hiring manager).
1. Some tasks like screening the CVs to extract some basic information (such as years of work experience) are standard tasks that can be automated.
1. There is little support for the hiring manager from HR and from the process execution, i.e., the hiring manager has to enter everything manually into a Word file for HR to process.

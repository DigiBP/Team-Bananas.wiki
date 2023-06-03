# 🔍 As-Is Business Process

A company that wants to achieve success should demonstrate quality, high standards, and innovation in different ways. This depends on many factors, being one of them, its employees.

Employee recruitment is strategic and one of the core processes in a company. Therefore, it is important to be analyzed deeper through the development of its process profile, all while factoring in the alignment of the strategy, vision, and long-term goals of the organization.

<img src="https://github.com/DigiBP/Team-Bananas/blob/c629f70c34942f9a79b2590a34978be624ba9e47/docs/Process%20Profile%20-%20Employee%20recruitment.png" style="width:100%; max-width:600px; height:auto;"/>

In that case, we choose the employee recruitment process as our business process to digitalize, where each job vacancy will be represented as a process instance and candidates that apply to the job will be treated in paralell as subtasks of the main process.

Description of the process: A typical use case for an employee recruitment process in a company involves identifying the need for a new employee, creating a job description and job advertisement, posting the advertisement on various job boards, receiving and reviewing resumes and cover letters from candidates, conducting phone and in-person interviews, selecting the most suitable candidate, making an offer of employment, and onboarding the new employee. During the process, the recruitment team may also conduct background checks, reference checks, and skill assessments to ensure the candidate is qualified and suitable for the role. The entire process may be managed through a recruitment software or applicant tracking system, which allows for efficient tracking and communication with candidates throughout the process. The ultimate goal of the process is to attract, evaluate, and hire the best possible candidate for the position while ensuring fairness, efficiency, and compliance with relevant laws and regulations.

The process has 3 roles: Hiring Manager, HR Staff, and candidates.
- The Hiring Manager is the person who triggers the process with the need for increased staffing by requesting a recruitment process. S/He participates the shortlisting, the interviews and makes the final hiring decisions.
- The HR Staff receives the request and processes the job vacancy through administrative stages (job posting, candidate screening, scheduling interviews, etc.).
- The candidates send their application for the job vacancy, execute tests, participate of interviews, and may receive a job offer at the end of the process.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/Employee%20recruitment_asis.png" style="width:100%; height:auto;" />

### Problems in Current Process

We have reviewed the AS-IS process and found the following issues that we should tackle in the digitalization project:

1. The whole AS-IS recruitment process is performed manually.
1. There are many process steps that require human involvement (from the HR staff or the hiring manager).
1. Some tasks like screening the CVs to extract some basic information (such as years of work experience) are standard tasks that can be automated.
1. There is little support for the hiring manager from HR and from the process execution, i.e., the hiring manager has to enter everything manually into a Word file for HR to process.


# 🔍 To-Be Process

The process is initiated by the hiring manager, who requests a recruitment and clarifies the recruitment assignment. Then the following process steps are initialized:

- Job Posting: The recruitment process starts with creating a job posting that outlines the job requirements, responsibilities, and qualifications. This job posting is then shared on the company's career website, job boards, and social media platforms.

- Candidate Application: As soon as a candidate applies for the job, the candidates are required to fill out an online application form. The form captures the candidate's personal information, work history, education, and other relevant details indicated by the form. The system then automatically parses and extracts relevant data from the application.

- Resume Review: After receipt of the application, the system automatically evaluates the candidate's application details and resume against the stated job requirements and filters out unqualified candidates. This automated screening process of the application saves time and effort for recruiters compared to evaluating it manually.

- Automated Assessment: The next step in the process is an automated assessment where candidates are invited to perform online assessments that tests their skills, knowledge, and cognitive abilities within a series of different tests, simulations, or other assessments.

- Video Interview: If a qualified candidate is identified during the automated assessments, the system will schedule video interviews. During these video interviews, the system uses AI-powered tools to analyze the candidate's responses and facial expressions to assess their fit for the job.

- Technical Interview: To evaluate the skills of the qualified candidate further, the system will schedule a technical interview as as a second step. These predefined technical inerviews assesses the candidate's skills and experience in a particular domain.

- Background Check: Once the technical interview is completed, the system conducts a background check on the candidate to verify their employment history, education, and criminal record or other needed information for a specific job.

- Offer Letter: Finally, if the background check has been successful, the system generates an offer letter for the selected candidate. The systems automatically sends the offer letter to the candidate by offering an online form to accept or reject the offer directly online. 

Overall, several process steps in this HR recruitment process are automated and complemented with innovative technology with the aim to save time and effort for recruiters. Furthermore, the to-be process ensures that the hiring process is fair, consistent, and objective. By automating the evaluation of a candidate's application, unconscious biases can be eliminated. Providing these services in a digital way also provides a positive experience and fast application journey for candidates. All these factors can help to improve the company's reputation and attract top talents in the future while saving costs internally and making the process more efficient. 

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/employee_recruitment_to_be_23.5.23.png" style="width:100%; height:auto;" />

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/employee_recruitment_applicants_process_23.5.23.png" style="width:100%; height:auto;" />

In the DRD (Decision Requirements Diagram) are the "Longlist" and "Points" decision tables.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/drd_decision.png" style="width:50%; height:auto;" />

Our 15 Business Rules are defined below (Gezim):

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/dmn_points_list.png" style="width:100%; height:auto;" />

The following criterias were defined with the possible inputs in the brackets:
- Years of relevant experience ("<=5", [6..10], "11<")
- Degree level ("Elementary school", "Higher Technical School", "Bachelor", "Master", "Doctorate")
- Years of working experience ("<=5", [6..20], ">21")
- Can you speak english and german? ("yes", "no")
- Age ("<=25", [26..45], [46..65])
- Is the application complete? ("yes", "no")
- Gender ("Man", "Woman", "Other")

Our 3 longlist categories:
- A, this is the highest category, which means 3 stars. The assigned candidates are invited directly to the first interview.
- B, this is the medium category, which means 2 stars. These assigned candidates will be placed on the waiting list.
- C, this is the lowest category, which means 1 star. These assigned candidates are rejected directly.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/longlist_category.png" style="width:50%; height:auto;" />


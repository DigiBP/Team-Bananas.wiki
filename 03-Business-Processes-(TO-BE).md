There are two processes:

1. **Employee Recruitment**: this is the main process. Each new job vacancy will correspond to one main process instance.
1. **Application screening and shortlist definition**: this is a subprocess that is connected to main process instances via the data model. Each applicant for a position will correspond to one application process instance. The application process instance contains a link to the main process instance (so that we can know which applicant is for which vacancy).


# Process 1: Employee Recruitment

The process is initiated by the hiring manager, who requests a recruitment and clarifies the requirements for position (job title, line manager, office).

Then the following process steps are initialized:

- **Job Posting**: The recruitment process starts with creating a job posting that outlines the job requirements, responsibilities, and qualifications. This job posting is then shared on the company's career website, job boards, and social media platforms.

- **Applications**: applicants are required to fill out an online application form (Google Form) to apply for a position. The form captures the applicant's personal information, work history, education, and other relevant details indicated by the form. The system then automatically parses and extracts relevant data from the application.

- **Resume Review**: After receipt of the application, the system automatically evaluates the applicant's details and resume against the stated job requirements and filters out unqualified applicants. This automated screening process of the application saves time and effort for recruiters compared to evaluating it manually.

- **Automated Assessment**: The next step in the process is an automated assessment where applicants are invited to perform online assessments that tests their skills, knowledge, and cognitive abilities within a series of different tests, simulations, or other assessments.

- **Video Interview**: If a qualified applicant is identified during the automated assessments, the system will schedule video interviews. During these video interviews, the system uses AI-powered tools to analyze the applicant's responses and facial expressions to assess their fit for the job.

- **Technical Interview**: To evaluate the skills of the qualified applicant further, the system will schedule a technical interview as as a second step. These predefined technical interviews assesses the applicant's skills and experience in a particular domain.

- **Background Check**: Once the technical interview is completed, the system conducts a background check on the applicant to verify their employment history, education, and criminal record or other needed information for a specific job.

- **Offer Letter**: Finally, if the background check has been successful, the system generates an offer letter for the selected applicant. The systems automatically sends the offer letter to the applicant by offering an online form to accept or reject the offer directly online. 

Overall, several process steps in this HR recruitment process are automated and complemented with innovative technology with the aim to save time and effort for recruiters. Furthermore, the to-be process ensures that the hiring process is fair, consistent, and objective. By automating the evaluation of an application, unconscious biases can be eliminated. Providing these services in a digital way also provides a positive experience and fast application journey for applicant. All these factors can help to improve the company's reputation and attract top talents in the future while saving costs internally and making the process more efficient. 

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/employee_recruitment_to_be.png" style="width:100%; height:auto;" />


# Process 2: Application screening and shortlist definition

Review received applications to assess completeness, eligibility, and alignment with job requirements, using predetermined criteria. Identify candidates who meet the initial screening criteria. Create a shortlist of the most qualified candidates based on the application screening. Collaborate with stakeholders to evaluate candidates and select a limited number for further consideration in the hiring process.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/employee_recruitment_applicants_process.png" style="width:100%; height:auto;" />

The process is triggered by an applicant who send his aaplication form via  a google form. The information are automatically written into an excel sheet where the evaluation and scoring process for the different candidate profiles is automated via a formula. 
In the DRD (Decision Requirements Diagram) are the "Longlist criteria" and "Points" decision tables. Below you can see the different attributes we used as key elements for the evaluation and see the different Categories A to C that a candidate can achieve to get on the longlist.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/drd_decision.png" style="width:50%; height:auto;" />

Our 15 Business Rules are defined below:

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

- A, this is the highest category, which means 3 stars. These applicants are invited to the first screening interview.
- B, this is the medium category, which means 2 stars. These applicants are placed on the waiting list and can be upgraded to "A" manually for interview (e.g., in case there are not enough A applicants).
- C, this is the lowest category, which means 1 star. These applicants are directly rejected.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/longlist_category.png" style="width:50%; height:auto;" />


If a candidate is on the longlist in the next step there is the activity "hold screening interview" which  is performed by HR staff in the web app by clicking on "Hold Interview" next to A category candidates and filling in notes from the interview. According to these data the candidate dossier is rejected or not. 

In the next task there is automated polling for "invite_for_interview" task via the node worker app in ./app/automation/entrypoint.js. The automated task sends out a (simulated) email to the applicant with the link to the booking page where the candidate can choose his/her slot. 

In the next activity we wait for the time slot booked by the candidate to proceed the process. There is also the possibility that a candidate withdraws and the process instance of this candidate ends at this point. If the candidate booking is confirmed an automated polling for "inform_manager_slot" task via the node worker app in ./app/automation/entrypoint.js is defined. The automated task sends out a (simulated) email to the manager with the link to the page, where the manager can enter his feedback and decision on the candidate after the personal interview.

The process ends with the decision for each remaining application process instance, if the candidate is shortlisted or get an automated rejection letter. After the process is finished we return to the main employee recruitment process where the shortlisted candidates are confirmed and the final candidate is selected.



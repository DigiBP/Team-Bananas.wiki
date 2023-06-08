# Processes Overview

There are two processes:

1. **Employee Recruitment**. Deployed in Camunda as ```employee_recruitment_to_be```. This is the main process. Each new job vacancy will correspond to one main process instance.
1. **Application screening and shortlist definition**. Deployed in Camunda as ```employee_recruitment_applicants_process ```. This is the subordinate process that is instantiated for each applicant. It is connected to main process instances via the data model, i.e., a process variable ```positionInstanceId``` saved on the applicant's process instance. Each applicant for a position will correspond to one application process instance. The application process instance contains a link via this process variable to the main process instance (so that we can know which applicant is for which position/vacancy).

We have color-coded our process models:

* <span style="color: green;">green.</span> means a task with human involvement (typically the human needs to perform a task via the web app UI, such as filling in a form, or clicking a button to choose between two or more options)
* `blue` means a task that is fully automated through Robotic Process Automation (RPY, typically via a service worker)
* `red` is used for error handling of business errors, i.e., non-technical errors that happen in the process

# Process 1: Employee Recruitment

The process is initiated by the Hiring Manager, who requests recruitment and clarifies the requirements for the position (job title, line manager, office).

Then the following process steps are initialized:

- **Generate job ad**: The job ad is generated via OpenAI in the app. Once the manager confirmed the job ad, the external task is completed, and the job ad variable is saved to the process instance.

- **Identify potential internal candidates**: The HR Staff confirms in the web app if there are suitable internal candidates or not based on the vector similarity search in Weviate. The vector search compares document embeddings of the job ad with embeddings of the employee's biographies. If there are suitable internal candidates, the HR staff will get in contact with them, if there are no internal candidates the job ad will be published externally in the next step.

- **Clarify interest of internal candidate**: This a user task: HR staff would reach out to the employee to clarify if they would like to be considered for the new position. If yes the process is proceeded with an interview with this potential internal candidate. If not the position is advertised externally as there would be no internal candidate.

- **Advertise position on social media**: In the next step the job ad is posted on social media, to get potential candidates' attention. We simulate the posting by pushing to Mastodon social media (a kind of open-source Twitter). Realized via automated polling for "post_social_media" task via the node worker app in ./app/automation/entrypoint.js

- **Wait for Applications (and close)**: This process task waits to receive the message "bananas_enough_applications". The message is issued when the HR staff clicks the button "Enough applications received" in the web app UI for recruitment, i.e., the HR staff manually controls the timing to close the position for applications. This activity is connected with our second process, where the different candidate dossiers are screened and a shortlist will be defined. The process is as long open as the predefined limit of candidates on the shortlist is not achieved or if the HR staff ends the process manually. 

- **Confirm shortlist candidates**: Process waits to receive the message "bananas_personal_interviews_done". The message is issued when the HR staff clicks the button "Interview process completed" in the web app UI for recruitment. The HR staff will fill in the results from the interviews in our second process in a database so that the Hiring Manager can decide in the next step the final order of the shortlisted candidates.

- **Finalize shortlist preference order**: The next step of the process is partly automated within the workflow, where the Hiring Manager has the possibility to change the final order of the shortlist candidates manually. As a basis, he will get automatically a proposed order based on our DRD. 

- **Send job offer** and **Wait for acceptance**: The system generates an offer letter for the candidate on the first position of the shortlist. This letter is automatically sent to the applicant by offering an online form to accept or reject the offer directly online. If the offer is refused there is an escalation and the task "select next candidate from shortlist" is triggered. This task will be executed as many times as the offer got refused. If all candidates from the shortlist refuse there is another escalation where the process ends with "recruitment canceled".

- **Order employment contract**: If the candidate accepts the job offer the HR staff will order the employment contract as a last step to complete the recruitment process successfully. 


<a href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/employee_recruitment_to_be.png" target="_blank">
<img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/employee_recruitment_to_be.png" style="width:100%; height:auto;" />
</a>

Overall, several process steps in this HR recruitment process are automated and complemented with innovative technology with the aim to save time and effort for recruiters. Furthermore, the to-be process ensures that the hiring process is fair, consistent, and objective. By automating the evaluation of an application, unconscious biases can be eliminated. Providing these services in a digital way also provides a positive experience and a fast application journey for the applicants. All these factors can help to improve the company's reputation and attract top talents in the future while saving costs internally and making the process more efficient. 

# Process 2: Application Screening

Review received applications to assess completeness, eligibility, and alignment with job requirements, using predetermined criteria. Identify candidates who meet the initial screening criteria. Create a shortlist of the most qualified candidates based on the application screening. Collaborate with stakeholders to evaluate candidates and select a limited number for further consideration in the hiring process.

<a href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/employee_recruitment_applicants_process.png" target="_blank">
<img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/employee_recruitment_applicants_process.png" style="width:100%; height:auto;" />
</a>

- **Application screening**: The process is triggered by an applicant who sends his application form via Google Forms. The information is automatically integrated into a Google Sheet where the evaluation and scoring process for the different candidate profiles is automated via a formula. 
In the DRD (Decision Requirements Diagram) are the "Longlist criteria" and "Points" decision tables. Below you can see the different attributes we used as key elements for the evaluation and see the different Categories A to C that a candidate can achieve to get on the longlist.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/drd_decision.png" style="width:50%; height:auto;" />

Our 15 Business Rules are defined below:

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/dmn_points_list.png" style="width:100%; height:auto;" />

The following criteria were defined with the possible inputs in the brackets:
* Years of relevant experience ("<=5", [6..10], "11<")
* Degree level ("Elementary school", "Higher Technical School", "Bachelor", "Master", "Doctorate")
* Years of working experience ("<=5", [6..20], ">21")
* Can you speak English and German? ("yes", "no")
* Age ("<=25", [26..45], [46..65])
* Is the application complete? ("yes", "no")
* Gender ("Man", "Woman", "Other")

Our 3 longlist categories:

* A, this is the highest category, which means 3 stars. These applicants are invited to the first screening interview.
* B, this is the medium category, which means 2 stars. These applicants are placed on the waiting list and can be upgraded to "A" manually for an interview (e.g., in case there are not enough A applicants).
* C, this is the lowest category, which means 1 star. These applicants are directly rejected.

<img src="https://github.com/DigiBP/Team-Bananas/blob/main/docs/longlist_category.png" style="width:50%; height:auto;" />


- **Hold screening interview**: If a candidate is on the longlist in the next step the HR staff can click in the web app on "Hold Interview" next to A category candidates and fill in notes from the interview. According to these data, the candidate dossier is rejected or not. 

- **Invite for personal interview**: In the next task there is automated polling for "invite_for_interview" task via the node worker app in ./app/automation/entrypoint.js. The automated task sends out a (simulated) email to the applicant with the link to the booking page where the candidate can choose his/her slot. 

- **Wait for booking**: In the next activity, we wait for the time slot booked by the candidate to proceed with the process. There is also the possibility that a candidate withdraws and the process instance of this candidate ends at this point. 

- **Inform manager of interview slot**: If the candidate booking is confirmed an automated polling for "inform_manager_slot" task via the node worker app in ./app/automation/entrypoint.js is defined. The automated task sends out a (simulated) email to the manager with the link to the page, where the manager can enter his feedback and decision on the candidate after the personal interview.

- **Reject application or Shortlisted**: The process ends with the decision for each remaining application process instance, if the candidate is shortlisted or gets an automated rejection letter. After the process is finished we return to the main employee recruitment process where the shortlisted candidates are confirmed and the final candidate is selected.

***

**Next Chapter:** [04 Change Project and Appreciation](https://github.com/DigiBP/Team-Bananas/wiki/04-Change-Project-and-Appreciation)

***

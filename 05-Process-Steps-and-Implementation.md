# Implementation Overview 

The process model is deployed on the Camunda Platform. The **Digisailors aiHR Buddy** is a self-service web platform as a user-centric interface to the process and can be accessed by the Hiring Manager, the HR Staff members, and Applicants alike:

* The app is accessed via https://digisailors.ch/
* The Hiring Manager and HR Staff need to log in (Password: ```secret```)
* Communication between process participants is done over email.
* An email server is simulated and catches all messages in a web-based interface: [https://mail.digisailors.ch/](https://mail.digisailors.ch/)
* There are two processes:
  * The main process is called ```employee_recruitment_to_be``` and encapsulates the process from the Hiring Manager wishing to fill a new position until the contract is sent to the candidate that is accepted.
  * A subprocess ```employee_recruitment_applicants_process``` is started for each applicant that applies for a position.
  * The subprocess contains the main process ID as a process variable ```positionInstanceId``` so that we can track which applicant belongs to which position.


# Employee Recruitment Process

## Creating a New Process Instance

A new process instance is created via Camunda REST Engine API as soon as the hiring manager enters a new position title:
The logic is in [./app/frontend/server-middleware/camunda/api.js](https://github.com/DigiBP/Team-Bananas/blob/main/app/frontend/server-middleware/camunda/api.js)

A business key is created for each position using the current year, month, and the slug of the position title. An example business key is ```20230501/ZRH/HOT``` for a position as Head of Technology that was advertised on 1 May 2023 for the Zurich office.

Once the process instance is created the process starts, i.e., the token is moved to the first task ```generate_job_ad```.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/01_manager_start_process.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/01_manager_start_process.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/02_manager_add_position_details.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/02_manager_add_position_details.png">
</a>


## Generating Job Ad with Generative AI (GPT-4)

The first task after the process started is ```generate_job_ad```. It is implemented as an external service task that is locked and completed via Camunda Client once it was executed in the user interface by the hiring manager.

The Hiring Manager continues in the HR Buddy App by entering key skills for the position, which are fed into a pre-engineered prompt for the OpenAI GPT-4 API. The GPT-4 is used to auto-generate a job ad text in proper HTML formatting.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/03_manager_add_instructions_for_job_ad.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/03_manager_add_instructions_for_job_ad.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/04_openAI_prompt_for_job_ad.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/04_openAI_prompt_for_job_ad.png">
</a>

The OpenAI API is used to generate the job ad text automatically. The implementation of the OpenAI API is in [./app/frontend/server-middleware/ai/api.js](https://github.com/DigiBP/Team-Bananas/blob/main/app/frontend/server-middleware/ai/api.js). We use the GPT-4 model via OpenAI's ```createChatCompletion``` endpoint, which is included in the OpenAI JavaScript client.

The pre-engineered prompt is the following and is filled with the process variables:

```js
  const prompt = 'Please write a job ad with basic html formatting (allowed tags: h1, h2, ul, li, p). ' +
                 'The job ad should follow this format: Position Title, About Digisailors, Job Description, Requirements, Application. ' +
                 `The job ad is for the company "Digisailors" based in Olten and is for a position as "${req.body.title}". ` +
                 `The job add should include a section "About Digisailors" with the following text: "${about}". ` +
                 (skills ? `The job add should include skills related to "${skills}" and extend to related and common skills for a "${req.body.title}". ` : '') +
                 'The applicants should apply online via "HR Buddy" on https://digisailors.ch/:'
```

The Hiring Manager can edit the generated job ad until satisfied. When confirming the job ad, this will fetch the external service task job_ad for a given process instance from the Camunda REST API, lock the external task, and mark it as completed.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/05_manager_confirm_job_ad.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/05_manager_confirm_job_ad.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/06_manager_is_done.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/06_manager_is_done.png">
</a>



## Identify Potential Internal Candidates

As soon as the job ad is defined, the HR Staff member takes over the process instance. The HR Staff members dashboard shows all open process instances:

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/07_hr_staff_recruitments_overview.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/07_hr_staff_recruitments_overview.png">
</a>

The HR Staff first checks whether there are suitable internal candidates. In the process models this is the external service task ```internal_candidates```. This check is based on a vector similarity search performed in Weaviate, where it compares document embeddings of the newly created job ad with previously computed embeddings of employees' biographies. The API endpoint of the frontend server middleware contains the logic for the vector search and is implemented in [./app/frontend/server-middleware/store/api-employees.js](https://github.com/DigiBP/Team-Bananas/blob/main/app/frontend/server-middleware/store/api-employees.js).

The HR Staff member can choose via two buttons whether the process instance should continue with internal candidates or without internal candidates that were matched. Of course this could be improved in future to let the HR Staff choose via checkboxes with which internal candidates to continue. By clicking one of the two buttons, the process variable ```numInternalCandidates``` is set accordingly and contains the number of internal candidates that were matched. If the number is set to 0 it means the process instance should continue without internal candidates. In the process model we have a gateway ```has_internal_candidates``` that implements this logic.


### Has Internal Candidates (Clarify interest of internal candidates)

If potential internal candidates are available: the user task will be started by HR employees reaching out to these candidates to evaluate whether they should be considered for the open position. In the process models this is the user task ```clarify_internal_candidates```.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/08b_hr_staff_vector_search_confirm_with_internal_candidates.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/08b_hr_staff_vector_search_confirm_with_internal_candidates.png">
</a>

### Has No Suitable Internal Candidates

If there are no internal candidates that match with the position, the HR Staff confirms that the process can go into the next stage, which is to advertise the job ad on the Internet. As we do not have paid accounts with platforms such as Jobs.ch or LinkedIn, we post a tweet on the social media Mastodon using its API as a proof-of-concept of the automation potential of this step.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/08a_hr_staff_confirm_no_internal_candidates.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/08a_hr_staff_confirm_no_internal_candidates.png">
</a>



## Advertise Position on Social Media

If there are no potential candidates available: the position job ad is published and advertised fully automated, simulated by pushing to Mastodon social media (open source alternative to Twitter), and realized via automated polling via a Node worker app that implements the Camunda Client for JavaScript. 

From that moment on the main process instance will be waiting for applicants. It is realized as a message receiving task: the HR Staff can click a button in the UI to close the process for new applications, which will post the message ```bananas_enough_applications```to the process instance. When this message is received, the token will move to the next task.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/09_worker_bot_picks_up_task_to_post_job_ad.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/09_worker_bot_picks_up_task_to_post_job_ad.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/10_automated_job_ad_post_on_mastodon.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/10_automated_job_ad_post_on_mastodon.png">
</a>

### Mastodon API

We simulate posting the job ad to Mastodon social media network (free, open-source alternative to Twitter). This task is fully automated through a poller that connects to Camunda and waits for new tasks in the topic ```publish_social_media```. As soon as a new message (respectively: external task) is published on this topic, the automation grabs and locks the tasks, posts the tweet text against the Mastodon REST API and completes the external tasks (so that the token moves to the next stage of accepting candidate applications).

The implementation is in [./app/automation/entrypoint.js](https://github.com/DigiBP/Team-Bananas/blob/main/app/automation/entrypoint.js)

The Mastodon account with the tweets is to be found on [https://mstdn.social/@digisailors](https://mstdn.social/@digisailors)

# Application Process for Applicants

## Position Listing and Google Forms to Apply

The potential applicants can browse job ads from the Digisailors aiHR Buddy website. The detail page of a job ad includes an "Apply" button.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/11_applicant_position_listing.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/11_applicant_position_listing.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/12_applicant_single_position_with_apply_button.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/12_applicant_single_position_with_apply_button.png">
</a>

The "Apply" button links to a Google Form that is pre-filled with the job ad title, the business key, and the position's process instance ID from Camunda (this is required to later identify which position an applicant actually applied for).

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/13_applicant_prefilled_google_form_to_relate_application_to_process.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/13_applicant_prefilled_google_form_to_relate_application_to_process.png">
</a>

The applicant can fill out the Google Forms and submit it.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/14_applicant_fills_in_form_to_apply.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/14_applicant_fills_in_form_to_apply.png">
</a>


## Google Sheets and MAKE Scenario

Whenever an applicant fills in the Google Forms and submits it, it will be saved as a new row in Google Sheets. The Google Sheets additionally contains a formula that scores the applicant according to the decision logic table of the process model. The Google Sheets is connected to MAKE.com via Integromat, which triggers a MAKE Scenario that starts a new process instance in Camunda for each applicant

* The [formulas used in the Google Sheet](https://github.com/DigiBP/Team-Bananas/blob/main/docs/google-sheet-scording-formula.txt) are available from the repository.
* The [MAKE Scenario configuration](https://github.com/DigiBP/Team-Bananas/blob/main/make_scenarios/scenario_applicant_google_form_to_start_camunda_applicant_process.json) is also available from the repository.

**Note:** We did not automate the formula in the Google Sheet. This means currently the user has to go into the [Google Sheet](https://docs.google.com/spreadsheets/d/1F1Y81U2otXVDDMZmYvRtMwjHDRDDAr4BY2G1eMHTj7c/edit#gid=2025673807) after an application has been received and manually copy-paste the formulas (scoring and category) into the new row. Then the user can go to MAKE to run the [scenario](https://eu1.make.com/403712/scenarios/1534652/edit). This step could be automated with Google Apps Script but we considered it out of scope for this proof-of-concept process. Also, in the free version MAKE scenarios can only be automated to run every 15 minutes.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/15a_google_form_with_scoring_and_category_decision_A_B_C.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/15a_google_form_with_scoring_and_category_decision_A_B_C.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/15b_google_sheet_scoring_formula.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/15b_google_sheet_scoring_formula.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/16_time_make_scenario_pick_up_form_entry_to_start_applicant_process.png">
   <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/16_time_make_scenario_pick_up_form_entry_to_start_applicant_process.png">
</a>

The HR staff can also manually control the timing to close the position for applications and will define a shortlist of candidates in the web app also manually.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/17a_hr_staff_upgrade_waitlist_candidate_category_B_to_A.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/17a_hr_staff_upgrade_waitlist_candidate_category_B_to_A.png">
</a>

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/17b_hr_staff_candidate_category_A_hold_interview.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/17b_hr_staff_candidate_category_A_hold_interview.png">
</a>

# Application Screening process

## Hold screening interview

All applicant dossiers are screened automatically via predefined business rules in Google Sheets. If a candidate is categorized in category A he will be in the next round, where an online screening interview is done. The HR Staff can use the following questions as a basis for the interview: 

* Can you confirm your eligibility to work in [country/region]?
* Are you comfortable with the salary range provided in the job description?
* Are you available to work the required hours/schedule for this position?
* Are you willing to undergo a background check and/or drug test if required?
* Do you have any upcoming commitments or planned absences that may impact your ability to start working within the next [timeframe]?
* 
For sure there should also be some specific questions about the needed skills. The HR Staff then got the possibility to directly write down the interview notes in the tool. Finally, he/she decides if the candidate is rejected or taken into the next round.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/18_hr_staff_conduct_screening_interview.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/18_hr_staff_conduct_screening_interview.png">
</a>

## Invite for personal interview
If the HR staff clicks on the button "Proceed to next round" a bot will automatically generate an email, which is sent to the applicant.
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/19a_worker_bot_picks_up_task_to_send_email_to_applicant.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/19a_worker_bot_picks_up_task_to_send_email_to_applicant.png">
</a>

The applicant receives then the email with the information that the screening interview round is passed and he or she is invited to the second interview. There is a link provided to book an interview slot. 
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/19b_applicant_informed_by_email_to_book_interview_slot.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/19b_applicant_informed_by_email_to_book_interview_slot.png">
</a>
The booking overview is linked with the calendar of the Hiring Manager so that the candidates see only time slots that fit for the Hiring Manager and only see available slots. 
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/20_applicant_screen_to_book_slot_or_withdraw.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/20_applicant_screen_to_book_slot_or_withdraw.png">
</a>

## Wait for booking
If a candidate chose a time slot and confirms via "book" button, a bot will automatically generate an email, which is sent to the Manager.
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/21a_worker_bot_picks_up_task_to_send_email_to_manager.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/21a_worker_bot_picks_up_task_to_send_email_to_manager.png">
</a>

## Inform manager of interview slot
If a candidate booked a time slot the Hiring Manager gets an automatic notification via mail with the information, about which candidate booked which time slot. So the Hiring Manager can plan and prepare for the second interview.
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/21b_manager_informed_by_email_of_interview_slot.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/21b_manager_informed_by_email_of_interview_slot.png">
</a>

## Hold personal interview
In this step, the personal interview (round 2) is held with the candidate. The manager got then the possibility to fill in his interview notes about the candidate directly in the tool. Finally, he also decides if the candidate will be rejected or shortlisted.
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/22_manager_conducts_second_interview.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/22_manager_conducts_second_interview.png">
</a>
The Hiring Manager is again asked if he really wants to have the shown candidate on the shortlist. He has to confirm via "Confirm Shortlist" button. 
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/23_hr_staff_confirms_shortlisted_candidates.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/23_hr_staff_confirms_shortlisted_candidates.png">
</a>

## Finalize and confirm the shortlist
The Hiring Manager then automatically gets an email with the information that the interviews have been completed. There is also again the link provided for the feedback area if the Hiring Manager has not yet documented his feedback.
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/24_email_to_manager_asking_to_confirm_shortlist_order.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/24_email_to_manager_asking_to_confirm_shortlist_order.png">
</a>
In this step the Hiring Manager will confirm the shortlist and also the shortlist order as this will be also the order in which the candidates are contacted for a job offer.
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/25_manager_confirms_shortlist_order.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/25_manager_confirms_shortlist_order.png">
</a>

## Send job offer
In the next automated step, a bot takes the information from the shortlist and sends an automatical generated email to the candidate of the first position on the shortlist. 
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/26a_worker_bot_sends_email_with_job_offer.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/26a_worker_bot_sends_email_with_job_offer.png">
</a>
The candidate receives the email with the job offer including all details like start date, salary, bonus, contract type... There are also two different links provided which are used for the decision of the candidate. The candidate chooses between green "Accept" and red "Reject".
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/26b_candidate_receives_job_offer_email.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/26b_candidate_receives_job_offer_email.png">
</a>

## Wait for acceptance or rejection
This is the window that is shown if the candidate clicks on the link "To accept the offer". The candidate finally confirms his decision if he presses the button. 
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/27a_applicant_screen_to_accept_job_offer.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/27a_applicant_screen_to_accept_job_offer.png">
</a>
This is the window that is shown if the candidate clicks on the link "To reject the offer". The candidate finally confirms his decision if he presses the button. 
<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/27b_applicant_screen_to_reject_job_offer.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/27b_applicant_screen_to_reject_job_offer.png">
</a>

## Select the next candidate from the shortlist (Error handling scenario)

If a candidate rejects the job offer this is handled as business error. In order to handle a business process error in Camunda, an embedded subprocess must be defined that has error end events. The error end event can only be triggered outside a task after a gateway. Whenever an error end event is reached, the error will be thrown. Using a boundary intermediate error catching event, the error can be caught and handled within the process. We have done this for two types of errors:

1. The candidate rejects the job offer --> yields the declined error event --> catched on the boundary and the edges goes back into the embedded subprocess to try with the next candidate from the shortlist.
2. There is no "next" candidate left on the shortlist, i.e., the shortlist was empty or all shortlist candidates already rejected the job offer --> yields the no candidate left end error event --> catched on the boundary and the process instance is terminated with the "Recruitment cancelled" end event.

The following picture shows a process isntance where the first candidate rejected the offer and the token went back into the subprocess, invited the next candidate from the shortlist and is now waiting for a response from the second candidate:

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/28_error_handling_job_offer_declined_instance_example.png">
    <img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/28_error_handling_job_offer_declined_instance_example.png">
</a>





***

**Next Chapter:** [06 Coachings](https://github.com/DigiBP/Team-Bananas/wiki/06-Coachings)

***
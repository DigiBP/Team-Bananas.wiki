# Implementation Overview 

The process model is deployed on the Camunda Platform. The **Digisailor aiHR Buddy** is a self-service web platform as a user-centric interface to the process and can be accessed by the Hiring Manager, the HR Staff members, and Applicants alike:

* The app is accessed via https://digisailors.ch/
* The Hiring Manager and HR Staff need to login (Password: ```secret```)
* Communication between process participants is done over email.
* An email server is simulated and catches all messages in a web-based interface: [https://mail.digisailors.ch/](https://mail.digisailors.ch/) 
* There are two processes:
   * The main process is called ```employee_recruitment_to_be``` and encapsulates the process from hiring manager wishing to fill a new position, until the contract is sent to the candidate that is accepted.
   * A subprocess ```employee_recruitment_applicants_process``` is started for each applicant that applies for a position.
   * The subprocess contains the main process ID as a process variable ```positionInstanceId``` so that we can track which applicant belongs to which position.


***



# Creating a New Process Instance

A new process instance is created via Camunda REST Engine API as soon as the hiring manager enters a new position title:
The logic is in [./app/frontend/server-middleware/camunda/api.js](https://github.com/DigiBP/Team-Bananas/blob/main/app/frontend/server-middleware/camunda/api.js)

A business key is created for each position using the current year, month, and the slug of the position title. An example business key is ```20230501/ZRH/HOT``` for a position as Head of Technology that was advertised on 1 May 2023 for the Zurich office.

Once the process instance is created the process starts, i.e., the token is moved to the first task ```generate_job_ad```.

![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/01_manager_start_process.png)
![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/02_manager_add_position_details.png)


***


# Generating Job Ad with Generative AI (GPT-4)

The first task after the process started is ```generate_job_ad```. It is implemented as an external service task that is locked and completed via Camunda Client once it was executed in the user interface by the hiring manager.

The Hiring Manager continues in the HR Buddy App by entering key skills for the position, which are fed into a pre-engineered prompt for the OpenAI GPT-4 API. The GPT-4 is used to auto-generate a job ad text in proper HTML formatting.

![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/03_manager_add_instructions_for_job_ad.png)
![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/04_openAI_prompt_for_job_ad.png)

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

![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/05_manager_confirm_job_ad.png)
![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/06_manager_is_done.png)


***


# Internal Candidate Check

As soon as the job ad is defined, the HR Staff member takes over the process instance. The HR Staff checks whether there are suitable internal candidates. This check is based on a vector similarity search performed in Weaviate, where it compares document embeddings of the newly created job ad with previously computed embeddings of employees' biographies.

![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/07_hr_staff_recruitments_overview.png)

## Has Internal Candidates

If potential internal candidates are available: the user task will be started by HR employees reaching out to these candidates to evaluate whether they should be considered for the open position.

![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/08b_hr_staff_vector_search_confirm_with_internal_candidates.png)

## Has No Suitable Internal Candidates

If there are no internal candidates that match with the position, the HR Staff confirms that the process can go into the next stage, which is to advertise the job ad on the Internet. As we do not have paid accounts with platforms such as Jobs.ch or LinkedIn, we post a tweet on the social media Mastodon using its API as a proof-of-concept of the automation potential of this step.

![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/08a_hr_staff_confirm_no_internal_candidates.png)


***


# Posting The Job Ad

If there are no potential candidates available: the position job ad is published and advertised fully automated, simulated by pushing to Mastodon social media (open source alternative to Twitter), and realized via automated polling via a Node worker app that implements the Camunda Client for Javascript.

From that moment on the main process instance will be waiting for applicants. It is realized as a message receiving task: the HR Staff can click a button in the UI to close the process for new applications, which will post the message ```bananas_enough_applications```to the process instance. When this message is received, the token will move to the next task.

![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/09_worker_bot_picks_up_task_to_post_job_ad.png)
![image](https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/process_screenshots/10_automated_job_ad_post_on_mastodon.png)


## Mastodon API

We simulate posting the job ad to Mastodon social media network (free, open-source alternative to Twitter). This task is fully automated through a poller that connects to Camunda and waits for new tasks in the topic ```publish_social_media```. As soon as a new message (respectively: external task) is published on this topic, the automation grabs and locks the tasks, posts the tweet text against the Mastodon REST API and completes the external tasks (so that the token moves to the next stage of accepting candidate applications).

The implementation is in [./app/automation/entrypoint.js](https://github.com/DigiBP/Team-Bananas/blob/main/app/automation/entrypoint.js)

The Mastodon accounts with the tweets is to be found on [https://mstdn.social/@digisailors](https://mstdn.social/@digisailors)





***
***
***


# Application Process for Applicants


Each application is a separate process.

![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/6cbe83bd-a4c4-40f3-ad2c-2f727f21eb49)

![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/d9d387d1-02cd-4600-9f00-e3c384864ee6)


And each applicant can see and apply for vacancies inside the Digisailor HR Buddy App on the "For Applicants" session when they fill out a Google Forms application.
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/eca2c070-30aa-42f1-92cd-cfae131e99a4)
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/b3a7cbb1-fc14-43f7-a51c-72cffdcf6158)


The Google Forms triggers an event-based, multi-instance expanded subtask for each applicant via Google Sheets and later in the integration with Make.com (Integromat). The [MAKE Scenario configuration](https://github.com/DigiBP/Team-Bananas/blob/main/make_scenarios/scenario_applicant_google_form_to_start_camunda_applicant_process.json) is also available from the repository.

![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/7a17f15c-eab3-41ca-aa12-c81e0026b380)
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/8b346035-d15f-428e-b7ea-8a9b1e2b0b76)


The HR staff can also manually control the timing to close the position for applications and will define a shortlist of candidates in the web app also manually.
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/e1f7e227-de5f-4005-8c06-58eeba64a867)
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/8c6ea778-9dbf-4c89-8008-c983b8c59be7)


Here are a few pre-screening questions that we can use for the pre-check:

* Can you confirm your eligibility to work in [country/region]?
* Are you comfortable with the salary range provided in the job description?
* Are you available to work the required hours/schedule for this position?
* Are you willing to undergo a background check and/or drug test if required?
* Do you have any upcoming commitments or planned absences that may impact your ability to start working within the next [timeframe]?


These questions can help the company gather essential information about each applicant's qualifications and compatibility with the job requirements. It can also help to narrow down the candidate pool before conducting in-depth interviews.
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/6f31eb3b-8d47-457a-9a78-27bf3cb8e37a)
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/15f382ad-6738-43aa-a194-9289864b27de)


If a candidate passed the first screening he/she gets a notification per mail that he/she can have a second interview. Within the mail there is a link where the candidate can book a time slot. 
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/8bef2480-583c-4e33-8931-cc1d2c2a4bfd)


The booking overview is linked with the calender of the Hiring Manager so that the candidates see only time slots which fit for the Hiring Manager and only see available slots. 
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/0a1c7376-bebb-4f40-98a0-486207441a11) 
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/98edfb6d-7092-4291-b409-e4fdeccae456)


If a candidate booked a time slot the Hiring Manager gets an automatical notification via mail with the information, which candidate booked which time slot. So the Hiring Manager can plan and prepare the second interview.
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/3ebc95e8-8d83-467a-8807-752c1a7a7059)


The manager got then the possibility to fill in his interview notes about the candidate directly in the tool. Finally he also decides if the candidate will be rejected or shortlisted.
![image](https://github.com/DigiBP/Team-Bananas/assets/127504564/cd719f66-aac1-4bc6-99b8-1287be43ec7c)



# API Interfaces

## Camunda REST Engine

The Camunda REST Engine API is used to create a new process instance and handle external tasks (fetch external task for process instance, lock and mark as completed).

The implementation is in [./app/frontend/server-middleware/camunda/api.js](https://github.com/DigiBP/Team-Bananas/blob/main/app/frontend/server-middleware/camunda/api.js)

***

**Next Chapter:** [09 Coachings](https://github.com/DigiBP/Team-Bananas/wiki/09-Coachings)

***

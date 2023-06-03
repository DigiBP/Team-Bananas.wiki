# Creativity of the Solution

We choose a universal business process that is occurring in every company, namely the HR recruitment process. While the choice of the process is not creative, we aim to bring creative solutions to the process:

* **Posting Job Ads.** As we do not have accounts with hiring platforms (such as LinkedIn Recruiter or jobs.ch), we simulate the posting of the job ad by using the Mastodon social media (an open source Twitter alternative).
* **Generating Job Ads.** We use an engineered prompt for GPT-4 (OpenAI, San Francisco, CA, USA) to generate the job ads with HTML formatting based on the position title and a few skills keywords that the hiring manager can enter. We added a fun feature: you can choose the English language that you want to use for the job ad. Besides exotic variants, such as Pirate English, or Yoda English, we have spoken to a HR project manager that mentioned that for some lower-level positions, it is indeed a problem that sometimes job ad templates use very formal English. This is not very accessible to that target group. Thus we have added an option for "Simple English" that can be used for positions with lower requirements.

# Service Architecture

The service architecture depicts the software system used in the digitalization of the recruitment process. The aiHR Buddy web application is the center piece as it serves as the main user interface towards the process. Camunda is the workflow engine and serves as the data model of the processes. Weaviate is only used as a vector store of employee profiles and job ads: whenever an employee or job ad is saved into Weaviate, it will automatically create embeddings and save as a vector. This allows for vector-based similarity search and is used in the process to find potential internal candidates for a vacancy.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/service-architecture.png">
<img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/service-architecture.png" style="width:100%; height:auto;" />
</a>


# Scope of the Process Improvements and Digitization

- A small web app with the name "HR Buddy" is used by hiring managers to start a new process instance via filling in a form
  - hiring manager enters job title, office, and department
  - hiring manager adds a few required skills
  - **Automation:** based on position title and skills, a job ad is automatically generated using OpenAI API ("ChatGPT")
  - the hiring manager can adjust the job ad if needed before confirming
- **Automation:** automate the internal candidate screening using neural search (i.e., vector representation of the job ad matched against vector representations of the employees)
- **Automation:** automate the job posting: we simulate publishing the job ad by posting the job add via API to a Mastodon account
- **Error Handling Scenario:** job can not be posted on Mastodon, a human needs to intervene to post it manually otherwise there will be no candidates for the vacancy
- Candidates can browse the job ads on the "HR Buddy" web app
- Upon clicking on "Apply" in the web app, the candidates are taken to a pre-filled Google Form where they can enter their details
- **iSaaS:** the Google Form submission triggers an event-based, multi-instance expanded subtask for each applicant via Integromat / MAKE.com
- **Self-service:** scheduling integration for applicants to select suitable time window for interview
- **iSaaS:** Integromat (MAKE.com) possibly for starting process instances via a Google Form and posting the job ad to Mastodon
- **Chatbot**: use a chatbot to collect information from the candidate: do the screening of the candiates via the Chatbot
- **Automation:** automate the rejection of candidates: after 14 days in the pipeline without anyone taking action, the candidates are rejected
- Video interview: we only do a form for HR to leave the interview feedback (but do not automate the integration with video call tools)
- If another error scenario is required: we can simulate "error" handling for the case the final candidate rejects the employment offer and the process instance is left without candidates 

# Considerations

There were some considerations when we built and digitalized the new process:

- error handling in the process
    - what error handling pattern to use
    - interrupting vs. non-interrupting error events
    - at least 1 error scenario should be covered 
- service tasks:
    - are they synchronus or asynchronous
    - are they message producers or consumers
    - what data is exchanged
    - webhook, REST API call, messaging, ...
- how do we trigger a new process instance (e.g. via a ```POST``` on the Camunda REST API)
- how do we glue different services together? (MAKE.com as middleware, self-scripted middleware)
- how does the customer interact with the process, e.g. a chatbot or UI
# Creativity of the Solution

We chose a universal business process that is occurring in every company, namely the HR recruitment process. While the choice of the process is not creative, we aim to bring creative and innovative solutions to the process. Digitalisation of business processes is not about creative processes, it is rather about creative and innovative solutions to common business processes. Thus, digitalization with innovative solutions can potentially have a broad impact on many businesses!

* **Posting Job Ads.** As we do not have accounts with hiring platforms (such as LinkedIn Recruiter or jobs.ch), we simulate the posting of the job ad by using Mastodon social media (an open-source Twitter alternative). It serves as proof of concept that no human involvement is needed for the task to job the post ads to various platforms. 
* **Generating Job Ads.** We use an engineered prompt for GPT-4 (OpenAI, San Francisco, CA, USA) to generate the job ads with HTML formatting based on the position title and a few skill keywords that the hiring manager can enter. Additionally, we added a fun feature: you can choose the English language that you want to use for the job ad. Besides exotic variants, such as Pirate English, or Yoda English, we have spoken to an HR project manager that mentioned that for some lower-level positions, it is indeed a problem that sometimes job ad templates are using very formal English. This is not very accessible to that target group. Thus we have added an option for "Simple English" that can be used for positions with lower requirements.
* **Full Automation of Job Offering (embedded subprocess).** As is visible from the colored to-be process, the last steps of the process are fully automated, i.e., they are all in blue color which means that they do not need any human involvement. Once the manager confirms the shortlist priority order, no human involvement is needed to reach the end of the process. This is a huge improvement over the problems that were identified at the start of the digitalization in the as-is process.


# Service Architecture

The service architecture depicts the software system used in the digitalization of the recruitment process. The aiHR Buddy web application is the centerpiece as it serves as the main user interface for the process. Camunda is the workflow engine and serves as the data model of the processes. Weaviate is only used as a vector store of employee profiles and job ads: whenever an employee or job ad is saved into Weaviate, it will automatically create embeddings and save them as a vector. This allows for vector-based similarity search and is used in the process to find potential internal candidates for a vacancy.

The following service architecture is modeled in [C4 Level 2](https://c4model.com/) notation.

<a target="_blank" href="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/service-architecture.png">
<img src="https://raw.githubusercontent.com/DigiBP/Team-Bananas/main/docs/service-architecture.png" style="width:100%; height:auto;" />
</a>


# Scope of the Process Improvements and Digitization

- **User-Centricity:** We created a user-centric interface to the process: a small web app with the name [Digisailors aiHR Buddy](https://digisailors.ch/) is used by Hiring Managers, HR staff, and applicants alike to interact with the process.
-  **Automation I:** based on the position title and a few skills that the hiring manager is asked to fill in, a job ad is fully automatically generated using OpenAI API GPT-4 model. The generated job ad is fully formatted in proper HTML.
- **Hybrid Intelligence**: the hiring manager can adjust the job ad if needed before confirming. By mentioning a few skills that are injected into the prompt onto OpenAI, the hiring manager can easily steer the direction of the AI to generate more succinct job ads.
- **Automation II:** automate the internal candidate screening using neural search (i.e., vector representation of the job ad matched against vector representations of the employees). This is realized with [Weaviate](https://weaviate.io/) vector serach engine and embeddings created with [```text2vec-openai```](https://weaviate.io/developers/weaviate/modules/retriever-vectorizer-modules/text2vec-openai).
- **Automation III:** automate the job posting: we simulate publishing the job ad by posting the job ad via API to a [Mastodon account](https://mstdn.social/@digisailors).
- **Automation IV:** using a decision logic that was modeled as a decision table, we created a corresponding formula in [a Google Sheets](https://docs.google.com/spreadsheets/d/1F1Y81U2otXVDDMZmYvRtMwjHDRDDAr4BY2G1eMHTj7c/edit?usp=sharing). Based on questions answered by applicants in [a Google Forms](https://forms.gle/oMGnAWhgLUU3ZYnF7), the Google SheetS and formula automates the scoring. Depending on the score, applications are categorized into A, B or C:
    - A candidates are on the interview and shortlist track.
    - B candidates are on the waitlist and can be upgraded to A or downgraded to C anytime.
    - C candidates are automatically rejected. 
- **Automation V:** The rejection of candidates is fully automated. Whenever an applicant is downgraded to category C, it triggers sending a rejection email via an external subtask that is handled via an external Camunda Client.
- **iSaaS:** Candidates can browse the job ads on the aiHR Buddy web app. To apply, they can fill in a Google Form with their details. The Google Form submission triggers the scoring and A-B-C grading in the Google Sheet. The Google Sheet is connected with a MAKE Integromat scenario. Each new row in the Google Sheet will trigger the scenario. The scenario triggers a new applicant process instance in Camunda. 
- **Self-service:** scheduling integration for applicants to select a suitable time window for an interview
- **Error Handling Scenario:** the error handling relates to a business error (not a technical error such as a bug). The process-related error that can happen is that no candidate is left that could accept the job offer. We have implemented an error handling using an embedded subprocess for the job offering steps that include decision gateways that can lead to an error end event. On the boundaries of the subprocess we listen for these events and react accordingly:
    - Candidate declined job offer → take the next candidate from the shortlist to offer the job
    - No candidate left on the shortlist → complete the process via the "Recruitment canceled" end event

# Out of Scope

- **Video interview**: we did not integrate Zoom or Teams. Instead, we only show a form for the HR staff and the Hiring Manager to leave the interview feedback (but do not automate the integration with video call tools, i.e., we assume that the interview could be done physically, on the phone, or via a video conferencing tool). Thus the form option is the most flexible implementation. 

***

**Next Chapter:** [05 Process Steps and Implementation](https://github.com/DigiBP/Team-Bananas/wiki/05-Process-Steps-and-Implementation)

***
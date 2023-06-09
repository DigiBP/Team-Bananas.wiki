_This page contains some notes from the coachings. It documents the path we have travelled during the project..._


# Considerations for the Process Digitalization

There were some considerations when we built and digitalized the new process:

- error handling in the process
    - what error handling pattern to use
    - interrupting vs. non-interrupting error events
    - at least 1 error scenario should be covered 
- service tasks:
    - are they synchronous or asynchronous
    - are they message producers or consumers
    - what data is exchanged
    - webhook, REST API call, messaging, ...
- how do we trigger a new process instance (e.g. via a ```POST``` on the Camunda REST API)
- how do we glue different services together? (MAKE.com as middleware, self-scripted middleware)
- how does the customer interact with the process, e.g. a UI

# ❓ Feedback from 1st Coaching

* the process should be extended a bit
the process is pretty standard now (it is the most commonly chosen by students)
* we should make it a bit more unique and innovative when we design the to-be process
* we should add 1-2 more service tasks
next step is to define the to-be process
* email communication can be done via MAKE / Integromat (Integromat can deal with emails sending, receiving, saving attachments) 
* update the as-is process:
    - we have 3 roles (hiring manager, HR staff, and candidate)
    - for as-is process, we do not identify the markers (service task, user task, etc) as this would indicate that we already use a workflow engine (use a simple task instead)
* for parallel subtasks: use expanded subprocess in Camunda and use parallel or sequential multi-instance (we need to check the Camunda 8 platform docs)
* for CVs we can simply store into a Google Drive and use MAKE integration (in MAKE we can also use the HTTP and the Web Hook)
* goal by next week: update the as-is process, define the to-be process, deploy to Camunda (we have a tenant ID for Team Bananas), business rules for the rules-based task, and maybe try to have the Google Forms ready that can trigger a new process instance. 

# ❓ Feedback from 2nd Coaching

* the to-be-process is now good and sufficient
* try to use MAKE instead of own JavaScript code (used Google Form, Google Sheets, MAKE for the applicant process)
* try to split the work balance in the team
* next steps and goal are to define by next week:
  * register and open the "Trello" board with the open assigned task
  * skeleton of the user interface (openAI API) and connect with Camunda API
  * prepare 20 different profiles of people (IT Manager, DevOps Engineer,...)
  * create a Mastodon account with the Mastodon API
  * open and register for the Google API (in the Google Cloud Console) and create there an empty google-excel-sheet with 3 tabs (questions, candidates, job add)
  * implement the Longlist-Category in the to-be-process in Camunda
  * define questions for the pre-check and try to have the Google Form ready that can trigger a new process instance via MAKE

# ❓ Feedback from 3rd Coaching

* the two processes are good now
* relating to presentation: we should demo the app :)
* we should use the screenshots in the presentation only as a fallback in case something goes wrong.
* in the presentation we should do the formula Google Sheets and MAKE scenario on another computer to not show that we did not automate this step
* automating that Google Sheets formula step is not really necessary
* we asked if we have the right type of tasks in our process and Charuta explained again the differences and confirmed that the service tasks are fine in our process.

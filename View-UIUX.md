# UI/UX Flow Map:

<img width="100%" height="100%" alt="Screenshot 2026-03-26 at 10 19 21 AM" src="https://github.com/user-attachments/assets/56253cb2-4dcc-42e7-ab6b-d9e411bc4a64" />


**Figma Prototype: [here](https://www.figma.com/proto/n9e5gUshpEYA![alt](url)Z1AL3POYQq/Peach-Tree-UI-UX-Prototype?node-id=48-534&p=f&t=5HWBoETF1rx0FdZD-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=48%3A534)**

**Github Repository: [here](https://github.com/MarcellaHouston/peachtree)**

# Final UI/UX Design:

### Demo/Tutorial Flow
A user has limited functionality to try out our app without creating an account. They can create and edit goals and navigate to different tabs, however any other functionality including goal guidance, weekly recaps, and end of day check in requires a user to create an account.

<img width="100%" height="100%" alt="Screenshot 2026-04-21 at 18 58 00" src="https://github.com/user-attachments/assets/d6801058-cb42-42f4-8c7a-88d06ca9720d" />

### Today’s Tasks/Daily Goal Digest View

Assuming the user is now signed in, these tasks are created using the LLM Goal Guidance feature as smaller steps to achieve a user’s goals. Upon opening the app, the user is presented with their tasks for the day. They can interact with this screen and check/uncheck any tasks

<img width="136" height="291" alt="Screenshot 2026-04-21 at 18 28 38" src="https://github.com/user-attachments/assets/a5415374-1fd6-4837-b33e-8f3ad8f9335a" />

#### Github Links
Frontend Code:

- [Task Layout](https://github.com/MarcellaHouston/peachtree/blob/76a98501d242e574fdb1f10f393068e8bbc06bc1/Reach/Views/TodayTasksView.swift#L75-L187)

- [Task Card](https://github.com/MarcellaHouston/peachtree/blob/76a98501d242e574fdb1f10f393068e8bbc06bc1/Reach/Views/TodayTasksView.swift#L189-L256)

Backend Code:

- [After creating a goal, the backend spawns an LLM Client for the “generate tasks” use case](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/bedrock/llm.py#L177-L380)

- [Which gets saved to the SQL DB and read from the /daily_goal_digest endpoint.](https://github.com/MarcellaHouston/peachtree/blob/76a98501d242e574fdb1f10f393068e8bbc06bc1/src/backend/app.py#L296-L317)


### Create Goals View
Users have two options for filling out goals
- Manually enter the goal
- Use speech-to-text (STT) feature to automatically populate the goal form. 

After using STT, users can still edit goal to their liking

<img width="502" height="508" alt="Screenshot 2026-04-21 at 18 28 15" src="https://github.com/user-attachments/assets/26c14dfe-9c4a-4edb-9453-25bd9d6a7c0a" />

#### Github Links
Frontend Code:

- [Popup with inputs for goal creation](https://github.com/MarcellaHouston/peachtree/blob/a373cdcab5e4c5ce8c22d81601c60aa9d9155206/Reach/Views/NewGoalView.swift#L22-L210)

- [Function to make Create API Call](https://github.com/MarcellaHouston/peachtree/blob/819c35985cb6e4f490e303d3221e10d05549720a/Reach/Models/ApiCall.swift#L103-L115)

Backend Code:

- [API Endpoint for Goal Creations](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/app.py#L120-L201)

### Edit Goals View
Users can click on goals to bring them to the edit page. Users can adjust, pause, or delete goals on this page. They can also receive goal guidance from the LLM upon request.

<img width="507" height="564" alt="Screenshot 2026-04-21 at 18 29 10" src="https://github.com/user-attachments/assets/a7faf476-7bcc-4108-9ea0-2e69f1055dc1" />

#### Github Links

Frontend Code:

- [Popup with inputs for user to edit goal](https://github.com/MarcellaHouston/peachtree/blob/a373cdcab5e4c5ce8c22d81601c60aa9d9155206/Reach/Views/EditGoalView.swift#L32-L223)


- Functions to make [Edit](https://github.com/MarcellaHouston/peachtree/blob/a373cdcab5e4c5ce8c22d81601c60aa9d9155206/Reach/Models/ApiCall.swift#L88-L102
), [Pause](https://github.com/MarcellaHouston/peachtree/blob/a373cdcab5e4c5ce8c22d81601c60aa9d9155206/Reach/Models/ApiCall.swift#L116-L130), [Delete](https://github.com/MarcellaHouston/peachtree/blob/a373cdcab5e4c5ce8c22d81601c60aa9d9155206/Reach/Models/ApiCall.swift#L131-L146
) API calls to backend


Backend Code:

- API Endpoints for [Edit](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/app.py#L204-L234), [Pause](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/app.py#L237-L247
), [Delete Goal](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/app.py#L250-L258)

- Database Functions for [Edit](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/sql_db.py#L53-L82
), [Pause](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/sql_db.py#L84-L128
), [Delete Goal](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/sql_db.py#L286-L290
)

### LLM Goal Guidance View
First screen shown is the edit goal screen. The user scrolls down and taps on the LLM goal guidance icon, which triggers the AI Assisted Goal Guidance Overlay to pop up. Then, the user can press the mic icon and begin to speak. If the is mic pressed again, a summary is provided to the user along with suggestions for changes. The user can select which of the changes they want to implement. Then, the user can save changes. Upon saving, the user is taken back to the goal list, with the updated goal. Note, you can also navigate to LLM Goal Guidance with a pop up that generates after creating a goal, or by pressing the AI button on the main goals screen.

<img width="50%" height="50%" alt="Screenshot 2026-04-21 at 18 38 47" src="https://github.com/user-attachments/assets/b71f0eeb-60f9-4dfb-93de-1d97d6d69b64" />

#### Github Links
Frontend Code:

- [Goal Guidance Portion of Audio Manager](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Models/Audiomanager.swift#L228-L241)

- [Goal Guidance Pop-up UI](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Views/GuidancePopupView.swift#L11-L186)

- Goal Guidance API functions

  - [Add/Remove Mod](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Models/ApiCall.swift#L41-L53)

  - [Apply Mods](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Models/ApiCall.swift#L79-L101)

- [Goal Guidance Checkbox](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/UI%20Components/SuggestionCheckbox.swift#L10-L47) & [Toggling Helpers](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Views/GuidancePopupView.swift#L188-L237)

Backend Code:

- [API Endpoint for goal guidance](https://github.com/MarcellaHouston/peachtree/blob/6f6d02e710373264d0112bdfa8f0fe0257339a55/src/backend/app.py#L668-L781)

- [API Endpoint for receiving suggestions](https://github.com/MarcellaHouston/peachtree/blob/f7917e03eef8559dca8e4b98ff5ad5db086a693a/src/backend/app.py#L599-L645)

- [Prompt](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/src/backend/bedrock/prompts/generate_guidance_suggestions.txt#L1-L13)

### Weekly Recap View

Upon navigating to the weekly recap tab, the user is shown their weekly summary, progress, streaks, and AI suggestions. The user can tap the “+” button to add the AI recommendation. The confirmation popup then displays changes with cancel or save options. If the user selects cancel, they return to Weekly Recap with no changes. If they choose to save, the user then navigates to updated Goals screen -- and should see their changes implemented.

<img width="50%" height="50%" alt="Screenshot 2026-04-21 at 18 30 31" src="https://github.com/user-attachments/assets/694b3109-0192-4ee5-a44f-f4abe2d4a24d" />

#### Github Links

Frontend Code:

- [UI for Weekly Recap](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Views/WeeklyRecapView.swift#L9-L149)

- [API Function for Fetching Recap from Backend](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Models/ApiCall.swift#L300-L364)

- [API Functions for implementing LLM Suggestions](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/Reach/Models/ApiCall.swift#L367-L416)

Backend Code:

- [API Endpoint for weekly recap](https://github.com/MarcellaHouston/peachtree/blob/f7917e03eef8559dca8e4b98ff5ad5db086a693a/src/backend/app.py#L648-L737)

- [API Endpoint for receiving suggestions](https://github.com/MarcellaHouston/peachtree/blob/f7917e03eef8559dca8e4b98ff5ad5db086a693a/src/backend/app.py#L599-L645)

- [Prompt](https://github.com/MarcellaHouston/peachtree/blob/1dcf2c5083c01e536d86b76594c85bdb89aa2ccd/src/backend/bedrock/prompts/generate_weekly_suggestions.txt#L1-L16)

### End of Day Check-in Screen
Once the user presses the moon End of Day icon or the end of day tab on the bottom nav bar, they are taken to the End of Day Check In tab. The user can then begin to speak after pressing the mic icon. The UI displays "listening" underneath the mic as long as audio is being recorded. Once the user presses the mic again, recording stops and a summary is provided. If the user is satisfied with the summary, they can press “looks good." This will take them to a confirmation screen with the same summary underneath. If they choose to "re-record" they are taken back to the initial End of Day Check in screen to record again.

<img width="50%" height="50%" alt="Screenshot 2026-04-21 at 18 30 31" src="https://github.com/user-attachments/assets/2235fb95-5dd7-464a-92c6-bba18262690e" />

#### Github Links
Frontend Code:

- [End of Day Check-in UI](https://github.com/MarcellaHouston/peachtree/blob/76a98501d242e574fdb1f10f393068e8bbc06bc1/Reach/Views/EODCheckinView.swift#L17-L131)

- [Functions to create a voice recording file](https://github.com/MarcellaHouston/peachtree/blob/bf1ad48f156af03710b9e2cfca5e1853fb44bde5/Reach/Models/Audiomanager.swift#L40-L69)

- [Functions to send audio file to backend](https://github.com/MarcellaHouston/peachtree/blob/04bcd649707d162aaf1b5fdd72e53cc6999de63d/Reach/Models/Audiomanager.swift#L81-L125)

- [Trigger the backend to save the conversation after receiving LLM summary and pressing “looks good”](https://github.com/MarcellaHouston/peachtree/blob/04bcd649707d162aaf1b5fdd72e53cc6999de63d/Reach/Models/Audiomanager.swift#L130-L164)

Backend Code:

- [AWS Transcribe API](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/transcription/aws.py#L61-L107)

- [Parse and Summarize Input: LLM Client created with “summarize transcription” use case](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/bedrock/llm.py#L114-L380)

[Route to save conversation](https://github.com/MarcellaHouston/peachtree/blob/390efc89039b80c44b8f83dbf612fbef01de72f9/src/backend/app.py#L391-L424)


# Previous Design Updates:

### Today’s Tasks Screen

During usability testing, several users had trouble understanding how many tasks they had completed for the day. When participants were asked to check what tasks they had already done, some expected to see a clear number indicator showing their progress. Because of this, we added a progress indicator to the bottom of the Today’s Tasks screen. 

This update allows users to quickly see how many tasks they have completed, understand how many tasks remain for the day, and track their progress without needing to count tasks manually.

<img width="20%" height="20%" alt="Screenshot 2026-03-11 at 7 20 25 PM" src="https://github.com/user-attachments/assets/dece8614-f549-478c-8d76-1adfcc9bfa82" />



### AI Goal Guidance Confirmation

Another issue we observed during testing happened when users requested AI goal guidance. Some users successfully completed the task but were unsure whether their changes had actually been applied. To fix this problem, we added a confirmation overlay that appears after the AI guidance suggestions are accepted. 

This update helps by clearly confirming that the AI suggestions were applied, reducing confusion from users after completing the goal guidance step, and giving users feedback that their changes were saved.

<img width= "60%" height = "60%" alt="image" src="https://github.com/user-attachments/assets/ca83388e-2f8c-4a4a-b968-b20ed4efdd44" />


### AI Goal Guidance Button Visibility

We noticed that some participants scrolled past the AI goal guidance button without realizing it was there. Because the button was located lower in the editing menu, it was easy to miss. To make the feature easier to discover, we moved the AI goal guidance button closer to the top of the goal editing screen. 

Note that this update helps because the users notice the feature faster, it reduces the chance of users skipping past the button, and it makes the AI guidance feature easier to access.

<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/feb72211-ac2b-4298-842f-5b775c43366f" />

### Additional Goal Guidance Access

Another observation from testing was that some users expected a separate place where they could access goal guidance instead of only finding it inside the goal editing screen. Several participants checked different tabs looking for a general AI guidance area. To address this, we added an additional screen that allows users to access goal guidance directly. 

Note that this update improved usability because users can access AI guidance from multiple places, the feature becomes easier to find, and the design better matches user expectations.

<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/01ad23b9-95ba-4245-9b26-204a39f609c7" />


### AI Suggestion Interaction

During usability testing, several users struggled when trying to apply AI suggestions on the Weekly Recap screen. Originally, only a small "+" icon inside the suggestion card could be clicked. Many participants tried clicking the entire suggestion card and did not realize that the smaller icon was the actual button. To fix this issue, we made the entire suggestion card clickable. 

Improvement due to users being able to interact with suggestions more naturally, the clickable area is larger and easier to use, and it reduces confusion when applying AI recommendations.

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/ad22b1e9-2ca0-47da-8ecb-143ffa7513e4" />


# Usability Testing:

Usability tests were conducted with several participants to evaluate how easily users could complete common tasks in the app.

Participants were asked to complete tasks such as:

- checking their current tasks
- creating goals
- using speech to text goal creation
- editing goal categories
- using AI goal guidance
- updating goal progress
- reviewing weekly insights

These tests helped us identify where users struggled and guided the design changes described above.


## Usability Test Participants

To evaluate the UI and overall user experience of the Reach app, we conducted several usability interviews with participants from different teams. Each interview involved asking the user to perform a set of tasks in the prototype while observing how they interacted with the interface.

These sessions helped us identify areas where users struggled, where navigation was confusing, and where improvements were needed. Each test was recorded so we could review user behavior and measure how efficiently participants completed the tasks.

The table below summarizes the participants involved in the usability testing sessions.

| Tester Name | Recorder Name | Participant's uniqname | Participant's name | Participant's team | Status | Link | Time |
|--------------|---------------|------------------------|--------------------|-------------------|--------|------|------|
| Marcella Houston | Shahd Alghurbani | jawadals | Alsahlani, Jawad F | cherrypie | Interviewed | [Link](https://youtu.be/5xXpmZtca20) | 2/27 3:30 PM |
| Aderola Owadugue | Marcella Houston | judav | Ju, David Euichan | cherrypie | Interviewed | [Link](https://youtu.be/utOCekIi2qQ) | 3/10 3:30 PM |
| Marcella Houston | Shahd Alghurbani | sgen | Gen, Shota | cherrypie | Interviewed | [Link](https://youtu.be/1Z9ld41nyS8?si=GbnHMQHuBtCs0mdj) | 2/24 4:30 PM |
| Ismael Medina | Aderola Owadugue | anuragkr | Krosuru, Anurag | kiwifruit | Interviewed | [Link](https://youtu.be/TQ9T7u3jV_A) | 3/10 5:00 PM |
| Marcella Houston | Shahd Alghurbani | bonhuynh | Huynh, Bonnie Duyen | kiwifruit | Interviewed | [Link](https://youtu.be/S6dRbS9CtwQ) | 3/10 1:00 PM |
| Shahd Alghurbani | Marcella Houston | dyst | Dong, Yanshengtian "Shawn" | kiwifruit | Interviewed | [Link](https://youtu.be/q-Jt1jXurMM) | 2/26 4:30 PM |
| Aderola Owadugue | Ismael Medina | savyyy | Brown, Savannah Lee | kiwifruit | Interviewed | [Link](https://youtu.be/Cbe3IKUHfjc) | 3/9 4:00 PM |


## Participant Task Evaluation Metrics

| Task | Description | Expected Metric |
|-----|-------------|----------------|
| Task 1 | First, check what current tasks you’ve done so far today. | 0 clicks |
| Task 2 | Manually create a goal to keep yourself going to the gym. | < 35 seconds |
| Task 3 | Using the STT feature, create a goal to construct a keto-friendly meal schedule for the day. | 4 clicks |
| Task 4 | Manually add the “Health” category to the keto-friendly meal goal. | 4 clicks |
| Task 5 | Try to get some guidance on the gym goal we recently created. | < 35 seconds |
| Task 6 | Mark that you’ve gone to the gym today. | 2 clicks |
| Task 7 | Pause the tracking of your goal about journaling. | 4 clicks |
| Task 8 | Delete your goal of brushing your teeth. | 4 clicks |
| Task 9 | Now that you’re about to go to bed, let the app know what progress you made today. | < 30 seconds |
| Task 10 | Check out the progress you made towards your goals last week and adjust your goals slightly based on those insights. | < 20 seconds |

## Numerical Results

| Participant's uniqname | Participant's name | Task 1 (clicks) | Task 2 (secs) | Task 3 (clicks) | Task 4 (clicks) | Task 5 (secs) | Task 6 (clicks) | Task 7 (clicks) | Task 8 (clicks) | Task 9 (secs) | Task 10 (secs) |
|------------------------|-------------------|-----------------|---------------|-----------------|-----------------|---------------|-----------------|-----------------|-----------------|---------------|----------------|
| jawadals | Alsahlani, Jawad F | 0 | 30 | 9 | 3 | 23 | 2 | 4 | 3 | 12 | 27 |
| judav | Ju, David Euichan | 0 | 23 | 3 | 3 | 30 | 2 | 4 | 3 | 31 | 27 |
| sgen | Gen, Shota | 30 | 40 | 6 | 5 | 42 | 3 | N/A | N/A | 45 | 60 |
| anuragkr | Krosuru, Anurag | 0 | 11 | 10 | 2 | 7 | 3 | 10 | 4 | 4 | 9 |
| bonhuynh | Huynh, Bonnie Duyen | 0 | 28 | 3 | 3 | 60 | 2 | 3 | 3 | 10 | 14 |
| dyst | Dong, Yanshengtian "Shawn" | 0 | 49 | 5 | 7 | N/A | 1 | N/A | N/A | 9 | N/A |
| savyyy | Brown, Savannah Lee | 0 | 25 | 3 | 3 | N/A | 2 | 3 | 3 | 20 | N/A |


## Usability Test Results

| Task | Expected | Actual Average | Difference |
|------|----------|---------------|------------|
| Task 1 | 0 clicks | 4.29 clicks | +4.29 |
| Task 2 | 35 sec | 29.43 sec | -5.57 |
| Task 3 | 4 clicks | 5.57 clicks | +1.57 |
| Task 4 | 4 clicks | 3.71 clicks | -0.29 |
| Task 5 | 35 sec | 32.40 sec | -2.60 |
| Task 6 | 2 clicks | 2.14 clicks | +0.14 |
| Task 7 | 4 clicks | 4.80 clicks | +0.80 |
| Task 8 | 4 clicks | 3.20 clicks | -0.80 |
| Task 9 | 30 sec | 18.71 sec | -11.29 |
| Task 10 | 20 sec | 27.40 sec | +7.40 |

Negative differences indicate that the task was completed faster or more efficiently than expected.


## Success Rate by Task

| Task | Success Rate |
|------|--------------|
| Task 1 | 85.7% |
| Task 2 | 100% |
| Task 3 | 100% |
| Task 4 | 100% |
| Task 5 | 71.4% |
| Task 6 | 100% |
| Task 7 | 71.4% |
| Task 8 | 71.4% |
| Task 9 | 100% |
| Task 10 | 71.4% |


## Summary of Findings

Overall, usability testing showed that the main workflow of the Reach app was easy for users to understand. Most participants were able to complete the core tasks without major issues.

However, testing revealed a few areas where the interface could be improved:

- some features were difficult for users to find
- users expected clearer feedback after completing actions
- certain clickable elements were not obvious

The UI changes described above were implemented to address these problems and make the interface more intuitive for new users.
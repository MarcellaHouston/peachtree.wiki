# View UI UX

## UI/UX Flow Map

**Figma Prototype: [here](https://www.figma.com/proto/n9e5gUshpEYAZ1AL3POYQq/Peach-Tree-UI-UX-Prototype?node-id=48-534&p=f&t=5HWBoETF1rx0FdZD-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=48%3A534)**

**Github Repository: [here](https://github.com/MarcellaHouston/peachtree)**

<INSERT![alt](url) FLOW MAP IMAGE HERE>
<img width="944" height="177" alt="Screenshot 2026-03-11 at 6 36 14 PM" src="https://github.com/user-attachments/assets/cea8cf57-825d-4dc0-af2a-5512993e0709" />


The diagram above shows the overall flow of the PeachTree application. The goal of the UI design was to keep navigation simple so users can move between their daily tasks, goal editing, and weekly progress screens without confusion. Users mainly interact with the Today’s Tasks screen, where they can manage their goals and track progress. From there, they can edit goals, view insights, or get AI guidance to improve their goals.

---

## UI/UX Design

### Title / Landing Screen

<INSERT IMAGE HERE>

The landing screen introduces the PeachTree app and provides a clear starting point for users. The design keeps the layout simple so users immediately understand what the app is for and can start using it right away.

The goal was to avoid overwhelming users with too much information on the first screen while still making the purpose of the app clear.

---

### Today’s Tasks Screen

<INSERT IMAGE HERE>

The Today’s Tasks screen acts as the main dashboard of the app. Users can see all of their daily goals and track progress throughout the day.

Users can:

- View all goals scheduled for the day  
- Mark tasks as completed  
- Navigate to goal editing  
- Access weekly insights  
- Use AI goal suggestions  

During usability testing, some users struggled to understand how many tasks they had completed during the day.

To fix this issue, a progress bar and numerical indicator were added to the bottom of the screen so users can quickly see their daily progress.

---

### Goal Creation

<INSERT IMAGE HERE>

Users can create new goals manually or by using the speech-to-text feature.

When creating a goal, users can:

- Enter the goal manually or using voice input  
- Assign a category  
- Set difficulty  
- Save the goal to their daily task list  

Most users were able to complete the goal creation process easily during usability testing.

---

### Goal Editing Screen

<INSERT IMAGE HERE>

The goal editing screen allows users to modify existing goals.

Users can:

- Update goal details  
- Change categories  
- Pause or delete goals  
- Access AI goal guidance  

One usability issue discovered during testing was that users sometimes missed the AI goal guidance button because it was located too far down in the menu.

To address this issue, the AI goal guidance button was moved closer to the top of the screen so users would notice it more easily.

---

### AI Goal Guidance

<INSERT IMAGE HERE>

The AI goal guidance feature helps users improve their goals by providing suggestions.

Users can request suggestions from the AI and apply those suggestions directly to their goals.

During usability testing, some users completed the guidance process but were unsure if the changes had actually been applied.

To fix this problem, a confirmation overlay was added that clearly shows when the changes have been accepted.

---

### Additional Goal Guidance Access

<INSERT IMAGE HERE>

Some users expected there to be a separate area where they could access AI guidance for their goals instead of only finding it inside the goal editing screen.

Because of this, an additional screen was added to allow users to access goal guidance directly. This makes the feature easier to find and aligns better with user expectations.

---

### Weekly Recap Screen

<INSERT IMAGE HERE>

The Weekly Recap screen allows users to review their progress over the past week.

Users can:

- See how many goals they completed  
- View streak progress  
- Review AI suggestions  
- Adjust their goals based on weekly performance  

This screen was designed to help users reflect on their habits and make adjustments for the following week.

---

### AI Suggestions Interaction Improvement

<INSERT IMAGE HERE>

During usability testing, several users struggled when trying to apply AI suggestions.

Originally, only a small "+" button inside the suggestion card was clickable. Many users tried clicking the entire suggestion card instead and did not realize the smaller button was the only interactive element.

To improve usability, the entire suggestion card was made clickable so users can apply suggestions more easily.

---

## Usability Testing

Usability tests were conducted with several participants to evaluate how easily users could complete common tasks in the app.

The tests focused on tasks such as:

- Checking daily tasks  
- Creating goals  
- Using speech-to-text goal creation  
- Editing goal categories  
- Using AI goal guidance  
- Updating goal progress  
- Reviewing weekly insights  

These tests helped identify areas where users struggled and guided several improvements to the interface.

---

## Task Evaluation Metrics

| Task | Description | Expected Metric |
|-----|-------------|----------------|
| Task 1 | Check current tasks for the day | 0 clicks |
| Task 2 | Manually create a goal to go to the gym | < 35 seconds |
| Task 3 | Create a goal using speech-to-text | 4 clicks |
| Task 4 | Add the Health category to a goal | 4 clicks |
| Task 5 | Get guidance on a goal | < 35 seconds |
| Task 6 | Mark a goal as completed | 2 clicks |
| Task 7 | Pause a goal | 4 clicks |
| Task 8 | Delete a goal | 4 clicks |
| Task 9 | Log daily progress | < 30 seconds |
| Task 10 | Review weekly insights and adjust goals | < 20 seconds |

---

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

These results showed that the core workflow of the app worked well, but some features such as AI guidance were harder for users to locate or interact with.

---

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

Tasks with lower success rates helped identify parts of the interface that needed improvements.

---

## Summary of Findings

Overall, usability testing showed that the main workflow of the app was easy for users to understand.

However, testing also revealed a few usability issues:

- Some features were difficult to locate  
- Users expected clearer feedback after completing actions  
- Certain interactive elements were not obvious  

The UI changes described above were implemented to address these issues and improve the overall usability of the PeachTree application.
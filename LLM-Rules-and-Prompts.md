# **PeachTree Coding Standards**

## Rule File Guidelines
- Please adhere to **ALL** of the following requirements and guidelines when writing code, whether you're writing your own code or using an LLM to generate code.
- _SwiftUI_ will be used for all frontend code. _Python_ will be used for all backend code. All database operations will be performed with _SQLite_.
- **ANY** and **ALL** changes to this rule file must be approved by all team members before being implemented.

### List of Used LLMS
Google Gemini

### General Principles
- Code should focus on _clarity_ and _readability_ rather than elegance and efficiency.
- Written code should be _testable_, _reviewable_, and _easily integrated_ with the rest of the codebase.
- Structure all code similarly and consistently throughout the codebase.
- Make sure all code is commented and explained.
- Names of variables should be indicative of their purpose.
    - Good:
    > numReps = 10
    - Bad:
    > nR = 10


### SwiftUI Standards
- The Observation package must be used instead of ObservableObject, @Published, @StateObject, @EnvironmentObject
- Use @State with @Observable classes instead of @StateObject
- Always mark @State as **private** to make dependencies clear
- Use **let** for read-only values, use **var** + **.onChange() for reactive reads
- Any use of **MainActor** must be justified, no indiscriminate use
- No use of **ZStack** or **GeometryReader** should be used without justification. **HStack** and **VStack** should be sufficient.
- Do not use runBlocking as a coroutine builder in production
- Do not use GlobalScope in production
- As a baseline, we will use the skill https://github.com/AvdLee/SwiftUI-Agent-Skill?utm_source=substack&utm_medium=email
- Any further customization of this skill must be approved by all team members



### Python Style Standards
- **All** Python code must pass style checks by _pycodestyle_, _pylint_, and _pydocstyle_.
#### pycodestyle
- To install, upgrade, and uninstall _pycodestyle_, use the following commands
   > $ pip install pycodestyle
   >   
   > $ pip install --upgrade pycodestyle
   >   
   > $ pip uninstall pycodestyle
- To use pycodestyle, simply run a command similar to the following in your terminal. One file or multiple can be tested at once.
   > $ pycodestyle **FILE1.py** **FILE2.py** ... **FILEX.py**
- To show source code for each error and provide any relative text from Python's PEP8 standard, you can run the following
   > $ pycodestyle --show-source --show-pep8 **FILE.py**
- More specifics into how pycodestyle works can be found at https://pycodestyle.pycqa.org/en/latest/intro.html
#### pylint
- To install __pylint__, run the following command
   > $ pip install pylint
- To use __pylint__, run a similarly structured command as:
   > $ pylint **FILE.py**
- To run pylint on multiple files, include the -j flag
   > $ pylint -j NUM_FILES **FILE1.py** **FILE2.py** **FILE3.py** ...
   >
   > $ pylint -j 3 algs.py view.py login.py
- To update or change the generated pylint configuration file, navigate to **pyproject.toml** and update the rules listed in that file.
- More specific information related to pylint can be found at https://pylint.pycqa.org/en/stable/user_guide/usage/run.html

#### pydocstyle
- To install _pydocstyle_, run the following command
   > $ pip install pydocstyle
- To use _pydocstyle_, run a similarly structured command as:
   > $ pydocstyle **FILE.py**

#### Important Stylistic Requirements and Conventions
- All imports should be on separate lines
- Avoid unnecessary whitespace as seen in the following examples
    - Immediately inside any sort of parenthesis or brace
    > **CORRECT** add(list1[0], list2[1])
    >
    > **INCORRECT** add( list1[ 0 ], list2[ 1 ] )
    - Between a trailing comma and a following close parenthesis
    > **CORRECT** position = (0,)
    >
    > **INCORRECT** position = (0, )
- Avoid trailing whitespace anywhere.
- All indentation besides continuation lines should be 4 spaces
- Lines should be no longer than 80 characters unless there's a strong reason
- Write docstrings for all functions, classes, and methods
- When catching exceptions, mention specific exceptions instead of using a bare _except:_ clause

### SQLite Standards
- **All** SQLite code must adhere to the linked style guide: https://www.sqlstyle.guide/
- Table names should ideally be collective names, or if not, plural names
    - Examples
    > team, players
- Never give a table the same name as one of its columns
- All names must begin with a letter
- Avoid camelCase names as they are difficult to scan quickly
- All table names should relate to the data they're representing
- Always use uppercase for keywords like **SELECT** and **FROM**
- Include newlines before **AND** and **OR**, after semicolons to separate queries, after each keyword definition, after commas separating columns, and whenever you need to separate code into related sections
- Joins should be indented and grouped with a newline
- Tables must have at least one key
- Specify the primary key right after the **CREATE TABLE** statement
- Define constraints right under the column they correspond to

### Constraints for AI Agents
- **All** prompts submitted to the AI and its response used in the development of this project must be put into the _Prompt History_ table below.
- **All** prompts must show that the user is making an honest and earnest effort to understand the code, not just telling the AI to do everything.
    - Good:
    > "I want to implement an authentication system in Python that uses SHA512 hashing. I tried XYZ but I'm failing these tests because ... I'm thinking about doing ABC in this way. Am I thinking about this correctly?" 
    - Bad:
    >"Design and implement a fully functional user authentication system that uses SHA512 Hashing for a mobile app"
- **All** AI sources must be properly _documented_ and _credited_ either in the project documentation or the codebase.
- **All** AI-generated code must be reviewed, tested, and approved before it can be inserted into the codebase.

### Functions & APIs
- Each function should perform only one operation for simplicity.
- Each function should be at most 40 lines of code, unless deemed absolutely necessary by both the coder and all reviewers.
- There should be at least one blank line between each function definition.
- Use pure functions whenever possible
- Functions should not have any side effects

### File Structure
- All test files should contain "test" in their name
    - Example
    > test_login.py
- All filenames should be indicative of their function and must contain a brief commented summary of the operations contained in the files.


## Prompt History
#### Here is where all LLM prompts used to help develop our code will be stored.

| **Date** 	| **Purpose** 	| **Prompt** 	| **Response** 	| **LLM Used**  |
|------	|--------	|---------	|----------	|----------      |
| 3/13     	|   Initial  Template Draft of skeletal endpoints     	|   I need template Flask handlers for the core data-model surface. POST /goals returns my goal list plus a new_week flag and the current week's schedule. POST /goals/create takes a new goal and kicks off LLM task generation so the tasks are persisted right away. POST /goals/update patches a goal by id and POST /goals/delete removes one. POST /goals/snooze takes a goal id and a number of weeks, slides active_date forward by that many weeks, and strips that goal's tasks out of the live week schedule. POST /tasks/complete takes user_id, task_id, and a boolean status. POST /schedule/weekly returns the same shape as /goals, and POST /daily_goal_digest returns today's tasks as entries of task_id, task, goal_name, and completed. |  I've added the handlers to app.py, each delegating to a helper in sql_db.py. /goals calls check_new_week and returns goals plus the new_week flag and schedule. /goals/create inserts the goal and then fires LLMClient with GENERATE_TASKS so the generated tasks land in the same request. /goals/update and /goals/delete wrap db.update and db.delete. /goals/snooze goes through a new db.snooze helper that shifts active_date and clears the goal's entries from week_schedule so it disappears from today's plan immediately. /tasks/complete flips the flag via set_task_status, which also keeps the goal's cumulative counters in sync. /schedule/weekly reuses check_new_week. /daily_goal_digest pulls today's slice out of week_schedule through get_daily_tasks and joins in goal names. I've also added assign_weekly_tasks (round-robin task distribution across the user's available days) and this_sunday (anchors the week rollover).   |     Claude Code    |
|    3/13/26  	|        Initial Template Draft and Setup of ChromaDB 	|       I want a small vector store for "talking points" — short per-user facts the LLM can pull in as context during guidance. My draft is one Chroma collection with sentence-transformer embeddings and two functions: store and query by semantic similarity. Each point carries user_id, a document, and a verbose_summary the LLM can drop into prompts. I want two classes: static traits (height, dominant hand — always surface on query) and time-bounded facts (training for a marathon, moving in June) that expire at end_timestamp. |        The module is at chromaDB/chroma_db.py. It uses chromadb.PersistentClient at "./chroma_db" with a collection named "talking_points" wired to SentenceTransformerEmbeddingFunction on all-MiniLM-L6-v2. store_talking_point takes user_id, document, verbose_summary, static_trait, and end_timestamp, assigns a UUID point_id, and persists the metadata. Static points get end_timestamp stamped with 253402300799 (roughly year 9999) so the time filter never drops them. query takes query_text plus optional check_end_timestamp, user_id, and n_results; it runs the embedding search over non-static points filtered by "end_timestamp greater than or equal to now," separately fetches every static trait for the user, and merges them into one dict with parallel ids, documents, metadatas, and distances — static traits carry distance None so callers can distinguish them. 	|       Claude Code         |  
| 3/17/26 | Explain how to poll and retrieve transcription from AWS | I’ve successfully started an AWS Transcription job. How do I get the transcription back from AWS? Here’s what I have so far(code) | Provided code of a polling loop that contacts AWS for the transcription. | Gemini |
| 3/17/26 | Generating tests for speech to text | Can you generate a pytest suite that actually connects to AWS to test the transcription service(code) | Provided a full pytest suite of my transcription code that actually connects to AWS. | Gemini |
|   3/23   	|        Understand abstracted API calls	|         I'm trying to make a swift class to call an api, and I want to have a generic function that does all the work and specialized functions to give that function variables, but the json output I expect changes between uses, so I can't just use one type of struct to jsondecode it. (code)  	|       It looks like you're heading toward a classic architectural challenge in Swift: making a network layer that is flexible enough to handle different types of data without repeating yourself. The solution is to use Swift Generics combined with the Decodable protocol. Instead of passing a completion handler that returns raw Data, you can tell the function which type you expect, and let it handle the decoding internally. 1. Modernizing the Approach Since you are using @Observable (iOS 17+), we should move away from the old URLSession.shared.dataTask (which uses closures) and use the modern async/await syntax. It's much cleaner and fits the rest of your class. 2. The Generic Implementation Here is how you can refactor ApiCall to handle any type that conforms to Decodable: (code) Key Improvements Made    Generics (<T: Decodable>): This is the "magic" part. When you call sendRequest, Swift looks at what variable you are assigning the result to (e.g., [GoalItem]) and automatically treats T as that type.    Async/Await: By using try await URLSession.shared.data(for: request), you eliminate the need for complex nested closures and @Binding error messages inside the logic.    Error Handling: Instead of passing a Binding<String> (which is usually a UI concern), the function now throws. This allows your specialized functions to catch errors and decide how to show them to the user.    Type Safety: You no longer need to manually handle Data in your refreshGoals function. You get back the actual objects you want.   	|       Google Gemini         |
| 3/24/26 | API Structuring | How to structure saveConversation? (code) | Refined the POST request to include a JSON body containing userId and transcription instead of a simple URL string. | Gemini |
| 3/26/26 | Hosting on EC2 via systemd and gunicorn | help me host flask with gunicorn, then make it a systemd process with nginx | Gave instructions and code blocks to install and set up gunicorn systemd process, and likewise with nginx | Gemini |
| 3/26/26 | Figuring out how to send audio file via http request | Is flask capable of receiving raw binary data for audio file upload or does it need multipart |  Answered that passing parameters in header and raw audio file in body is possible | Gemini |
| 3/26/26 | Figuring out how to run similarity model for ChromaDB on a cpu-only EC2 instance | Getting “'Execution Error: [ONNXRuntimeError] : 1 : FAIL : Hardware discovery failed'. why? |  Explained that I had to declare a custom inference model in chroma handler | Gemini |
| 3/27/26 | Hardware Debugging | Diagnosing app crashes on physical devices during audio input. | Identified a Privacy Violation; explained how to add NSMicrophoneUsageDescription to the Info.plist and handle permissions in Swift. | Gemini |
| 3/27/26 | Logging & Debug | Adding debug print statements to check why summaries weren’t being returned for Eod Checkin (code) | Inserted debug prints to verify that the transcription and summary data were actually being received back from the backend. | Gemini |
|    4/04/26  	|        Initial Template Draft of MVP endpoints	|       I want templates for four more endpoints, all backed by LLMClient. POST /receive_suggestions takes user_id and a changes array (each entry carries goal_id plus any of name, end_date, difficulty, days_of_week), applies the edits, reassigns tasks for the current week if day coverage shifted, and returns 204. GET /weekly_recap takes user_id, pulls the prior week's schedule and per-goal stats, and returns suggestions via GENERATE_WEEKLY_SUGGESTIONS. POST /goal_guidance is an audio endpoint — headers User-ID, Username, Goal-ID, Authorization, File-Type (".m4a" default, ".wav" supported), body raw audio — that should transcribe, run EXTRACT_SEMANTICS, then GENERATE_GUIDANCE_SUGGESTIONS. POST /extract_goal is the same shape minus Goal-ID and returns a structured goal via EXTRACT_GOAL_CONTENT with name, end_date as YYYY-MM-DD, difficulty in "easy, medium, hard", days_of_week like "monday,wednesday,friday", and a measurable field.  	|       All four handlers are in app.py. /receive_suggestions walks the changes array through db.update and then calls assign_weekly_tasks for the current Sunday to re-slot the edits; no LLM call. /weekly_recap packages the prior week and per-goal progress and hands it to LLMClient with GENERATE_WEEKLY_SUGGESTIONS. /goal_guidance runs the audio through aws.transcription_service, pipes the transcript into EXTRACT_SEMANTICS, and then calls GENERATE_GUIDANCE_SUGGESTIONS with the daily tasks attached as context labeled "User's Daily Tasks:". /extract_goal does the same transcription pass and hands the transcript to EXTRACT_GOAL_CONTENT.  |       Claude Code         | 
| 4/12/26 | Generating tests for auth routes | Can you generate a pytest suite that tests the login and signup endpoints(code) | Provided a full mocking pytest suite that tested the auth endpoints. | Gemini |
| 4/12/26 | Generating tests for checkauth | Can you generate a pytest suite that tests the checkauth helper function. It’s called in every endpoint besides login and signup.(code) | Provided a full mocking test pytest suite that tested the checkauth function logic. | Gemini |
| 3/13 | Searching for existing UI packages similar to what Figma has. I decided not to go with this plan but it influenced my decision. | Is there an existing github repo or source that replicates the Figma UI into Swift? | Gave list of repositories that do so. | Gemini |
| 4/10 | Learn how to draw lines and fill specific area in Swift | What Swift frameworks or existing functions are used to draw a curved line as well as to fill the above area with color in a screen? | Described SwiftUI Path struct and UIBezier.  | Gemini |
| 4/13 | Optimize a global data structure for navigation and authentication screens | Why is it wrong to use @State and @Binding everywhere in Swift. What is the most optimal data structure that removes this liability? |  Violates the Single Source of Truth principle, creating tightly coupled, untestable, and "spaghetti" view code | Gemini |
| 4/14/26 | Generating tests for Glicko logic | Generate a pytest suite using mocking that tests the logic of my Glicko class.(code) | Provided a full mocking pytest suite testing the logic of the Glicko math functions. | Gemini |
| 4/14/26 | Generating tests for cron job (daily Glicko update) | Generate a pytest suite using mocking that tests the logic of my daily Glicko update function.(code) | Provided a comprehensive pytest suite of the glicko_daily_update function | Gemini |
| 4/15/26 | Creating a cronjob | How do I set up a cronjob, both on the Flask side and the AWS side that runs at 11:55 PM everyday. I need it to run my daily_glicko_update function.(code) | Provided step-by-step instructions to set up a cron job on both Flask and AWS EC2 instance. | Gemini |
|4/16/26 | Complete functionality of the modify function | Can you fix the todo for days of the week in the modify function? (code) | Filled in the missing code where the TODO comment was left. | Gemini |
| 4/16/26 | Change functions to fit different schema | /Can you modify the helper functions to fit the modify API functions? (code) | Changed the helper functions for goal guidance to fit a new schema. | Gemini |
| 4/16 | Debug empty dict | help me debug assign_weekly_tasks in sql_db.py. despite having updated the users to default to having every day available in weekly_availability, generating a schedule still results in an empty dict. |  Modified file to initialize user with weekly availability. | Codex |
| 4/16 | Include changes_title in the LLM output | perfect. i also want to add a "changes_title" that gives a title for the changes_summary. i.e. Increase push up frequency if the summary is Increase push up frequency by adding more days and extend the deadline to improve completion chances. |  Modified prompt file and added checks in LLMClient | Codex |
| 4/16 | Ignore summary in keys of receive_suggestions | for receive_suggestions, add a check for if "summary" exists as a key, and if so, remove it. this will correspond to the suggested changes from guidance and weekly. | Modified receive_suggestions endpoint.  | Codex|
|      	|        	|         	|          	|                |
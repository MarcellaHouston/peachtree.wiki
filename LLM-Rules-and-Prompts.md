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
|   3/23   	|        Understand abstracted API calls	|         I'm trying to make a swift class to call an api, and I want to have a generic function that does all the work and specialized functions to give that function variables, but the json output I expect changes between uses, so I can't just use one type of struct to jsondecode it. (code)  	|       It looks like you're heading toward a classic architectural challenge in Swift: making a network layer that is flexible enough to handle different types of data without repeating yourself. The solution is to use Swift Generics combined with the Decodable protocol. Instead of passing a completion handler that returns raw Data, you can tell the function which type you expect, and let it handle the decoding internally. 1. Modernizing the Approach Since you are using @Observable (iOS 17+), we should move away from the old URLSession.shared.dataTask (which uses closures) and use the modern async/await syntax. It's much cleaner and fits the rest of your class. 2. The Generic Implementation Here is how you can refactor ApiCall to handle any type that conforms to Decodable: (code) Key Improvements Made    Generics (<T: Decodable>): This is the "magic" part. When you call sendRequest, Swift looks at what variable you are assigning the result to (e.g., [GoalItem]) and automatically treats T as that type.    Async/Await: By using try await URLSession.shared.data(for: request), you eliminate the need for complex nested closures and @Binding error messages inside the logic.    Error Handling: Instead of passing a Binding<String> (which is usually a UI concern), the function now throws. This allows your specialized functions to catch errors and decide how to show them to the user.    Type Safety: You no longer need to manually handle Data in your refreshGoals function. You get back the actual objects you want.   	|       Google Gemini         | 4/16
| 3/13     	|   Initial  Template Draft of skeletal endpoints     	|      I need template Flask handlers for the core data-model surface of my app. I want a POST /goals that returns my full goal list along with a flag for whether a new week has rolled over and the current week's schedule. I want a POST /goals/create that takes a new goal object and kicks off LLM task generation so the returned tasks are persisted right away. I want POST /goals/update for patching an existing goal by id, and POST /goals/delete to remove one. For POST /goals/snooze I want to pass a goal id and a number of weeks, and have the handler slide that goal's active_date forward by that many weeks and strip its tasks out of the live week schedule so it disappears from my plan immediately. POST /tasks/complete should take user_id, task_id, and a boolean status, flip the completion flag, and keep any cumulative counters in sync. POST /schedule/weekly should return the current week's task layout plus the same new_week flag, and POST /daily_goal_digest should return today's tasks as a list of entries carrying task_id, task text, goal_name, and a completed flag.  	|     Here's the template layout. I've added the handlers into app.py, each delegating to a helper in sql_db.py so the HTTP layer stays thin. /goals calls check_new_week, which decides whether a schedule regeneration is needed, and returns the goals list together with the new_week flag and the current schedule. /goals/create inserts the goal row through the generic db.insert helper and then fires an LLMClient call with the GENERATE_TASKS use case so the returned tasks are persisted on the spot. /goals/update and /goals/delete are thin wrappers over db.update and db.delete. /goals/snooze invokes a new db.snooze helper that shifts active_date forward by the requested number of weeks and strips that goal's tasks out of the live week_schedule, so a snoozed goal drops out of today's plan the moment the request returns. /tasks/complete flips the completion flag and keeps the owning goal's cumulative counters in sync through set_task_status. /schedule/weekly reuses check_new_week so it returns the same payload shape as /goals. /daily_goal_digest pulls today's slice out of week_schedule through get_daily_tasks and joins in goal names so the client can render the list directly. I've also added two supporting helpers in sql_db.py: assign_weekly_tasks, which round-robin distributes each goal's tasks across the user's available days, and this_sunday, which anchors the current-week rollover logic to the most recent Sunday.    	|     Claude Code    |
|    3/13  	|         	|         	|          	|                |  Claude Code
|    4/04  	|        Initial Template Draft of MVP endpoints	|         	|          	|                |  Claude Code
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
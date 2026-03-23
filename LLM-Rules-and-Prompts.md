# **PeachTree Coding Standards**

## Rule File Guidelines
- Please adhere to **ALL** of the following requirements and guidelines when writing code, whether you're writing your own code or using an LLM to generate code.
- _SwiftUI_ will be used for all frontend code. _Python_ will be used for all backend code. All database operations will be performed with _SQLite_.
- **ANY** and **ALL** changes to this rule file must be approved by all team members before being implemented.

### List of Used LLMS
_Here we will provide a list of LLMs we used to help create this project._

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
- Names of variables must either be in Camel Case format, or if they're just one word, start with either a lowercase letter or an underscore.
    - Good:
    > firstName, name, _name
    - Bad:
    > Firstname, Name, &name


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
- There should be exactly two blank lines between each function definition.
- Surround binary operators (e.g., "=", "+", "-") with single spaces to improve code readability.
- Any commented out or unnecessary code should be deleted before it is submitted to the finalized codebase.
- Use pure functions whenever possible
- Functions should not have any side effects

### File Structure
- All non-test files should be in Pascal Case format or lowercase if just one word before the file suffix (.py, .swift)
    - Examples
    > AuthenticateUser.swift, HashAlg.py, algorithms.py
- All test files should be in Snake Case format, and begin with the word _test_
    - Example
    > test_login.py
- All filenames should be indicative of their function and must contain a brief commented summary of the operations contained in the files.


## Prompt History
#### Here is where all LLM prompts used to help develop our code will be stored.

| **Date** 	| **Purpose** 	| **Prompt** 	| **Response** 	| **LLM Used**  |
|------	|--------	|---------	|----------	|----------      |
|   3/23   	|        Understand abstracted API calls	|         I'm trying to make a swift class to call an api, and I want to have a generic function that does all the work and specialized functions to give that function variables, but the json output I expect changes between uses, so I can't just use one type of struct to jsondecode it. (code)  	|       It looks like you're heading toward a classic architectural challenge in Swift: making a network layer that is flexible enough to handle different types of data without repeating yourself. The solution is to use Swift Generics combined with the Decodable protocol. Instead of passing a completion handler that returns raw Data, you can tell the function which type you expect, and let it handle the decoding internally. 1. Modernizing the Approach Since you are using @Observable (iOS 17+), we should move away from the old URLSession.shared.dataTask (which uses closures) and use the modern async/await syntax. It's much cleaner and fits the rest of your class. 2. The Generic Implementation Here is how you can refactor ApiCall to handle any type that conforms to Decodable: (code) Key Improvements Made    Generics (<T: Decodable>): This is the "magic" part. When you call sendRequest, Swift looks at what variable you are assigning the result to (e.g., [GoalItem]) and automatically treats T as that type.    Async/Await: By using try await URLSession.shared.data(for: request), you eliminate the need for complex nested closures and @Binding error messages inside the logic.    Error Handling: Instead of passing a Binding<String> (which is usually a UI concern), the function now throws. This allows your specialized functions to catch errors and decide how to show them to the user.    Type Safety: You no longer need to manually handle Data in your refreshGoals function. You get back the actual objects you want.   	|       Google Gemini         |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
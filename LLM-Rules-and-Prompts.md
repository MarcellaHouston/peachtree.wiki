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


### Swift Standards
- **All** Swift code must adhere to
- The Observation package must be used instead of ObservableObject, @Published, @StateObject, @EnvironmentObject
- Use @State with @Observable classes instead of @StateObject
- Always mark @State as **private** to make dependencies clear

- Any use of **MainActor** must be justified, no indiscriminate use
- No use of **ZStack** or **GeometryReader** should be used without justification. **HStack** and **VStack** should be sufficient.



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
- 
#### pydocstyle
- 
#### Important Stylistic Requirements and Conventions
- All imports should be on separate lines
- Avoid unnecessary whitespace as seen in the following examples
    - Immediately inside any sort of parenthesis or brace
    > **DO** add(list1[0], list2[1])
    >
    > **DON'T DO** add( list1[ 0 ], list2[ 1 ] )
    - Between a trailing comma and a following close parenthesis
- Avoid trailing whitespace anywhere.
    


### SQLite Standards
- **All** SQLite code must adhere to the linked style guide: https://www.sqlstyle.guide/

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
- There should be exactly one blank line between each function definition.
- Surround binary operators (e.g., "=", "+", "-") with single spaces to improve code readability.
- Any commented out or unnecessary code should be deleted before it is submitted to the finalized codebase.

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
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
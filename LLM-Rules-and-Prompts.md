# **PeachTree Coding Standards**

## Rule File Guidelines
- Please adhere to **ALL** of the following requirements and guidelines when writing code, whether you're writing your own code or using an LLM to generate code.
- _SwiftUI_ will be used for all frontend code. _Python_ will be used for all backend code. All database operations will be performed with _SQL_.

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


### Swift Standards
- **All** Swift code must adhere to
- All variable names must either be in Camel Case format, or if they're just one word, start with either a lowercase letter or an underscore.
- Good:
   > firstName, name, _name
- Bad:
   > Firstname, Name, &name
- The Observation package must be used instead of ObservableObject, @Published, @StateObject, @EnvironmentObject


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

### SQL Standards
- **All** SQL code must adhere to the linked style guide: https://www.sqlstyle.guide/

### Constraints for AI Agents
- **All** prompts submitted to the AI and its response used in the development of this project must be put into the _Prompt History_ table below.
- **All** AI sources must be properly _documented_ and _credited_ either in the project documentation or the codebase.
- 

### Functions & APIs
- Each function should perform only one operation for simplicity.
- Each function should be at most 40 lines of code, unless deemed absolutely necessary by both the coder and all reviewers.
- There should be exactly one blank line between each function definition.



## Prompt History

| **Date** 	| **Purpose** 	| **Prompt** 	| **Response** 	| **LLM Used**  |
|------	|--------	|---------	|----------	|----------      |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
|      	|        	|         	|          	|                |
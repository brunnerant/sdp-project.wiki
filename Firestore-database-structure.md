## Users
We describe here the structure we have adopted to store the list of QEDit users in firestore:
    
    users
    |--<user_token>
    |  |--first_name STRING
    |  |--last_name  STRING
    |  |--city STRING
    |  `--birthday DATE
    `-- ...

## Quizzes
We describe here the structure we have adopted to store the list of available quizzes in firestore:

    quizzes
    |--<quiz_id>
    |  |--languages
    |  |  |--0 "en"
    |  |  |--1 "de"
    |  |  `--2 "fr"
    |  |--string_pools
    |  |  |--"en"
    |  |  |  |--main_title STRING
    |  |  |  |--id0 STRING
    |  |  |  |--id1 STRING
    |  |  |  `-- ...
    |  |  |--"de"
    |  |  |  |--main_title STRING
    |  |  |  |--id0 STRING
    |  |  |  |--id1 STRING
    |  |  |  `-- ...
    |  |  `--"fr"
    |  |     |--main_title STRING
    |  |     |--id0 STRING
    |  |     |--id1 STRING
    |  |     `-- ...
    |  |--structure
    |  |  |--0 <question-id-0> STRING
    |  |  |--1 <question-id-1> STRING
    |  |  |--2 <question-id-2> STRING
    |  |  `--3 <question-id-3> STRING
    |  `--questions
    |     |--<question-id>
    |     |  |--title STRING (id)
    |     |  |--text  STRING (id)
    |     |   `--answers
    |     |      |--0
    |     |      |  |--helper_text STRING (OPT)(id)
    |     |      |  |--type = "matrix"
    |     |      |  |--columns INT
    |     |      |  |--rows    INT
    |     |      |  |--matrix
    |     |      |  |  |--"<row>,<col>"
    |     |      |  |  |  |--type STRING
    |     |      |  |  |  |--text STRING
    |     |      |  |  |  `--max_characters INT
    |     |      |  |  `--...
    |     |      |  `--correction (this is for later)
    |     |      |     |--"<row>,<col>" = <expected>
    |     |      |     `--...
    |     |      |--1
    |     |      |  |--helper_text STRING (OPT)(id)
    |     |      |  |--type = "graph" (not supported yet)
    |     |      |  `--...
    |     |      `--...
    |     `--...
    `--...
 
There are several remarks to make about this structure.
- supported_languages: it's an array of strings that contains all the languages in which this quiz is translated. For example, here, the languages supported by this quiz are: [ "en", "fr", "de" ]. When we load a quiz, we first load this table and search if the language of the app is supported by this quiz. If yes, we load the entire quiz, else we ask to the user in which language he wants to load the quiz.
- The questions of a quiz are stored by id. This allows very cheap reordering, addition and deletion of the questions within a quiz, by just changing the `structure` field of the quiz.
- The answers are determined by their `type`. Then, each type has a specific set of attributes. For example, matrices have `row`, `collumn` and `matrix` to determine their shape.
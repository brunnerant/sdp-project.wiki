## Users
We describe here the structure we have adopted to store the list of QEDit users in firestore:
    
    users
    |--<user_id>
    |  |--first_name STRING
    |  |--last_name  STRING
    |  |--score      INTEGER
    |  |--successes  INTEGER
    |  |--attempt    INTEGER
    |  `--quizzes    MAP[quizId STRING, title STRING]
    `-- ...

## Quizzes
We describe here the structure we have adopted to store the list of available quizzes in firestore:

    quizzes
    |--<quiz_id>
    |  |--languages ARRAY
    |  |  |--"en"
    |  |  |--"de"
    |  |  `--"fr"
    |  |--string_pools SUB COLLECTION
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
    |  `--questions SUB COLLECTION
    |     |--<question-id>
    |     |  |--index INT
    |     |  |--title STRING (id)
    |     |  |--text  STRING (id)
    |     |   `--answers ARRAY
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
- `supported_languages` is an array of strings that contains all the languages in which this quiz is translated. For example, here, the languages supported by this quiz are: [ "en", "fr", "de" ]. When we load a quiz, we first load this table and search if the language of the app is supported by this quiz. If yes, we load the entire quiz, else we ask to the user in which language he wants to load the quiz.
- `string_pools` is a sub-collection so that each string pool can be loaded individually (if it was a document, all the string pools would be loaded, which is not what we want).
- `questions` is also a sub-collection, so that they are not loaded when retrieving other fields of the document.
- The answers are determined by their `type`. Then, each type has a specific set of attributes. For example, matrices have `row`, `collumn` and `matrix` to determine their shape.
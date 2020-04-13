## Users
We describe here the structure we have adopted to store the list of QEDit users in firestore:
    
    users
    |--<user_token>
    |  |--first_name STRING
    |  |--last_name  STRING
    |  |--city STRING
    |  |--role STRING
    |  `--birthday DATE
    `-- ...

A role of a user can be: 
* 'participant'
* 'admin'
* 'editor'
## Quizzes
We describe here the structure we have adopted to store the list of available quizzes in firestore:

    quizzes
    |--<quiz_id>
    |  |--supported_language ARRAY OF STRING
    |  |  |--0 "en"
    |  |  |--1 "de"
    |  |  `--2 "fr"
    |  |--string_pools
    |  |  |--<en>
    |  |  |  |--main_title STRING
    |  |  |  |--id0 STRING
    |  |  |  |--id1 STRING
    |  |  |  `-- ...
    |  |  |--<de>
    |  |  |  |--main_title STRING
    |  |  |  |--id0 STRING
    |  |  |  |--id1 STRING
    |  |  |  `-- ...
    |  |  `--<fr>
    |  |     |--main_title STRING
    |  |     |--id0 STRING
    |  |     |--id1 STRING
    |  |     `-- ...
    |  `--questions
    |     |--<question_id>
    |     |  |--index INT
    |     |  |--title STRING (id)
    |     |  |--text  STRING (id)
    |     |   `--answers ARRAY OF MAP
    |     |      |--0
    |     |      |  |--helper_text STRING (OPT)(id)
    |     |      |  |--matrix  ARRAY
    |     |      |  |--columns INT
    |     |      |  |--rows    INT
    |     |      |  |--has_decimal BOOLEAN (OPT)
    |     |      |  |--has_sign    BOOLEAN (OPT)
    |     |      |  |--max_chars   INT (OPT)
    |     |      |  `--matrix_correction ARRAY
    |     |      |--1
    |     |      |  |--helper_text STRING (OPT)(id)
    |     |      |  |--matrix  ARRAY
    |     |      |  |--columns INT
    |     |      |  |--rows    INT
    |     |      |  `--matrix_correction ARRAY
    |     |      |--2
    |     |      |  `--graph NOT SUPPORTED YET
    |     |      `--...
    |     `--...
    `--...
 
There are several remarks to make about this structure.
1. supported_languages: it's an array of strings that contains all the languages in which this quiz is translated. For example, here, the languages supported by this quiz are: [ "en", "fr", "de" ]. When we load a quiz, we first load this table and search if the language of the app is supported by this quiz. If yes, we load the entire quiz, else we ask to the user in wich language he wants to load the quiz.
2. <question_id> and <answer_id> are not used
3. index: we store the index in case we want to update the quiz and reorder the questions. Two questions in questions collection cannot have the same index.
4. matrix, columns, rows, has_decimal, has_sign, max_chars and matrix_correction are fields related to a MatrixAnswerFormat. If we define an answer as a MatrixAnswerFormat, we don't put any field related to another AnswerFromat type in the document.
5. If we define an answer as a matrix, the fields matrix, columns and rows are mandatory, and all the other field are optional.
6. If the matrix is already pre-filled, we put the values in the matrix ARRAY and put null in the case we need to fill with the answer.
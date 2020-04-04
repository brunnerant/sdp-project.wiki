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
    |--<quizID>
    |  |--supported_language ARRAY
    |  |--title_en STRING
    |  |--title_fr STRING
    |  |--title_de STRING
    |  |--questions_en
    |  |  |--<questionID>
    |  |  |  |--index INT
    |  |  |  |--title STRING
    |  |  |  `--text  STRING
    |  |  `--...
    |  |--questions_fr
    |  |  |--<questionID>
    |  |  |  |--index INT
    |  |  |  |--title STRING
    |  |  |  `--text  STRING
    |  |  `--...
    |  |--questions_de
    |  |  |--<questionID>
    |  |  |  |--index INT
    |  |  |  |--title STRING
    |  |  |  `--text  STRING
    |  |  `--...
    |  `--answers
    |     |--index INT
    |     |--text_en STRING
    |     |--text_fr STRING
    |     |--text_de STRING
    |     |--matrix  ARRAY (OPT)
    |     |--columns INT (OPT)
    |     |--rows    INT (OPT)
    |     |--has_decimal BOOLEAN (OPT)
    |     |--has_sign    BOOLEAN (OPT)
    |     |--max_chars   INT (OPT)
    |     |--matrix_correction ARRAY (OPT)
    |     `--graph NOT SUPPORTED YET (OPT)
    `-- ...   
 
There are several remarques to make about this structure.
1. supported_language: it's an array of string that contains all the language in which this quiz is translated. example here, the language supported by this quiz are: [ "en", "fr", "de" ]. When we load a quiz, we first load this table and search if the language of the app is supported by this quiz. If yes, we load the entire quiz, else we ask to the user in wich language he wants to load the quiz.
2. 
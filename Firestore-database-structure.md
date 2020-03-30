## Users
We describe here the structure we have adopted to store the list of QEDit users in firestore:
    
    users
    |--<user_token>
    |  |--first_name(string)
    |  |--last_name(string)
    |  |--city(string)
    |  |--role(string)
    |  `--birthday(date)
    `-- ...

A role of a user can be: 
* 'participant'
* 'admin'
* 'editor'
## Quizzes
We describe here the structure we have adopted to store the list of available quizzes in firestore:
    
    quizzes
    |
    |--<quiz_id>
    |  |--title_fr(string)
    |  |--title_en(string)
    |  |--title_de(string)
    |  |--questions_en
    |  |  |--<question_index>
    |  |  |  |--text(string)
    |  |  |  |--title(string)
    |  |  |  `--answer_format(string)
    |  |  `--...
    |  |--questions_fr
    |  |  |--<question_index>
    |  |  |  |--text(string)
    |  |  |  |--title(string)
    |  |  |  `--answer_format(string)
    |  |  `--...
    |  `--questions_de
    |     |--<question_index>
    |     |  |--text(string)
    |     |  |--title(string)
    |     |  `--answer_format(string)
    |     `--...
    `--...
An answer_format can be: 
* 'matrixNxM' for a matrix of size NxM. Example: 'matrix3x3'.
* <format0>[:<text0>]? ; <format1>[:<text1>]? ; <format2>[:<text2>]? etc... for a MultiField answer format.
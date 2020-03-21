## Users
We describe here the structure we have adopted to store the list of QEDit users in firestore:
## Quizzes
We describe here the structure we have adopted to store the list of available quizzes in firestore:
    
    quizzes
    |
    `--<quizz_key>
       |--title_fr(string)
       |--title_en(string)
       |--title_de(string)
       |--questions
       |  |--<question_index>
       |  |  `--answer_format(string)
       |  `--...
       |--questions_en
       |  |--<question_index>
       |  |  |--text(string)
       |  |  `--title(string)
       |  `--...
       |--questions_fr
       |  |--<question_index>
       |  |  |--text(string)
       |  |  `--title(string)
       |  `--...
       |--questions_de
       |  |--<question_index>
       |  |  |--text(string)
       |  |  `--title(string)
       |  `--...
       `--...
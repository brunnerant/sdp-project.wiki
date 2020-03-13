## Overview
The question fragments are the fragments that handle the answering of questions. In the end product, participants will have several ways of answering questions. For example, single field answers, table answers, image drawing, ...

The answer fragments are instanciated from the question fragment dynamically, depending on the type of the question. This means that there must be a uniform communication protocol between all of them, so that it is easily extensible.

## The AnswerFormat type
The `AnswerFormat` type is a class hierarchy that can be pattern-matched on, and that represents the different types of answers. Each `AnswerFormat` subclass represents a single type of answer, and it should correspond to an `AnswerFragment` of the same name.

The `AnswerFragment` will take as its argument the corresponding `AnswerFormat`, so that it can render the input fields correctly. As a convention, we will pass the parameter with the key `QuestionFragment.ANSWER_FORMAT`, which is a public static field of the class `QuestionFragment`.

For example, there will be a `MatrixFormat` for matrices/tables answers. Therefore, there should also be a corresponding `MatrixAnwserFragment` responsible for inputing matrices from the user. Its method `onCreate` expects as argument a `MatrixFormat` value, under the key `QuestionFragment.ANSWER_FORMAT`.
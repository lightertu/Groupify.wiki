## *IMPORTANT: This page is temporary. More is to be added soon.

# New Survey Design

The new survey design is modular and abstract enough to allow for creating custom surveys and new questions easily.
This page will maintain information to help developers create their own features and design their own extensions.

## Survey Directory Structure
|Survey

|-components 

    The components directory has the SurveyView.js which renders 
    all the questions in the Redux store dynamically using QuestionView components.

|---QuestionView

    This directory contains QuestionView.js which defines the QuestionView component.
    The QuestionView components dynamically the appropriate Question View based on the type of the question.

|-----Questions

    This directory hosts the component to render specific questions based on their types.
    Each Question View is named [QuestionType]QuestionView.js.
    For example, a question with type "MultiInputTextField" will be rendered 
    using MultiInputTextFieldQuestionView, in MultiInputTextFieldQuestionView.js
    The Question View must be imported and exported through index.js
    Question Views also define the behavior of the question.
    All interactions with the store are done through the Redux Survey Methods
    which can be accessed through the props.

|-containers

    The container directory contains the surveyContainer.js file which
    maps the Redux Survey Methods and questions to the Survey View

|-modules

    The modules folder contains the actions and reducers of the Redux Store.

|---actions

    Defines Survey Actions. Survey Actions are fired using the Survey Methods.
    The survey actions trigger reducers to change the state of the Redux store.

|---reducer

    Defines Survey Reducers. Survey Reducers trigger the Action Handlers of the Redux Store.

|-----actionsHandlers

    Defines Survey Action Handlers. The Handlers define the behavior of changes in the Redux Store.

## Implementing new questions

The Survey components are built to allow maximum molecularity.
First, the Redux store - Which is a large global Javascript Object - contains immutable data structures that represent the state and data of the App.
The survey state is represented as a Map container a string title and a List of Questions.
Each Question is representing through a Map containing the following values: 
- 'type': a type of question. The type will be used to define the rendering component of the question and its behaviors. for example, if the 'type' was set to CircleSelection, the CircleSelectionQuestionView component will be used to render this question. If no rendering component is define in [Survey/components/QuestionView/Questions/CircleSelectionQuestionView.js] and exported [Survey/components/QuestionView/Questions/index.js] then the question will not be rendered.
Can be accessed in the question view through {props.type}
**Important: Only one question is allowed to have both the same type and title.
- 'title': the title of question. Used by the Redux Survey Methods, along with types to identify the question for update. Can be accessed in the question view through {props.title}
**Important: Only one question is allowed to have both the same type and title.
- 'tooltip': used to describe the question. in the question view through {props.tooltip}
- 'answers': an unordered Set of answers. used to render answers in the QuestionView component. Can be modified based on the needs for the question. can be accessed through {props.answers} in the Question View.
Can be modified through:
-- {props.addSurveyQuestionAnswer(Question Type, Question Title, Answer)}: adds answer to question with matching type AND title.
-- {props.removeSurveyQuestionAnswer(Question Type, Question Title, Answer)}: removes answer from question with matching type AND title.
-- {props.clearSurveyQuestionAnswers(Question Type, Question Title)}: removes all answers from the question with matching type and title.
Immutable getters such as .has(answer) and .get(answer) are available through direct access to {props.answers} in the Question View
- 'answersEnableMaximum': reserved for future use.
- 'answersEnableMinimum': reserved for future use.
- 'answersMaximum': reserved for future use.
- 'answersMinimum': reserved for future use.
- 'answersEnableFilter': reserved for future use.
- 'answersFilterEnableBlacklistMode': reserved for future use.
- 'answersFilter': OrderedSet. Contains answers to be used in Question View. Currently used in the Available Times Question as an option set. Further methods are to be developed soon.
- 'answersEnableFilter': reserved for future use.

*IMPORTANT: This page is temporary. More is to be added soon.
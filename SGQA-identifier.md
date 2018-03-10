The [SGQA](https://manual.limesurvey.org/SGQA_identifier) (Survey/Group/Question/Answer) identifier (in this case) is a shortcut of a question. Every survey, group and question you are creating gets a unique number assigned in your database.

SGQA identifier is formatted as `[SURVEY_ID]X[GROUP_ID]X[QUESTION_ID]` e.g. _521424X3X34_

SGQA identifier of a question can be identified by first clicking on on the desired question, **Question summary** will display. Then locate the ID as shown by the following example, 

![](https://i.imgur.com/rv10mTL.png)

The above example shows the SGQA is _**521424**X**3**X**34**_

_Optional_: If you want to double-check the SGQA,

1. Edit the question,

![](https://i.imgur.com/VqteOp3.png)

2. Append the following the line, `The SGQA identifier of this question is {SGQ}`. (Remove the line after testing)

![](https://i.imgur.com/414YVDo.png)

3. Save and close the question.

4. Preview the question,

![](https://i.imgur.com/kw0dpKm.png)

5. The question will shows up on a new tab, along with the SGQA identifier of the question,

![](https://i.imgur.com/5f48JR9.png)
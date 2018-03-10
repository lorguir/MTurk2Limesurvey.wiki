### Instruction
1. Create a new **Equation** question.

2. Set the question **Code** as `PIN` and **Question** as `Your completion code is: {PIN}`.

3. Hide the question by setting the `Display > Always hide this question` to **On**.

4. Paste the following formula ([source](https://www.limesurvey.org/forum/can-i-do-this-with-limesurvey/102984-generate-code-at-the-end-of-survey-for-mturk#128666)) to `Logic > Equation`

`{if(!is_empty(PIN),PIN,substr(time()*rand(),3,6))}`

5. Save and close the question.

6. Go to the survey `Settings > Test elements`,  append `Your completion code is: {PIN}` to the **End message** (along with your other message).

### Testing
To test it out, simply complete a survey and the completion code should show up in the response (survey needs to be activated).
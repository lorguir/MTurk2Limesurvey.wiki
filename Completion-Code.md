### Instruction
1. Create a new **Equation** question.

![](https://i.imgur.com/r5e2Zfr.png)

![](https://i.imgur.com/5eX8t35.png)

2. Set the question **Code** as `PIN` and the **Question** as `Your completion code is: {PIN}`.

![](https://i.imgur.com/iBGp64f.png)

3. Hide the question by setting the `Display > Always hide this question` to **On**.

![](https://i.imgur.com/AgHcJeA.png)

4. Paste the following formula ([source](https://www.limesurvey.org/forum/can-i-do-this-with-limesurvey/102984-generate-code-at-the-end-of-survey-for-mturk#128666)) to `Logic > Equation`

`{if(!is_empty(PIN),PIN,substr(time()*rand(),3,6))}`

![](https://i.imgur.com/EC7D1U0.png)

5. Save and close the question.

6. To show the completion code to the participant at the end of your survey. Go to the survey `Settings > Text elements`,  append `Your completion code is: {PIN}` to the **End message** (along with your other message).

![]( https://i.imgur.com/6j91baa.png)

![](https://i.imgur.com/NW4mQfr.png)

### Testing
To test it out, simply complete a survey and the completion code should show up in the response (survey needs to be activated before testing).

![](https://i.imgur.com/i0yq0te.png)

### Note
As not to confuse the participants, go to the survey `Settings > Presentation`, toggle Show "There are X questions in this survey"` and `Show progress bar` to **Off**.

![](https://i.imgur.com/akvGcvj.png)

![](https://i.imgur.com/MjyJrL4.png)
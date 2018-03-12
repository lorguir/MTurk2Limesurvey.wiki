### Introduction
Capture the Mechanical Turk/mTurk workerID by prefilling it as an 'answer' to a hidden question of your survey. When the worker/participant opens the link (of your survey) in [MTurk2Limesurvey.html](https://github.com/lorguir/MTurk2Limesurvey/blob/master/MTurk2Limesurvey.html), it will append the workerID at the end of the URL.

Prefilling answer follows to the format (more info [here](https://manual.limesurvey.org/Workarounds:_Survey_behaviour#Prefilling_survey_answers_using_the_survey_URL)),

	https://example.com/index.php?r=survey/index&sid=[SURVEY_ID]&newtest=Y&[SGQA]=[PREFILLED_ANSWER_HERE]

where [SURVEY_ID](https://github.com/lorguir/MTurk2Limesurvey/wiki/SURVEY_ID) is a shortcut to your survey and [SGQA](https://github.com/lorguir/MTurk2Limesurvey/wiki/SGQA-identifier) is a shortcut to the (hidden) question (refer to the links for instruction).

The first thing to do is to create a question.

### Instruction
1. Create a new **Short free text** question.

![](https://i.imgur.com/r5e2Zfr.png)

![](https://i.imgur.com/XFr56F4.png)

2. Hide the question by setting `Display > Always hide this question:` to **On**

![](https://i.imgur.com/AgHcJeA.png)

3. Grab the [SURVEY_ID](https://github.com/lorguir/MTurk2Limesurvey/wiki/SURVEY_ID) and [SGQA](https://github.com/lorguir/MTurk2Limesurvey/wiki/SGQA-identifier) identifier of the newly-created question (refer to the links for instruction).

4. Modify the URL (without the `[PREFILLED_ANSWER_HERE]`) in [line 64](https://github.com/lorguir/MTurk2Limesurvey/blob/d980af3131eae30607eb7fdf6d28ac049057e8b2/MTurk2Limesurvey.html#L64) of [MTurk2Limesurvey.html](https://github.com/lorguir/MTurk2Limesurvey/blob/master/MTurk2Limesurvey.html)

For example the link is `https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&521424X3X34=`

	document.write('<a href="https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&521424X3X34=' + usernameFromParamString + '" target="_blank">Click here to begin survey</a>');

### Testing
To test it out, unhide (remember to hide it back after testing) the question and prefill the answer as some random number (in this case _666_)

	https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&521424X3X34=666

Go to the link and you should see _666_ as the answer to the workerID question. 

![](https://i.imgur.com/dVtxirB.png)

workerID should show up in the response as well (survey needs to be activated before testing).

![](https://i.imgur.com/i0yq0te.png)

### Note
As not to confuse the participants, go to the survey `Settings > Presentation`, toggle Show "There are X questions in this survey"` and `Show progress bar` to **Off**.

![](https://i.imgur.com/akvGcvj.png)

![](https://i.imgur.com/MjyJrL4.png)

_Optional_: If your survey is multi-language, you'll need to specify the language in the URL by appending `&lang=[language_code]`
e.g. English survey,

	https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&lang=en&521424X3X34=666

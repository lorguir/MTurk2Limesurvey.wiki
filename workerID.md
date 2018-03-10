### Introduction
Capture the Mechanical Turk/mTurk workerID by prefilling it as an 'answer' to a hidden question of your survey. When the worker/participant click the link (of your survey) in [MTurk2Limesurvey.html](https://github.com/lorguir/MTurk2Limesurvey/blob/master/MTurk2Limesurvey.html), it will append the workerID at the end of the URL.

Prefilling answer follows to the format (more info [here](https://manual.limesurvey.org/Workarounds:_Survey_behaviour#Prefilling_survey_answers_using_the_survey_URL)),

	https://example.com/index.php?r=survey/index&sid=[SURVEY_ID]&newtest=Y&[SGQA]=[PREFILLED_ANSWER_HERE]

where [SURVEY_ID](https://github.com/lorguir/MTurk2Limesurvey/wiki/SURVEY_ID) is a shortcut to your survey and [SGQA](https://github.com/lorguir/MTurk2Limesurvey/wiki/SGQA-identifier) is a shortcut to the (hidden) question (refer to the links for instruction).

The first thing to do is to create a question.

### Instruction
1. Create a new **Short free text** question.

2. Make sure you hide the question by setting `Display > Always hide this question:` to **Off**

3. Grab the [SURVEY_ID](https://github.com/lorguir/MTurk2Limesurvey/wiki/SURVEY_ID) and [SGQA](https://github.com/lorguir/MTurk2Limesurvey/wiki/SGQA-identifier) identifier of the newly-created question (refer to the links for instruction).

4. Modify the URL (without the `[PREFILLED_ANSWER_HERE]`) in ([line 30](https://github.com/lorguir/MTurk2Limesurvey/blob/53c4b1c1084dc05bff83cd3262a94bb8d9404a1e/MTurk2Limesurvey.html#L30)) of [MTurk2Limesurvey.html](https://github.com/lorguir/MTurk2Limesurvey/blob/master/MTurk2Limesurvey.html)

For example the link is `https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&521424X3X34=`

	`document.write('<a href="https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&521424X3X34=' + usernameFromParamString + '" target="_blank">1. Begin Survey Here</a>');`

### Testing
To test it out, unhide the question and prefill the answer as some random number (in this case _666_)

	https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&521424X3X34=666

Go to the link and you should see _666_ as the answer to the workerID question. Remember to hide the question back after testing.

workerID should show up in the response as well (survey needs to be activated).

### Note
_Optional_: If your survey is multi-language, you'll need to specify the language in the link by appending `&lang=[language_code]`
e.g. English survey,

	https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&lang=en&521424X3X34=666

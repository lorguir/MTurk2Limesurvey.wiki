1. Create a new question.

The location of your specific limesurvey installation and the question that is to be prefilled must be specified. Limesurvey answer prefill URLs take the format (more info [here](https://manual.limesurvey.org/Workarounds:_Survey_behaviour#Prefilling_survey_answers_using_the_survey_URL)),

	https://example.com/index.php?r=survey/index&sid=[SURVEY_ID]&newtest=Y&[SGQA]=[PREFILLED_ANSWER_HERE]

For example, (refer to [SURVEY_ID](https://github.com/lorguir/MTurk2Limesurvey/wiki/SURVEY_ID) and [SGQA](https://github.com/lorguir/MTurk2Limesurvey/wiki/SGQA-identifier) on how to locate them)

	https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&521424X3X34=test

If your survey is multi-language, you'll need to specify the language in the link by appending `&lang=[language_code]`
e.g. English survey,

	https://example.com/index.php?r=survey/index&sid=521424&newtest=Y&lang=en&521424X3X34=test

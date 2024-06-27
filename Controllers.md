## article-controller.ts 

* **getSearchArticles**: Searches for articles based on user's level, type, genre, and subgenre, returning results that may include read status.
* **getArticle**: Retrieves a specific article by its ID, checks if the user has read it, and validates the article fields. If the article has not been read, it updates the user's article records.

## question-controller.ts

* **getMCQuestions**: Retrieves multiple-choice questions for a given article and updates the user's progress.
* **getSAQuestion**: Retrieves a short-answer question for a given article and checks if the user has already answered it.
* **answerSAQuestion**: Records the user's answer to a short-answer question and updates their progress.
* **answerMCQuestion**: Records the user's answer to a multiple-choice question, updates their progress, and adjusts their XP if the answer is correct.
* **rateArticle**: Allows the user to rate an article, updating their XP and the article record.
* **retakeMCQuestion**: Allows the user to retake a multiple-choice quiz by deleting their previous answers.

## user-controller.ts

* **getUserRecords**: Retrieves the article records for a specific user, ordered by creation date, with optional pagination.
* * getUserHeatmap: Retrieves the activity heatmap for a specific user. (We don't have a collection called heatmap. Is this deprecated?)


## article-controller.ts 

* **getSearchArticles:** Searches for articles based on user's level, type, genre, and subgenre, returning results that may include read status.
* **getArticle:** Retrieves a specific article by its ID, checks if the user has read it, and validates the article fields. If the article has not been read, it updates the user's article records.


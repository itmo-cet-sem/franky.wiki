# Stack Exchange API v2.2

Applications should be registered on Stack Apps to get a request key. Request keys grant more requests per day, and are necessary for using access_tokens created via authentication. \
All API responses are JSON, we do support JSONP with the callback query parameter. Every response in the API is returned in a common "wrapper" object, for easier and more consistent parsing.

Information that can be recognized by username:
* user_id \
`/2.2/users?inname=Hans Passant&site=stackoverflow`

Information that can be recognized by user id and can be used for collecting data:
* **tags** \
On questions: `users/{ids}/questions` \
On questions that person answered:  `users/{ids}/answers`, `questions/{ids}` \
Get the top tags (by score) a single user has posted answers in: `users/{id}/top-answer-tags` \
Get the top tags (by score) a single user has asked questions in: `users/{id}/top-question-tags` \
Get the top tags (by score) a single user has posted in: `users/{id}/top-tags`
* **badges** \
`users/{ids}`: \
` "badge_counts": {"bronze": 8471, "silver": 7990, "gold": 696}` 
* **reputation** \
`users/{ids}`: \
` "reputation": 1096717` 
* **is employee** - I didn't find what is this flag mean \
`users/{ids}`: \
` "is_employee": false` 
* **location** \
`users/{ids}`: \
` "location": Reading, United Kingdom`
* **profile creation date** \
`users/{ids}`: \
` "creation_date": 1485272167`
* **favourite questions** \
`users/{ids}/favorites` \
* **comments** \
`users/{ids}/comments`
* **answers** \
`users/{ids}/answers`
* **user network activity** \
`users/{id}/network-activity` \
Response example: \
`    {`
      `"creation_date": 1306509874,`
      `"activity_type": "badge_earned",`
      `"account_id": 22656,`
      `"link": "https://stackoverflow.com/help/badges/31/commentator",`
      `"description": "Leave 10 comments",`
      `"title": "Commentator",`
      `"api_site_parameter": "stackoverflow"`
    `}`
* **timeline** \
Get a subset of the actions of that have been taken by the users identified by a set of ids:
`users/{ids}/timeline`




# Stack Exchange API v2.2

Applications should be registered on Stack Apps to get a request key. Request keys grant more requests per day, and are necessary for using access_tokens created via authentication. \
All API responses are JSON, we do support JSONP with the callback query parameter. Every response in the API is returned in a common "wrapper" object, for easier and more consistent parsing.

Information that can be recognized by username:
* user_id \
`/2.2/users?inname=Hans Passant&site=stackoverflow`

Information that can be recognized by user id, all methods:
* `users/{ids}/answers` \
Get the answers posted by the users identified by a set of ids
* `users/{ids}/badges` \
Get the badges earned by the users identified by a set of ids.
* `users/{ids}/comments` \
Get the comments posted by the users identified by a set of ids.
* `users/{ids}/comments/{toid}` \
Get the comments posted by a set of users in reply to another user.
* `users/{ids}/favorites` \
Get the questions favorited by users identified by a set of ids.
* `users/{ids}/mentioned` \
Get the comments that mention one of the users identified by a set of ids.
* `users/{id}/network-activity` \
Gets a user's activity across the Stack Exchange network.
* `users/{id}/notifications` \
Get a user's notifications.
* `users/{id}/notifications/unread` \
Get a user's unread notifications.
* `users/{ids}/posts` \
Get all posts (questions and answers) owned by a set of users.
* `users/{id}/privileges` \
Get the privileges the given user has on the site.
* `users/{ids}/questions` \
Get the questions asked by the users identified by a set of ids.
* `users/{ids}/questions/featured` \
Get the questions on which a set of users, have active bounties.
* `users/{ids}/questions/no-answers` \
Get the questions asked by a set of users, which have no answers.
* `users/{ids}/questions/unaccepted` \
Get the questions asked by a set of users, which have at least one answer but no accepted answer.
* `users/{ids}/questions/unanswered` \
Get the questions asked by a set of users, which are not considered to be adequately answered.
* `users/{ids}/reputation` \
Get a subset of the reputation changes experienced by the users identified by a set of ids.
* `users/{ids}/reputation-history` \
Get a history of a user's reputation, excluding private events.
* `users/{id}/reputation-history/full` \
Get a full history of a user's reputation. auth required
* `users/{ids}/suggested-edits` \
Get the suggested edits provided by users identified by a set of ids.
* `users/{ids}/tags` \
Get the tags that the users (identified by a set of ids) have been active in.
* `users/{id}/tags/{tags}/top-answers` \
Get the top answers a user has posted on questions with a set of tags.
* `users/{id}/tags/{tags}/top-questions` \
Get the top questions a user has posted with a set of tags.
* `users/{ids}/timeline` \
Get a subset of the actions of that have been taken by the users identified by a set of ids.
* `users/{id}/top-answer-tags` \
Get the top tags (by score) a single user has posted answers in.
* `users/{id}/top-question-tags` \
Get the top tags (by score) a single user has asked questions in.
* `users/{id}/top-tags` \
Get the top tags (by score) a single user has posted in.
* `users/{id}/write-permissions` \
Get the write access a user has via the API.
* `users/moderators ` \
Get the users who have moderation powers on the site.
* `users/moderators/elected ` \
Get the users who are active moderators who have also won a moderator election.


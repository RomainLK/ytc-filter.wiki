ytcFilter supports several filter type to fit most of your use case.

* "Text includes": Captures messages which has the given value.
* "Author is": Captures messages from a specific author.
* "Is moderator": Captures messages from a channel moderator.
* "Is owner": Captures messages from the channel's owner
* "Regex": Captures message based on a [Javascript regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions). The regular expression must be written with the encapsulating slash "/", like in Javascript code. As a result, flags are supported.
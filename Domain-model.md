## Domain model

![](https://cdn.discordapp.com/attachments/1137764268746485761/1158649809838800907/UML_class-3.png?ex=651d0439&is=651bb2b9&hm=97392550c7c2ab24123499fa685d827845a5d308240fad4bf74de8b7e2841259&)

The image shows the project's domain model, comprising four key entities:

* Question: A query presented to users for their responses, featuring specific start and end dates.
* Choice: The available options associated with a particular question.
* Vote: The selection made by a user from the provided choices.
* User: An individual with an account, eligible to participate in the voting process.

## Relationships
* Question: Each question can have multiple choices, with a one-to-many relationship.
* Choice: Each choice is belong to only one question.
* Vote: A Vote connects a User to a Choice, indicating their selection.
* User: Users can cast multiple Votes for different Choices across various Questions.

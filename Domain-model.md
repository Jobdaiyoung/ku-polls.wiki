## Domain model

![](https://cdn.discordapp.com/attachments/1154857252440784949/1154857306488578109/UML_class-3.png)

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

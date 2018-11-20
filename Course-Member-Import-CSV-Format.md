When importing course members, your CSV must be in the following format:

[Sample CSV](https://drive.google.com/open?id=1Ga8OqPi7dlW5s4vytW2qoBC7wU8CxEwV)

| idp      | username | role      | ne_behaviour     | password |
|----------|----------|-----------|------------------|----------|
| IDP_NAME | USERNAME | USER_ROLE | create or ignore | optional |

### idp

The identity provider of this user, for example, if you are at UofT, you usually will use `utoronto`.

### username

User's username, again, if you are UofT, you probably want to use user's utorid.

### role

User's role, it can be one of the following:

* `instructor` - Instructor of the course.
* `ta` - TA of the course.
* `student` - Student of the course.
* `tutorial.TUTORIALCODE.instructor` - Instructor of a tutorial.
* `tutorial.TUTORIALCODE.ta` - Instructor of a tutorial.
* `tutorial.TUTORIALCODE.student` - Student of a tutorial.

> Note, if you apply `tutorial.TUTORIALCODE.ROLE` to a user in a tutorial, the same role will be applied to the course as well. For example: `tutorial.tut0001.ta` is the same as `tutorial.tut0001.ta` and `ta`.

### ne_behaviour

What should the system do if the `USERNAME` or `TUTORIALCODE` does not exist. Can be one of the following:

* `create` - The system will create the resource.
* `ignore` - Ignore that row.

### password [Optional]

Optional password, this is only needed when you do local authentication, and wish to create the user when one does not exist.
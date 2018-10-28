`DRAFT`

### Course Containers

All course container name must start with `course.` followed by course code. For example: `course.cscab07f18`.

For all course containers, they must contain following key/value pairs.

* `_v`: Indicates the version format, in this case, it must be `1`.
* `_name`: Name for the course.
* `_displayName`: Display name for the course.

It is application's responsibility to manage access permissions.

### Tutorial Containers

All tutorial container name must start with `course.<name>.tutorials.` followed by tut code. For example: `course.cscb07f18.tutorials.tut0001`.

For all tutorial containers, they must contain following key/value pairs.

* `_v`: Indicates the version format, in this case, it must be `1`.
* `_name`: Name for the tutorial.
* `_displayName`: Display name for the tutorial.

It is application's responsibility to manage access permissions.
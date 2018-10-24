This article will explain the basics of I.A. It is recommended for you to read this thoroughly.

## What is it?

I.A. is a central data/authentication hub for supported applications.

* It serves as a central authentication unit, registered applications only need to do OAuth with I.A.
* It serves as a data storage unit, once permission is granted to registered applications, they can then write/read data.

## System Structure

There are 2 primary entities within I.A.: User and Container.

### User

User represents an user's identity. Each user belongs to 0 or more groups.

### Container

Container represents an key/value data storage unit. Read/write/delete permissions can be separately granted to groups.

## Permissions

In I.A. all permissions are granted to groups, you cannot grant permission to individual users.

For example:

* UserA belongs to `csca48.f18.students`
* UserB belongs to `csca48.f18.tas`
* ContainerA grants read access to `csca48.f18.students`, and write access to `csca48.f18.tas`.

Then UserA can read, but cannot write to ContainerA. UserB can write, but cannot read to ContainerA.

That sounds stupid, why can't TAs read the container?

You can fix it by granting read access to `csca48.f18.tas` as well. However there is a better approach.

### Permission Inheritance

In I.A., subgroups inherit parent group's permission. If a groupA's name is a prefix of groupB's name, it is considered a parent group.

For example: 
* `csca48.f18` is a parent group of `csca48.f18.tas`
* `students` is a parent group of `students_i_like`

Therefore, in above case, you should grant read access to `csca48.f18`. `csca48.f18.students` and `csca48.f18.tas` will automatically inherit the permission granted.
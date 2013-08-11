As we are using a schemaless mongodb, we'll just call this convention.
This document shall explain the several educatopia databases and their collections.
Fields that are optional inside collections are enclosed in `[braces]`.

# educatopia
In the database called `educatopia` we store general information about educatopia as well as core content.
Currently it contains these collections: *exercises*

***

We use the following fields for the elements inside *exercises*:
`_id`: internal mongodb identifier for elements - it somehow composes out of the time the element was created

`credits`: amount of credits that this exercise awards you with

`[difficulty]`: difficulty rating, should be a number

`[given]`: facts that the task tells us

`id`:  wtf? do we need our own identifier?!

`note`: user formatted string that should contain information about where this exercise originates from

`revisions`: **WIP** field that contains the number of revisions that this task has gone through

`solutions`: array of strings containing the HTML (**WIP will be changed to markdown**) for the solution

`subjects`: array of strings denoting the subjects this exercise belongs to

`tags`: array of strings tagging the content

`task`: HTML (**WIP will be changed to markdown**) describing the task at hand

`approach`
`[flags]`
As we are using a schemaless mongodb, we'll just call this convention.
This document shall explain the several educatopia databases and their collections.

# Educatopia
In the database called `educatopia` we store general information about educatopia as well as core content.

Currently it contains following collections:


## Exercises

Documents in the exercises collection have following schema:

```
{
    _id: new BSON.ObjectID() // Internal mongodb identifier for elements (build from time, machine identifier, process id and counter starting with a random value)
    current: { // The current version of the exercise
        credits: "[1-10]", // Amount of credits that this exercise awards you with
        difficulty: "]0-1[", // Difficulty rating,
        urlid: "base64-String", // Short ID for URL leading to this exercise
        note: "", // Additional information (origin, background, …)
        solutions: [""], // Equally correct solutions in markdown
        subjects: [""], // subjects this exercise belongs to
        tags: [""], // 'Things this exercise should be associated with'
        task: "", // Description of the exercise in markdown
        approach: "", // Steps to come to a solution in markdown
        hints: [""], // Help to solve the exercise
        flags: [""] // Problems with this exercise
    },
    history: [{}] // Previous versions of the exercise
}
```
## Users
Inside the users collection, we store data that is used to identify users

```
{
    _id: "MongoDB internal ID",
    name: "users real name",
    username: "user pseudonyme",
    email: "blabla@blubb.io",
    password: "password..."
    staging: "whether user has completed registration yet, or only clicked the link inside his email"
}
```
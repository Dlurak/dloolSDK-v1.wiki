In All of the following code examples the variable dlool will be of type Dlool. In the README you can read how to create a Dlool object.

## Get Homework

### Get Paged Homework for a class

```js
dlool.homework.getPaged({
    class: '1a',
    school: 'Hogwarts',
    page: 1,
    limit: 1
});
```

Using `dlool.homework.getPaged` you can get paged homework for a class. The function takes an object as an argument with the following properties:

| Property | Type   | Description                                                                               |
| -------- | ------ | ----------------------------------------------------------------------------------------- |
| class    | string | The class for which you want to get the homework. Note that classes are always lowercase. |
| school   | string | The school for which you want to get the homework.                                        |
| page     | number | The page of homework you want to get.                                                     |
| limit    | number | The amount of homework you want to get per page.                                          |

The function returns a promise which resolves to an object with the following properties:

| Property                         | Type     | Description                                                                                   |
| -------------------------------- | -------- | --------------------------------------------------------------------------------------------- |
| totalPageCount                   | number   | The total amount of pages.                                                                    |
| homework                         | object[] | An array of homework objects. Each object has the following properties:                       |
| homework.id                      | string   | The id of the homework.                                                                       |
| homework.from                    | object   | An object indicating when the homework was assigned. The object has the following properties: |
| homework.from.year               | number   | The year in which the homework was assigned.                                                  |
| homework.from.month              | number   | The month in which the homework was assigned.                                                 |
| homework.from.day                | number   | The day on which the homework was assigned.                                                   |
| homework.assignments             | object[] | An array of assignment objects. Each object has the following properties:                     |
| homework.assignments.subject     | string   | The subject of the assignment.                                                                |
| homework.assignments.description | string   | The actual assignment.                                                                        |
| homework.assignments.due         | object   | An object indicating when the assignment is due. The object has the following properties:     |
| homework.assignments.due.year    | number   | The year in which the assignment is due.                                                      |
| homework.assignments.due.month   | number   | The month in which the assignment is due.                                                     |
| homework.assignments.due.day     | number   | The day on which the assignment is due.                                                       |
| homework.class                   | string   | The id of the class the homework is for.                                                      |
| homework.creator                 | string   | The id of the user who created the homework.                                                  |
| homework.createdAt               | date     | The date on which the homework was created.                                                   |

In case that the school or class doesn't exist a `SchoolError` or `ClassError` will be thrown.
When the page or limit is smaller than 1 a `Error` will be thrown.

```js
dlool.homework
    .getPaged({
        class: "1a",
        school: "Hogwarts",
        page: 1,
        limit: 10,
    })
    .then(console.log);
```

---

### Get All Homework for a class

** For performance reasons it is recommended to use `dlool.homework.getPaged` instead of `dlool.homework.getAll` **
Using `dlool.homework.getAll` you can get all homework for a class. The function takes an object as an argument with the following properties:

| Property | Type   | Description                                                                               |
| -------- | ------ | ----------------------------------------------------------------------------------------- |
| class    | string | The class for which you want to get the homework. Note that classes are always lowercase. |
| school   | string | The school for which you want to get the homework.                                        |

The function returns a promise which resolves to an array of homework objects.

| Property                         | Type     | Description                                                                                   |
| -------------------------------- | -------- | --------------------------------------------------------------------------------------------- |
| homework                         | object[] | An array of homework objects. Each object has the following properties:                       |
| homework.id                      | string   | The id of the homework.                                                                       |
| homework.from                    | object   | An object indicating when the homework was assigned. The object has the following properties: |
| homework.from.year               | number   | The year in which the homework was assigned.                                                  |
| homework.from.month              | number   | The month in which the homework was assigned.                                                 |
| homework.from.day                | number   | The day on which the homework was assigned.                                                   |
| homework.assignments             | object[] | An array of assignment objects. Each object has the following properties:                     |
| homework.assignments.subject     | string   | The subject of the assignment.                                                                |
| homework.assignments.description | string   | The actual assignment.                                                                        |
| homework.assignments.due         | object   | An object indicating when the assignment is due. The object has the following properties:     |
| homework.assignments.due.year    | number   | The year in which the assignment is due.                                                      |
| homework.assignments.due.month   | number   | The month in which the assignment is due.                                                     |
| homework.assignments.due.day     | number   | The day on which the assignment is due.id of the class the                                    |
| homework.class                   | string   | The id of the class the homework is for.                                                      |
| homework.creator                 | string   | The id of the user who created the homework.                                                  |
| homework.createdAt               | date     | The date on which the homework was created.                                                   |

In case that the school or class doesn't exist a `SchoolError` or `ClassError` will be thrown.

```js
dlool.homework
    .getAll({
        class: "1a",
        school: "Hogwarts",
    })
    .then(console.log);
```

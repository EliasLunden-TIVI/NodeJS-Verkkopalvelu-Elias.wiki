Using HTTP or HTTPS allows us to use the **CRUD**-architehture (Create, Read, Update and Delete)

>[!TIP]
> For more information about **CRUD**, read this Wikipedia page: [CRUD-Wikipedia](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)

- The following table includes commands / methods used by **HTTP** to Create. Read, Update, and Delete data.

| **Command** | **Use** | **In Node.js** |
|---|---|---|
| GET | Download request | `app.get('/About', (req, res)...` About page download request |
| POST | Sending data from form | `app.post('/join',(req, res)...` Sending data from an form |
| DELETE | Delete data / resource| `app.delete('/myBlog',(req, res)...` Deletes an blog page|
| PUT | Update / add data seperately |N/A|
| PATCH | Update a portion of data |N/A|
| HEAD | Sending data like cookies without a response |N/A|

Addittionally, there are other commands, such as connect and trace, but they are not relevant.

- You can read more about them here: [Mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
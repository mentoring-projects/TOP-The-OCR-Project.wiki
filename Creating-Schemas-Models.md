**This wiki page is focused on the code implemented in this project, and is not valid as a generic approach to schema/models**

So, we decided to use Cloudant as our database, and by default, it has no way to define schema, the npm package for Cloudant also doesn't implement schema (differently from Mongoose that not only implements schema but also implements models).
First things first, let's define the difference between a model and a schema:

 - Schema: Specifies requirements on data types, required fields, data format, minimum/maximum values, etc.
 - Model: A model is a class with properties and functions that represent and interact with a DB resource, the properties come from a schema and the functions are used for data access (querying/inserting/updating data from/to the DB) and data format (custom getters and setters).

In `TOP`, we decided to create a `DBClient` module to access the DB, so functions for accessing data are stored in this module. Because of that, our models will only hold custom getters and setters.

So, there's 2 things we need to define, a schema for our resource menu and its model. In order to define the schema, the best approach I was able to find was using [JSON Schema](http://json-schema.org/). JSON Schema, as described in its first page, "is a vocabulary that allows you to annotate and validate JSON documents.". It let us create a JSON document to define everything a schema must define, so it's a perfect fit for our needs (creating Cloudant Schemas).

For our models, we can use ES5 [getters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get) and [setters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set), here we can do all sorts of validations based on the format of the data (adresses must have street number for example).

With all that said, JSON Schema contains regex validation, so I'm not sure if we even need a model after all, my suggestion would be starting Schema only, and improve it with models in the future if needed.

On the JSON Schema website, I found this npm module: [AJV](https://github.com/epoberezkin/ajv), that implements the validation step using defined schemas, this will facilitate our validation process. If we decide to start without models, validation would be made in the `DBClient` model functions, creating a private function to validate and throw errors when requests are not valid could be useful.

Let's try to update this page with basic schema definition steps as we start creating schemas for `TOP`.

Regarding file organization, I think the lib folder is the most appropriate place to put our schemas, maybe creating a `schemas` folder in there?
# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name:** CHEANG Seyha
- **Student ID:** e20221098
- **Learner Lab user name:** Seyha
- **Date completed:** 26 Nov 2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. **`Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?**
   - Because the `Fruits` table defines a **composite primary key** consisting of both a **partition key (`Name`)** and a **sort key (`Color`)**.
   - When a table has both a partition key and a sort key, DynamoDB enforces uniqueness on the **combined pair `(Name, Color)`** rather than on `Name` alone. Multiple items can share the same partition key (`Apple`) and be stored together in the same logical partition as long as each item has a distinct sort key value (`Red` vs. `Green`).

2. **Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.**
   - Under the hood, Amazon DynamoDB's low-level HTTP API exposes all data-plane operations—including read operations like `GetItem`, `Query`, and `Scan`—exclusively as **HTTP `POST`** requests sent with a JSON request body (specifying `TableName` and `Key`) and an `X-Amz-Target` header (`DynamoDB_20120810.GetItem`).
   - Standard client HTTP `GET` requests carry parameters in the URL path and query string rather than in a JSON body. Therefore, API Gateway must translate the incoming `GET /fruit/{name}?color=...` request into an authenticated `POST` request with a JSON payload that DynamoDB's `GetItem` action understands.

3. **What does a mapping template do? Use your GET template as the example: where does each value come from?**
   - **What a mapping template does:** A Velocity Template Language (VTL) mapping template transforms the incoming HTTP request data (URL path parameters, query string parameters, headers, or JSON body) into the exact payload structure expected by the backend integration—or transforms the backend response before returning it to the client.
   - **Where each value comes from in the `GET` template:**
     - `"TableName": "Fruits"` — A static string hardcoded in the template naming the target DynamoDB table (`Fruits`).
     - `"Name": {"S": "$input.params('name')"}` — `"S"` specifies DynamoDB's String data type descriptor, and `$input.params('name')` reads the `{name}` **URL path parameter** mapped from `method.request.path.name` (for example, `Apple` in `/fruit/Apple`).
     - `"Color": {"S": "$input.params('color')"}` — `"S"` specifies DynamoDB's String data type descriptor, and `$input.params('color')` reads the `color` **URL query string parameter** mapped from `method.request.querystring.color` (for example, `Red` in `?color=Red`).

4. **What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?**
   - **What happened:** The request failed to return an item—DynamoDB returned a `ValidationException` error (`{"__type": "com.amazon.coral.validate#ValidationException", "message": "One or more parameter values are not valid. The AttributeValue for a key attribute cannot contain an empty string value. Key: Color"}`), or if an API Gateway Request Validator (`Validate query string parameters and headers`) is enabled on the method, API Gateway rejects the request directly with HTTP `400 Bad Request` (`{"message": "Missing required request parameters: [color]"}`).
   - **Why:**
     1. At the **DynamoDB level**, `GetItem` retrieves a single item by its **complete primary key**. Because `Fruits` uses a composite primary key (`Name` + `Color`), DynamoDB cannot execute `GetItem` with only the partition key `Name`.
     2. At the **API Gateway level**, checking **Required** on `color` without attaching a Request Validator leaves request validation set to `None`, so API Gateway still invokes the VTL template where `$input.params('color')` evaluates to `""` (`"Color": {"S": ""}`), which DynamoDB rejects because primary/sort key attributes cannot be empty strings (whereas enabling the Request Validator causes API Gateway itself to block the call before reaching DynamoDB).

5. **This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**
   - **One advantage — Lower latency, lower cost, and zero Lambda cold starts or code maintenance:** Removing AWS Lambda eliminates an extra network hop, Lambda invocation/duration billing, Python runtime patching, and cold-start latency—API Gateway forwards requests straight to DynamoDB in single-digit milliseconds.
   - **One limit — Limited business logic and complex VTL debugging:** Velocity Template Language (VTL) is designed for data reshaping, not complex application logic. You cannot easily run multi-step workflows, aggregate calls across multiple services/tables, call external third-party APIs, perform custom cryptographic checks, or write standard unit-tested Python business logic the way you can inside a Lambda function or backend server.

## Problems and how I solved them (optional)

- **Case-Sensitive DynamoDB Primary Key Attributes:** When first creating the `Fruits` table, the partition and sort keys were entered in lowercase (`name` and `color`), whereas `populate_table.py` and the API Gateway VTL mapping templates use capitalized `Name` and `Color`. Because DynamoDB attribute names are strictly case-sensitive, I recreated the `Fruits` table with `Name` (`S`) and `Color` (`S`) so both `PutItem` and `GetItem` matched the schema.
- **Deploying Changes to Stage `v1`:** Changes to API Gateway methods and mapping templates are not active on the Invoke URL until deployed. Deploying the API to stage `v1` after completing both `GET` and `POST` ensured the live endpoint reflected the latest configuration.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

- **AI suggestion:** An AI tool pointed out that calling `GET /fruit/Apple` without `?color=...` when no Request Validator is enabled causes `$input.params('color')` to render an empty string `""` in the VTL template, resulting in a DynamoDB `ValidationException` because sort key values cannot be empty strings.
- **How I checked it:** I tested calling `GET /fruit/Apple` without the `color` query string parameter against the deployed `v1` Invoke URL and inspected the JSON error response returned by the endpoint, confirming the exact behavior.

## Clean up

- [ ] `FruitsAPI` deleted.
- [ ] `Fruits` table deleted.

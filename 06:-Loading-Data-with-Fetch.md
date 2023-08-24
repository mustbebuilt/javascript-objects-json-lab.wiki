## Introducing Fetch
The `fetch` API is a powerful and flexible tool in modern web development that allows you to make network requests, typically to fetch resources from a server. It's built into most modern web browsers and provides a more modern and flexible alternative to the traditional `XMLHttpRequest` for making HTTP requests. The `fetch` API returns a promise that resolves to the response to that request, whether it's successful or not.

### 1. Basic Syntax:

The basic syntax of the `fetch` function looks like this:

```javascript
fetch(url [, options]);
```

- `url`: The URL of the resource you want to fetch. This can be an absolute URL or a relative URL within your domain.

- `options` (optional): An object containing various configuration options for the request, such as headers, request method (GET, POST, etc.), and more.

### 2. Fetching a Resource:

When you call `fetch`, it initiates a network request to the specified URL. The response is returned as a promise. The promise resolves to the `Response` object representing the response to the request.

### 3. Handling the Response:

You typically use `.then()` to handle the response once it's available:

```javascript
fetch(url)
  .then(response => {
    // Handle the response here
  })
  .catch(error => {
    // Handle errors here
  });
```

### 4. Response Object:

The `Response` object returned by the promise contains various properties and methods that allow you to interact with the response data. You can access properties like `status` (HTTP status code), `statusText` (status message), `headers` (response headers), and more.

### 5. Parsing the Response:

The response from the server is often in the form of raw data, such as JSON, text, or binary data. To work with this data, you need to parse it. For example, to parse JSON data:

```javascript
fetch(url)
  .then(response => response.json())
  .then(data => {
    // Work with the parsed data
  })
  .catch(error => {
    // Handle errors here
  });
```

The `.json()` method on the `Response` object returns a promise that resolves to the parsed JSON data.

### 6. Error Handling:

The `fetch` API handles both network errors and HTTP errors (e.g., 404 Not Found) using the `.catch()` block. If the request encounters a network error or if the response has a status code indicating an error (e.g., 404 or 500), the promise is rejected, and the error is caught in the `.catch()` block.

## Fetching Data from JSON File

Applying the above to load the data we use the `fetch` function to send a GET request to the specified URL, `"data/staff.json"`. The `.then` method is used to handle the response. We pass a callback function to `response.json()`, which asynchronously parses the response body as JSON and returns a promise containing the parsed JSON data.

```javascript
fetch("data/staff.json")
  .then((response) => response.json())
```
## Handling the Parsed Data

Here, we use another `.then` method to handle the parsed JSON data. The provided callback function takes the `data` as an argument. Inside this callback, we'll populate the table with the extracted data.

```javascript
.then((data) => {
  // ...
})
```

## Accessing the Table Element

Next we use `document.getElementById("staffTable")` to select the table element with the `id` "staffTable". This will be the container where we add rows for each staff member.

```javascript
const staffTable = document.getElementById("staffTable");
```

## Iterating through Data and Creating Rows

Within the `forEach` loop, we iterate through each item in the parsed `data` array. For each item, we create a new row (`<tr>`) element, along with two cells (`<td>`) for the name and email.

```javascript
data.forEach((item) => {
  const row = document.createElement("tr");
  const nameCell = document.createElement("td");
  const emailCell = document.createElement("td");

  // ...
});
```

## Populating Cells with Data

We set the `textContent` property of `nameCell` to display the concatenated full name using template literals `(`${item.first_name} ${item.last_name}`)`. We set the `textContent` property of `emailCell` to display the email.

```javascript
nameCell.textContent = `${item.first_name} " + ${item.last_name}`;
emailCell.textContent = item.email;
```
## Appending Cells to Row and Row to Table

We use the `appendChild` method to append the `nameCell` and `emailCell` to the `row` element. Then, we append the `row` element to the `staffTable`. This process is repeated for each staff member in the `data` array.

```javascript
row.appendChild(nameCell);
row.appendChild(emailCell);
staffTable.appendChild(row);
```

## Error Handling

If any errors occur during the fetching or parsing of the JSON data, the `.catch` method will handle them. The provided callback function logs an error message to the console.

```javascript
.catch((error) => {
  console.error("Error loading JSON:", error);
});
```

There is plenty more you can do with `fetch` including sending data but this gives you a taste of what it can be used for.

## Note on Sending Data

If you need to send data to the server, you can include it in the `options` object. For example, when sending data with a POST request:

```javascript
fetch(url, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(data)
})
```


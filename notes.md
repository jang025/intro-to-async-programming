# What is asynchronous programming?

By default, JavaScript operates synchronously; code is quickly executed line by line in the order it was written. This also means that each line of code must complete its execution before the execution of the following line can begin. If a particular task is time-consuming, it can cause a delay in the execution of subsequent lines of code.

Asynchronous programming is a way to make your program perform tasks that might take a while without blocking other tasks.

Asynchronous programming allows a program to start a task that will be completed sometime in the future without blocking other tasks. This frees up the program to execute other tasks and eventually return to the original task once it is ready.

📚 In programming, asynchronous refers to operations or events that don’t occur in sequential order.

# Why do we use asynchronous programming?

Asynchronous programming is useful for tasks that involve waiting. This usually involves scenarios where an application needs to wait for an external process, like fetching data from a database or reading a file.

Unlike synchronous programming, where the entire application might freeze during such operations, asynchronous programming allows the rest of your application to remain active. This allows your program to update the user interface or respond to user inputs while waiting for the data or file.

Asynchronous programming significantly improves the overall user experience by preventing an application from becoming unresponsive during lengthy operations. Users are not left waiting for the application to respond, leading to a smoother and more interactive interface.

You’ve likely encountered apps that utilize asynchronous programming before, but you may not have realized it. Apps like Facebook, X, various blogs, and news media sites will load only a small amount of content initially so the user can quickly view and interact with the application. As the user scrolls down the page, additional content is loaded so that there is always more to look at below whatever the user is viewing.

This feature is commonly referred to as infinite scroll, and it’s just one of many examples of asynchronous programming. If these applications tried to load all the information available on the initial page load, the user experience would suffer. Instead, the page loads with a small amount of content to get the user started and then adds more content asynchronously as they interact with the application.

Many essential tools and operations in JavaScript are designed to function asynchronously - including operations like reading files or making database queries. Understanding how to work with asynchronous code will enable you to add these features to your apps.

💡 Understanding asynchronous programming is crucial in JavaScript, especially for operations like server requests, file reading, or any other task that takes time to complete.

# Understanding callbacks in asynchronous JavaScript

A callback is a function passed into another function as an argument so it may be invoked when it’s needed. Many JavaScript functions are designed to use callbacks, including browser event handling and asynchronous requests like reading files.

# Asynchronous code and the challenge with callbacks

Developers will often nest several functions in order to perform multiple asynchronous operations that depend on one another. However, when callbacks need to call functions that also accept callbacks, it leads to deeply nested structures. This is known as “callback hell” or the “pyramid of doom”. The resulting code becomes harder to read and more difficult to debug.

Now, imagine many more layers of this structure in a larger application. While it works as intended, this code leads to deeply nested functions that become difficult to read and maintain.

# Introducing async/await

The async/await syntax is an alternate way of handling operations that don’t happen instantaneously.

📚 When the async keyword is used when defining a function, it allows us to wait for an asynchronous operation to complete before executing more code in that function.

This is accomplished by using the await operator. It pauses the execution of the rest of the code in a function until an asynchronous operation has finished. The await operator can only be used inside of an async function.

Often, we don’t want to continue executing the code in a function until we have the results of what we’re waiting on. For example, if we’re requesting data from a database, we would want to ensure we’ve retrieved that data before trying to do something with it later in the function.

## Anatomy of an async function

const functionName = async () => {
const data = await someAsyncAction();
console.log(data);
};

## Benefits of async/await

- Readable code: Using async and await makes the code flow more like synchronous code, improving readability.

- Avoids callback hell: By using await, we avoid nesting and make our code look more like a series of synchronous operations.

# What is a try...catch statement?

The try...catch statement lets us handle errors in our code without stopping the entire program.

## try

The try block contains code that might cause an error. You are telling the program, “Try to run this code — it might not work.”

If an error happens inside the try block, the program will immediately move to the catch block. Any remaining code in the try block will be skipped.

📚 Throwing an error means the code has detected something went wrong and is stopping that part of the program. When this happens inside a try block, the program moves to the catch block to handle it.

## catch

The catch block runs only if an error happens in the try block.

It receives an error object that gives details about what went wrong. You can then log the error, show a message to the user, or do something else to recover from the problem.

## Anatomy of try catch

try {
code that could potentially throw an error
}
catch(error) {
code to handle that error
}

1. The try keyword starts a block of code to run.
2. Inside the block, we write the code that might cause an error.
3. The catch keyword starts another block that runs if an error happens.
4. The error object (also called err, e, or another name) holds details about what went wrong.
5. In the catch block, we write the code to handle the error.

The purpose of this structure is to allow our program to keep running, even if something goes wrong.

## try catch in async programming

Why do we need try...catch when working with asynchronous code?

Asynchronous operations (like reading a file, fetching data from a server, or connecting to a database) depend on other systems outside your app. These systems might not work the way you expect — for example, a file might be missing or a server might be offline.

Because of this, asynchronous code is more likely to cause errors, so it’s a good idea to use try...catch to handle problems safely.

# setTimeout() method

A great example of asynchronous code in JavaScript is the global setTimeout() method. The setTimeout() method is designed execute a callback function after a specified amount of time. The setTimeout() method is asynchronous; it breaks from the ordered execution of code and does not block the execution of later lines of code.

setTimeout(callback, delay);

# Understanding JavaScript promises

Promises in JavaScript are a crucial mechanism that allow us to write asynchronous code. A Promise represents the current state of an asynchronous operation.

## Promise states

A promise can exist in one of three states:

1. Pending: The initial state of a promise when it’s created. The asynchronous operation has not been completed yet, and the results are pending.
2. Fulfilled: The asynchronous operation was successful.
3. Rejected: The asynchronous operation failed or encountered an error.

Once a promise is either fulfilled or rejected, it is considered settled, and its state can no longer change.

## Handling Promises

In modern JavaScript, many built-in methods return promises, making it easier to work with asynchronous operations.

Promises in JavaScript can be consumed in various ways including:

1. Using .then() and .catch() for chaining asynchronous operations.
2. async/await for more modern, readable, and synchronous-style code.
3. Promise.all() for executing multiple promises concurrently and handling their results together.

📚 Consuming a promise in JavaScript refers to the process of handling the eventual result (either fulfillment or rejection) of a promise.

## Creating a Promise from scratch

Promises are created using the Promise constructor, which takes a function as its argument. This function generally performs an asynchronous operation and calls either resolve (on successful completion) or reject (on failure).

const myPromise = new **Promise**((resolve, reject) => {
// Asynchronous operation
if (operation successful) {
resolve('Success!');
} else {
reject('Failure.');
}
});

# What is the Fetch API?

We have **two methods** of generating HTTP requests in HTML: **navigating using links and submitting forms**.

JavaScript allows us to make HTTP requests from our application without relying on these two mechanisms. **Using the Fetch API**, any action in JavaScript can make HTTP requests.

The Fetch API facilitates communication between a client and a server, allowing the application (acting as a client) to generate requests and process responses. The primary function provided by the API is the fetch() method.

## Anatomy of the fetch() method

**fetch(url, options)**

1. An url to the resource you want
2. An optional options object

const functionName = async (url) => {
const response = await fetch(url);
const data = await response.json();
console.log(data);
};

1. We define an asynchronous function called functionName that will accept a URL as an argument. Like any other function, the name we select does not impact how it behaves, but the name should describe what action the function carries out for readability.
2. We use fetch() to make a GET request to the specified URL inside the function. Since fetch is asynchronous, we must use await to pause the execution of this function until we receive a response. This is necessary because we can’t process data we don’t have yet.
3. Next, the response is converted into a JavaScript object using the json() method. This step is also asynchronous, so we again use the await operator.
4. Finally, the fetched data is logged to the console.

📚 The json() method converts the **JSON text** in the body of a response object **to a JavaScript object.** It’s typically applied to the response object returned by the a fetch() to handle JSON data sent from a server.

JSON, short for JavaScript Object Notation, is a **common format for storing and transporting data** across the internet. It’s structure closely resembles a JavaScript object.

JSON (JavaScript Object Notation) data, when transmitted or stored, is fundamentally represented **as a string of text**. This text adheres to a specific, well-defined format that resembles JavaScript object literal syntax.

## The options object

The options object allows you to apply various settings to a request made with the fetch method. Some of the most common properties for the options object include:

### method

The method property is used to specify the request’s HTTP method (GET, POST, PUT, DELETE, etc.). If no HTTP method is provided, the default GET method is used.

### headers

The headers property is used to set HTTP headers for the request. HTTP headers include additional information about the request, such as the type of data being submitted.

### body

The body property includes any data, such as information entered into a form. Here’s an example that utilizes the method, headers, and body property.

fetch(url, {
method: 'POST',
headers: { 'Content-Type': 'application/json' },
body: JSON.stringify({ greeting: 'Hello World!' })
});

the JSON.stringify() method converts the **JavaScript object into a JSON string**. Whenever we put JSON into the request’s body, we must also set the headers property as demonstrated above: headers: { 'Content-Type': 'application/json' }

## Making a fetch request

First, let’s define the API endpoint
const usersApiUrl = 'https://jsonplaceholder.typicode.com/users/';

📚 In the context of an API call, an endpoint refers to a specific URL where you can access or interact with a resource. In this case, we’re accessing data at this endpoint.

const getAllUsers = async (url) => {
try {
const response = await fetch(url);
const data = await response.json();
console.log(data);
} catch (error) {
console.log(error);
}
};

getAllUsers(usersApiUrl);

# What is Promise.all()?

Promise.all() is a feature in JavaScript for handling multiple promises simultaneously. It accepts an array of promises and returns a single promise that resolves when all of the promises in the array have settled.

## Why use Promise.all()?

Imagine you have multiple API calls in the same function that don’t depend on one another, and you need all the results to proceed. Instead of waiting for each call to complete one after the other, you can use Promise.all() to make these calls in parallel. Promise.all() immediately returns an error if any promise is rejected.

## Making API calls with Promise.all()

const postsApiUrl = 'https://jsonplaceholder.typicode.com/posts/4';
const todosApiUrl = 'https://jsonplaceholder.typicode.com/todos/4';

const fetchMultiple = async () => {
try {
const postsPromise = fetch(postsApiUrl);
const todosPromise = fetch(todosApiUrl);
const responses = await Promise.all([postsPromise, todosPromise]);
console.log(responses);
} catch (error) {
console.log(error);
}
};

fetchMultiple();

## Extracting data with Promise.all()

How might we use Promise.all() to extract the data from our array of responses? As we saw earlier, Promise.all() can accept an array of promises as an argument. As a result, the JavaScript map() method will be helpful here because it returns a new array containing transformed data.

In this case, we will transform the data by turning each response into a new promise. Again, note we’re not awaiting the json() method like you’re used to seeing, but instead awaiting the Promise.all() method. This means we won’t wait for one promise to be settled before creating the next one. Instead, we’ll start turning each response into a JavaScript object concurrently, and then when all of the responses have been turned into usable objects, we’ll move on.

const fetchMultiple = async () => {
try {
const postsPromise = fetch(postsApiUrl);
const todosPromise = fetch(todosApiUrl);
const responses = await Promise.all([postsPromise, todosPromise]);

    const dataArr = await Promise.all(responses.map((res) => {
      return res.json();
    }));

    console.log(dataArr);

} catch (error) {
console.log(error);
}
};

fetchMultiple();

# catch doesn’t catch all errors

Using try...catch with API calls has certain limitations. When making fetch requests in JavaScript, it is helpful to check the response.ok property in addition to using a try...catch block.

🧠 The response.ok property returns true if the response status is within the range 200–299. This range of numbers indicates that the request was successful.

Checking for response.ok is useful because:

- Response Status: The fetch API does not throw errors in response to HTTP statuses. As a result, our try...catch will not automatically detect issues with the response object.
- Precise Error Handling: By checking response.ok, you can handle HTTP error statuses explicitly. This allows you to throw a custom error and provide a more detailed error message.

## Error handling in fetch requests

// Note our endpoint is changing to an invalid endpoint to demonstrate a 404 error!
const usersApiUrl = 'https://jsonplaceholder.typicode.com/fake-endpoint/';

const getAllUsers = async (url) => {
try {
const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`HTTP Status: ${response.status}`);
    };

    const data = await response.json();
    console.log(data);

} catch (error) {
console.log(error);
}
};

getAllUsers(usersApiUrl);

## Custom error messages

Notice how we pass a **custom error message** to the Error constructor in the above code. The message includes the status of our response. **The throw operator** causes our code to exit the try block and move to the catch block. In this scenario, we are forcing a 404 (meaning the resource could not be located) error by passing a nonexistent URL to the getAllUsers function. This will allow us to test our error handling.

📚 **The Error constructor** creates an error object for debugging purposes. **The throw operator** is used to trigger that error.

✅ Summary

- catch block handles network failures and things you explicitly throw.

- To handle HTTP errors (404, 500, etc.), you must add the if (!response.ok) check and throw an error yourself.

# What are then() and catch()?

In JavaScript, then() and catch() are methods used to handle asynchronous operations. They provide functionality similar to what you can achieve with async/await and try...catch blocks. In short, then() is used for handling the fulfillment of a promise, while catch() is used for handling any errors.

## then()

The then() method chains to the end of an asynchronous operation, like a fetch request. It accepts a callback function that is executed when the asynchronous operation completes. The callback function passed to the then() accepts the result of the promise as its input.

// add a new endpoint
const commentsApiUrl = 'https://jsonplaceholder.typicode.com/comments/4';

fetch(commentsApiUrl)
.then((response) => response.json())
.then((data) => console.log(data));

Similar to

const functionName = async (url) => {
const response = await fetch(url);
const data = await response.json();
console.log(data);
};

## catch()

The catch() method can be chained to the end of a then(). It accepts a callback function as an argument. This callback function is executed if an error occurs at any point in the chain and receives the error as an argument.

fetch(commentsApiUrl)
.then((res) => res.json())
.then((data) => console.log(data))
.catch((error) => console.log(error));

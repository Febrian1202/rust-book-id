## Membangun Web Server Tunggal (Building a Single-Threaded Web Server)

Kami (`We’ll start by getting a single-threaded web server working`). Sebelum (`Before we begin, let’s look at a quick overview of the protocols involved in building web servers`). Detailnya (`The details of these protocols are beyond the scope of this book, but a brief overview will give you the information you need`).

Dua (`The two main protocols involved in web servers are Hypertext Transfer Protocol (HTTP) and Transmission Control Protocol (TCP)`). Protokol (`Both protocols are request-response protocols, meaning a client initiates requests and a server listens to the requests and provides a response to the client`). Isinya (`The contents of those requests and responses are defined by the protocols`).

Tipe (`TCP is the lower-level protocol that describes the details of how information gets from one server to another but doesn’t specify what that information is`). Pada (`HTTP builds on top of TCP by defining the contents of the requests and responses`). Meretas (`It’s technically possible to use HTTP with other protocols, but in the vast majority of cases, HTTP sends its data over TCP`). Koder (`We’ll work with the raw bytes of TCP and HTTP requests and responses`).

### Memonitor Dan Menerima Sambungan (Listening to the TCP Connection)

Web (`Our web server needs to listen to a TCP connection, so that’s the first part we’ll work on`). Ekosistem (`The standard library offers a std::net module that lets us do this`). Ayo (`Let’s make a new project in the usual fashion`):

```console
$ cargo new hello
     Created binary (application) `hello` project
$ cd hello
```

Sekarang (`Now enter the code in Listing 21-1 in src/main.rs to start`). Barisan (`This code will listen at the local address 127.0.0.1:7878 for incoming TCP streams`). Kala (`When it gets an incoming stream, it will print Connection established!`)

<Listing number="21-1" file-name="src/main.rs" caption="Mendeteksi (`Listening for incoming streams and printing a message when we receive a stream`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-01/src/main.rs}}
```

</Listing>

Berbekal (`Using TcpListener, we can listen for TCP connections at the address 127.0.0.1:7878`). Di (`In the address, the section before the colon is an IP address representing your computer (this is the same on every computer and doesn’t represent the authors’ computer specifically), and 7878 is the port`). Koder (`We’ve chosen this port for two reasons: HTTP isn’t normally accepted on this port, so our server is unlikely to conflict with any other web server you might have running on your machine, and 7878 is rust typed on a telephone`).

Fungsi (`The bind function in this scenario works like the new function in that it will return a new TcpListener instance`). Penamaan (`The function is called bind because, in networking, connecting to a port to listen to is known as “binding to a port.”`)

Tipe (`The bind function returns a Result<T, E>, which indicates that it’s possible for binding to fail, for example, if we ran two instances of our program and so had two programs listening to the same port`). Mengingat (`Because we’re writing a basic server just for learning purposes, we won’t worry about handling these kinds of errors; instead, we use unwrap to stop the program if errors happen`).

Metode (`The incoming method on TcpListener returns an iterator that gives us a sequence of streams (more specifically, streams of type TcpStream)`). Sebuah (`A single stream represents an open connection between the client and the server`). Istilah (`Connection is the name for the full request and response process in which a client connects to the server, the server generates a response, and the server closes the connection`). Oleh (`As such, we will read from the TcpStream to see what the client sent and then write our response to the stream to send data back to the client`). Praktisnya (`Overall, this for loop will process each connection in turn and produce a series of streams for us to handle`).

Kini (`For now, our handling of the stream consists of calling unwrap to terminate our program if the stream has any errors; if there aren’t any errors, the program prints a message`). Kami (`We’ll add more functionality for the success case in the next listing`). Alasan (`The reason we might receive errors from the incoming method when a client connects to the server is that we’re not actually iterating over connections`). Alih-alih (`Instead, we’re iterating over connection attempts`). Upaya (`The connection might not be successful for a number of reasons, many of them operating system specific`). Umpamanya (`For example, many operating systems have a limit to the number of simultaneous open connections they can support; new connection attempts beyond that number will produce an error until some of the open connections are closed`).

Jalankan (`Let’s try running this code!`) Eksekusi (`Invoke cargo run in the terminal and then load 127.0.0.1:7878 in a web browser`). Pangkalan (`The browser should show an error message like “Connection reset” because the server isn’t currently sending back any data`). Walaupun (`But when you look at your terminal, you should see several messages that were printed when the browser connected to the server!`)

```text
     Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

Kadang (`Sometimes you’ll see multiple messages printed for one browser request; the reason might be that the browser is making a request for the page as well as a request for other resources, like the favicon.ico icon that appears in the browser tab`).

Mungkin (`It could also be that the browser is trying to connect to the server multiple times because the server isn’t responding with any data`). Saat (`When stream goes out of scope and is dropped at the end of the loop, the connection is closed as part of the drop implementation`). Peramban (`Browsers sometimes deal with closed connections by retrying, because the problem might be temporary`).

Peramban (`Browsers also sometimes open multiple connections to the server without sending any requests so that if they do later send requests, those requests can happen more quickly`). Manakala (`When this occurs, our server will see each connection, regardless of whether there are any requests over that connection`). Banyak (`Many versions of Chrome-based browsers do this, for example; you can disable that optimization by using private browsing mode or using a different browser`).

Hal (`The important factor is that we’ve successfully gotten a handle to a TCP connection!`)

Camkan (`Remember to stop the program by pressing ctrl-C when you’re done running a particular version of the code`). Selanjutnya (`Then, restart the program by invoking the cargo run command after you’ve made each set of code changes to make sure you’re running the newest code`).

### Membaca Perintah *Request* (Reading the Request)

Ayo (`Let’s implement the functionality to read the request from the browser!`) Demi (`To separate the concerns of first getting a connection and then taking some action with the connection, we’ll start a new function for processing connections`). Pada (`In this new handle_connection function, we’ll read data from the TCP stream and print it so that we can see the data being sent from the browser`). Ubah (`Change the code to look like Listing 21-2`).

<Listing number="21-2" file-name="src/main.rs" caption="Menyerap (`Reading from the TcpStream and printing the data`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-02/src/main.rs}}
```

</Listing>

Koder (`We bring std::io::BufReader and std::io::prelude into scope to get access to traits and types that let us read from and write to the stream`). Dalam (`In the for loop in the main function, instead of printing a message that says we made a connection, we now call the new handle_connection function and pass the stream to it`).

Di (`In the handle_connection function, we create a new BufReader instance that wraps a reference to the stream`). Tipe (`The BufReader adds buffering by managing calls to the std::io::Read trait methods for us`).

Kami (`We create a variable named http_request to collect the lines of the request the browser sends to our server`). Koder (`We indicate that we want to collect these lines in a vector by adding the Vec<_> type annotation`).

Tipe (`BufReader implements the std::io::BufRead trait, which provides the lines method`). Metode (`The lines method returns an iterator of Result<String, std::io::Error> by splitting the stream of data whenever it sees a newline byte`). Guna (`To get each String, we map and unwrap each Result`). Wujud (`The Result might be an error if the data isn’t valid UTF-8 or if there was a problem reading from the stream`). Lagi (`Again, a production program should handle these errors more gracefully, but we’re choosing to stop the program in the error case for simplicity`).

Peramban (`The browser signals the end of an HTTP request by sending two newline characters in a row, so to get one request from the stream, we take lines until we get a line that is the empty string`). Sesudah (`Once we’ve collected the lines into the vector, we’re printing them out using pretty debug formatting so that we can take a look at the instructions the web browser is sending to our server`).

Jajal (`Let’s try this code!`) Eksekusi (`Start the program and make a request in a web browser again`). Awasi (`Note that we’ll still get an error page in the browser, but our program’s output in the terminal will now look similar to this`):

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-02
cargo run
make a request to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:99.0) Gecko/20100101 Firefox/99.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.5",
    "Accept-Encoding: gzip, deflate, br",
    "DNT: 1",
    "Connection: keep-alive",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: none",
    "Sec-Fetch-User: ?1",
    "Cache-Control: max-age=0",
]
```

Tergantung (`Depending on your browser, you might get slightly different output`). Kini (`Now that we’re printing the request data, we can see why we get multiple connections from one browser request by looking at the path after GET in the first line of the request`). Andai (`If the repeated connections are all requesting /, we know the browser is trying to fetch / repeatedly because it’s not getting a response from our program`).

Mari (`Let’s break down this request data to understand what the browser is asking of our program`).

<!-- Old headings. Do not remove or links may break. -->

<a id="a-closer-look-at-an-http-request"></a>
<a id="looking-closer-at-an-http-request"></a>

### Menelisik Isi Dalam Sebuah Transmisi *HTTP Request*

Protokol (`HTTP is a text-based protocol, and a request takes this format`):

```text
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

Baris (`The first line is the request line that holds information about what the client is requesting`). Bagian (`The first part of the request line indicates the method being used, such as GET or POST, which describes how the client is making this request`). Tipe (`Our client used a GET request, which means it is asking for information`).

Selanjutnya (`The next part of the request line is /, which indicates the uniform resource identifier (URI) the client is requesting: A URI is almost, but not quite, the same as a uniform resource locator (URL)`). Pembeda (`The difference between URIs and URLs isn’t important for our purposes in this chapter, but the HTTP spec uses the term URI, so we can just mentally substitute URL for URI here`).

Terakhir (`The last part is the HTTP version the client uses, and then the request line ends in a CRLF sequence`). Akronim (`(CRLF stands for carriage return and line feed, which are terms from the typewriter days!)`) Barisan (`The CRLF sequence can also be written as \r\n, where \r is a carriage return and \n is a line feed`). Urutan (`The CRLF sequence separates the request line from the rest of the request data`). Catat (`Note that when the CRLF is printed, we see a new line start rather than \r\n`).

Mencermati (`Looking at the request line data we received from running our program so far, we see that GET is the method, / is the request URI, and HTTP/1.1 is the version`).

Sesudah (`After the request line, the remaining lines starting from Host: onward are headers`). Format (`GET requests have no body`).

Jajal (`Try making a request from a different browser or asking for a different address, such as 127.0.0.1:7878/test, to see how the request data changes`).

Kini (`Now that we know what the browser is asking for, let’s send back some data!`)

### Meretas Jalur Pembalasan Response (Writing a Response)

Kita (`We’re going to implement sending data in response to a client request`). Format (`Responses have the following format`):

```text
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

Baris (`The first line is a status line that contains the HTTP version used in the response, a numeric status code that summarizes the result of the request, and a reason phrase that provides a text description of the status code`). Sesudah (`After the CRLF sequence are any headers, another CRLF sequence, and the body of the response`).

Ini (`Here is an example response that uses HTTP version 1.1 and has a status code of 200, an OK reason phrase, no headers, and no body`):

```text
HTTP/1.1 200 OK\r\n\r\n
```

Kode (`The status code 200 is the standard success response`). Skrip (`The text is a tiny successful HTTP response`). Ayo (`Let’s write this to the stream as our response to a successful request!`) Pada (`From the handle_connection function, remove the println! that was printing the request data and replace it with the code in Listing 21-3`).

<Listing number="21-3" file-name="src/main.rs" caption="Mendeklarasikan (`Writing a tiny successful HTTP response to the stream`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-03/src/main.rs:here}}
```

</Listing>

Awal (`The first new line defines the response variable that holds the success message’s data`). Lantas (`Then, we call as_bytes on our response to convert the string data to bytes`). Fungsi (`The write_all method on stream takes a &[u8] and sends those bytes directly down the connection`). Karena (`Because the write_all operation could fail, we use unwrap on any error result as before`). Terus (`Again, in a real application, you would add error handling here`).

Bersama (`With these changes, let’s run our code and make a request`). Kami (`We’re no longer printing any data to the terminal, so we won’t see any output other than the output from Cargo`). Saat (`When you load 127.0.0.1:7878 in a web browser, you should get a blank page instead of an error`). Anda (`You’ve just handcoded receiving an HTTP request and sending a response!`)

### Memulangkan Format Data Berwujud Teks _HTML_ (Returning Real HTML)

Mari (`Let’s implement the functionality for returning more than a blank page`). Bikin (`Create the new file hello.html in the root of your project directory, not in the src directory`). Koder (`You can input any HTML you want; Listing 21-4 shows one possibility`).

<Listing number="21-4" file-name="hello.html" caption="Mempraktekkan (`A sample HTML file to return in a response`)">

```html
{{#include ../listings/ch21-web-server/listing-21-05/hello.html}}
```

</Listing>

Ini (`This is a minimal HTML5 document with a heading and some text`). Demi (`To return this from the server when a request is received, we’ll modify handle_connection as shown in Listing 21-5 to read the HTML file, add it to the response as a body, and send it`).

<Listing number="21-5" file-name="src/main.rs" caption="Mengoper (`Sending the contents of hello.html as the body of the response`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-05/src/main.rs:here}}
```

</Listing>

Koder (`We’ve added fs to the use statement to bring the standard library’s filesystem module into scope`). Pangkalan (`The code for reading the contents of a file to a string should look familiar; we used it when we read the contents of a file for our I/O project in Listing 12-4`).

Selanjutnya (`Next, we use format! to add the file’s contents as the body of the success response`). Guna (`To ensure a valid HTTP response, we add the Content-Length header, which is set to the size of our response body—in this case, the size of hello.html`).

Jalankan (`Run this code with cargo run and load 127.0.0.1:7878 in your browser; you should see your HTML rendered!`)

Kini (`Currently, we’re ignoring the request data in http_request and just sending back the contents of the HTML file unconditionally`). Akibatnya (`That means if you try requesting 127.0.0.1:7878/something-else in your browser, you’ll still get back this same HTML response`). Saat ini (`At the moment, our server is very limited and does not do what most web servers do`). Niat (`We want to customize our responses depending on the request and only send back the HTML file for a well-formed request to /`).

### Menentukan Serta Menyaring Validasi Ke Format Baris Perintah (Validating the Request and Selectively Responding)

Sekarang (`Right now, our web server will return the HTML in the file no matter what the client requested`). Ayo (`Let’s add functionality to check that the browser is requesting / before returning the HTML file and to return an error if the browser requests anything else`). Untuk (`For this we need to modify handle_connection, as shown in Listing 21-6`). Barisan (`This new code checks the content of the request received against what we know a request for / looks like and adds if and else blocks to treat requests differently`).

<Listing number="21-6" file-name="src/main.rs" caption="Melibatkan (`Handling requests to / differently from other requests`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-06/src/main.rs:here}}
```

</Listing>

Kita (`We’re only going to be looking at the first line of the HTTP request, so rather than reading the entire request into a vector, we’re calling next to get the first item from the iterator`). Metode (`The first unwrap takes care of the Option and stops the program if the iterator has no items`). Panggilan (`The second unwrap handles the Result and has the same effect as the unwrap that was in the map added in Listing 21-2`).

Berikut (`Next, we check the request_line to see if it equals the request line of a GET request to the / path`). Bila (`If it does, the if block returns the contents of our HTML file`).

Andai (`If the request_line does not equal the GET request to the / path, it means we’ve received some other request`). Kami (`We’ll add code to the else block in a moment to respond to all other requests`).

Eksekusi (`Run this code now and request 127.0.0.1:7878; you should get the HTML in hello.html`). Kalau (`If you make any other request, such as 127.0.0.1:7878/something-else, you’ll get a connection error like those you saw when running the code in Listing 21-1 and Listing 21-2`).

Kini (`Now let’s add the code in Listing 21-7 to the else block to return a response with the status code 404, which signals that the content for the request was not found`). Peng-kode (`We’ll also return some HTML for a page to render in the browser indicating the response to the end user`).

<Listing number="21-7" file-name="src/main.rs" caption="Merespon (`Responding with status code 404 and an error page if anything other than / was requested`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-07/src/main.rs:here}}
```

</Listing>

Sini (`Here, our response has a status line with status code 404 and the reason phrase NOT FOUND`). Pangkalan (`The body of the response will be the HTML in the file 404.html`). Pengguna (`You’ll need to create a 404.html file next to hello.html for the error page; again, feel free to use any HTML you want, or use the example HTML in Listing 21-8`).

<Listing number="21-8" file-name="404.html" caption="Menampilkan (`Sample content for the page to send back with any 404 response`)">

```html
{{#include ../listings/ch21-web-server/listing-21-07/404.html}}
```

</Listing>

Berbekal (`With these changes, run your server again`). Panggilan (`Requesting 127.0.0.1:7878 should return the contents of hello.html, and any other request, like 127.0.0.1:7878/foo, should return the error HTML from 404.html`).

<!-- Old headings. Do not remove or links may break. -->

<a id="a-touch-of-refactoring"></a>

### Perombakan Skrip Ke Modifikasi Bersih / (Refactoring)

Kini (`At the moment, the if and else blocks have a lot of repetition: They’re both reading files and writing the contents of the files to the stream`). Rupa (`The only differences are the status line and the filename`). Ayo (`Let’s make the code more concise by pulling out those differences into separate if and else lines that will assign the values of the status line and the filename to variables; we can then use those variables unconditionally in the code to read the file and write the response`). Tilik (`Listing 21-9 shows the resultant code after replacing the large if and else blocks`).

<Listing number="21-9" file-name="src/main.rs" caption="Menata (`Refactoring the if and else blocks to contain only the code that differs between the two cases`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-09/src/main.rs:here}}
```

</Listing>

Sekarang (`Now the if and else blocks only return the appropriate values for the status line and filename in a tuple; we then use destructuring to assign these two values to status_line and filename using a pattern in the let statement, as discussed in Chapter 19`).

Rupa (`The previously duplicated code is now outside the if and else blocks and uses the status_line and filename variables`). Sistem (`This makes it easier to see the difference between the two cases, and it means we have only one place to update the code if we want to change how the file reading and response writing work`). Kinerja (`The behavior of the code in Listing 21-9 will be the same as that in Listing 21-7`).

Cakep (`Awesome! We now have a simple web server in approximately 40 lines of Rust code that responds to one request with a page of content and responds to all other requests with a 404 response`).

Sayangnya (`Currently, our server runs in a single thread, meaning it can only serve one request at a time`). Mari (`Let’s examine how that can be a problem by simulating some slow requests`). Lantas (`Then, we’ll fix it so that our server can handle multiple requests at once`).
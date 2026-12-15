# Tasks1
URL: https://gmrit.edu.in/du/
method: GET
Status code: 200 OK
content-type: text/html; charset=UTF-8
server: Apache
cache-control: max-age=0
# Task 1.2: Use curl
(a) What does `-I` do?**
  It sends an HTTP `HEAD` request to fetch and display only the response headers without downloading the webpage body.
(b) Which status code did you receive and what does it mean?**
  `200 OK` (`HTTP/1.1 200 OK`) — It means the request succeeded and the server processed and returned the data properly.
(c) Name two request headers and two response headers you saw:**
**Request Headers:** `Host: httpbin.org`, `User-Agent: curl/8.23.0` (also `Content-Type: application/x-www-form-urlencoded`, `Content-Length: 8`)
**Response Headers:** `content-type: application/json`, `content-length: 365` (also `date`, `access-control-allow-origin: *`)

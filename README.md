# High-level summary
server.c is a tiny HTTP file server. It:
- creates a TCP IPv4 listening socket on port 8080,
- accepts connections in a loop,
- on each connection sends a fixed HTTP 200 header (`send_ok_header`) and then streams index.html (`send_file`),
- closes the connection and repeats.

## Top-level symbols / includes (where things come from)
The source includes:
- `#include <arpa/inet.h>` — networking helpers (e.g. `htons`, `inet_pton`).
- `#include <stdio.h>` — std I/O: `printf`, `perror`, `fopen`, `fread`, `fclose`, `FILE`.
- `#include <stdlib.h>` — `exit`, `EXIT_*` macros, memory functions (`malloc`/`free` if used).
- `#include <string.h>` — `strlen`, `memcpy`, `memcmp`, etc.
- `#include <unistd.h>` — POSIX: `close`, `read`, `write`, `usleep`.

Note: socket APIs are usually declared in `<sys/socket.h>` and `struct sockaddr_in` / `INADDR_ANY` are in `<netinet/in.h>`. On many systems `<arpa/inet.h>` includes the necessary networking headers, but the canonical headers are:
- `<sys/socket.h>`: `socket`, `setsockopt`, `bind`, `listen`, `accept`, `send`, `socklen_t`, `AF_INET`, `SOCK_STREAM`.
- `<netinet/in.h>`: `struct sockaddr_in`, `INADDR_ANY`.
- `<arpa/inet.h>`: `htons`, `ntohs`, `inet_pton`, `inet_ntop`.

Below I list the important functions/objects used and their usual header:

- socket(...) — declared in `<sys/socket.h>`
- setsockopt(...) — `<sys/socket.h>`
- bind(...) — `<sys/socket.h>`
- listen(...) — `<sys/socket.h>`
- accept(...) — `<sys/socket.h>`
- send(...) — `<sys/socket.h>`
- close(...) — `<unistd.h>`
- struct sockaddr_in, INADDR_ANY — `<netinet/in.h>`
- AF_INET, SOCK_STREAM — `<sys/socket.h>`
- htons(...) — `<arpa/inet.h>` (also sometimes in `<netinet/in.h>`)
- printf(...), perror(...), fopen(...), fread(...), fclose(...), FILE, NULL — `<stdio.h>`
- strlen(...) — `<string.h>`
- exit(...) — `<stdlib.h>`

## Detailed walkthrough (code flow)

1. Macros
   - `#define PORT 8080` — port number to listen on.
   - `#define BUFFER_SIZE 1024` — read buffer size used when streaming files.

2. send_ok_header(int client)
   - Builds a constant C string:
     ```
     "HTTP/1.1 200 OK\r\n"
     "Content-Type: text/html\r\n"
     "\r\n"
     ```
     This is an HTTP response start-line + header block (no Content-Length).
   - Calls `send(client, hdr, strlen(hdr), 0);`
     - `send()` is the BSD socket call — it writes bytes to the connected socket descriptor `client`.
     - `strlen(hdr)` computes the number of bytes to send (declared in `<string.h>`).
     - The code ignores the return value of `send` (which is `ssize_t` and indicates how many bytes were sent or -1 on error).

3. send_file(int client, const char *path)
   - `FILE *f = fopen(path, "r");` — open file for reading (`fopen` from `<stdio.h>`).
   - `if (!f) { perror("open html"); return; }`
     - If `fopen` failed, `perror` prints e.g. `open html: No such file or directory` to stderr and the function returns (no HTTP error sent to client).
   - `char buf[BUFFER_SIZE]; size_t n;`
   - `while ((n = fread(buf, 1, sizeof buf, f)) > 0) { send(client, buf, n, 0); }`
     - `fread` reads up to `sizeof buf` bytes into `buf` and returns number of bytes read.
     - Each chunk is passed to `send`. Important details:
       - `send` may send fewer bytes than requested; the code does not loop to guarantee full write.
       - `send` can return -1 on error; code ignores this.
   - `fclose(f);` closes the FILE.

4. main()
   - `int server_fd = socket(AF_INET, SOCK_STREAM, 0);`
     - Creates an IPv4 TCP socket. `AF_INET`/`SOCK_STREAM` from socket headers.
   - `if (server_fd < 0) { perror("socket"); exit(1); }`
     - Basic error check, `perror` prints with `errno`.
   - `int opt = 1; setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));`
     - Enables `SO_REUSEADDR` so the socket can be rebound quickly after program restart. `setsockopt` is in `<sys/socket.h>`.
     - Code ignores return error from `setsockopt`.
   - Build `struct sockaddr_in addr = {0};` and fill fields:
     - `addr.sin_family = AF_INET;` (IPv4)
     - `addr.sin_addr.s_addr = INADDR_ANY;` (listen on all local interfaces)
     - `addr.sin_port = htons(PORT);` (convert host byte order to network byte order)
   - `bind(server_fd, (struct sockaddr *)&addr, sizeof(addr))` — bind the socket to the port/address.
   - `listen(server_fd, 5)` — put socket into listening mode, backlog 5.
   - Print `Listening on port ...`
   - Accept loop:
     - `int client = accept(server_fd, (struct sockaddr *)&cli, &len);`
       - Blocks until an incoming connection arrives; returns a new connected socket `client`.
       - `accept` returns `-1` on error; code prints `perror` and continues.
     - On success:
       - `printf("Client connected\n");`
       - `send_ok_header(client);` — send the 200 header (no Content-Length).
       - `send_file(client, "index.html");` — stream index.html contents.
       - `printf("Client disconnected\n");`
       - `close(client);` — close the connected socket descriptor.

## Important behavior and correctness notes
- The server does not parse the client's HTTP request; it always responds immediately with 200 + contents of index.html. This works for very simple GET clients but violates many HTTP semantics (no request read, no Connection/Content-Length handling, no method checks).
- No Content-Length or Transfer-Encoding header is sent. That means clients expect either the server to close the connection to signal EOF (this code does close the connection after sending) or the client may hang waiting if not handled correctly.
- Partial writes: `send` can return less than `n` bytes. The code assumes `send` sends all bytes; production code should loop until all bytes are written or an error occurs.
- Error handling is sparse: many return values are ignored (`setsockopt`, `send`, `fread` return conditions besides zero).
- Concurrent clients: the server handles one connection at a time, serially. For multiple concurrent clients, you need fork/threads or non-blocking IO + `select`/`poll`/`epoll`.
- Security: path is fixed; but if extended to serve arbitrary paths, you must validate paths (avoid directory traversal).
- Resource cleanup: if the program gets a signal, sockets may remain open; consider signal handlers or shutdown logic.

## Quick improvement suggestions (practical)
- On `fopen` failure, send an HTTP error response (e.g., 404 or 500) rather than silently returning:
  ```
  if (!f) {
      perror("open html");
      const char *notfound = "HTTP/1.1 404 Not Found\r\nContent-Length: 0\r\n\r\n";
      send(client, notfound, strlen(notfound), 0);
      return;
  }
  ```
- Check `send` return values and loop until all bytes are transmitted.
- Read and parse the request line minimally (e.g., read up to first `\r\n`) to decide whether to serve the file or respond with 405/400.
- Add `Content-Length` header by fstat-ing the file first and include it in the header.
- Use proper headers/includes: add `#include <sys/socket.h>` and `#include <netinet/in.h>` for clarity and portability.

## Short example: where that specific line you asked about fits
`if (!f) { perror("open html"); return; }`
- Meaning: `fopen(path, "r")` returned `NULL` (failed); call `perror()` (from `<stdio.h>`) which prints the reason from `errno`, then `return;` from the `void` function — the client gets no body or error code beyond whatever header was already sent.
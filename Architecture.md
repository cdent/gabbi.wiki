gabbi's purpose is to turn textual descriptions of HTTP request/response cycles into executable tests, thus verifying the behavior of HTTP server applications.

gabbi can be invoked either via a programmatic Python API [what's the entry point?] or as a command-line (CLI) application (`gabbi-run`). When using the Python API, in addition to targeting any HTTP server over the network, the network connection can be short-circuited by using [wsgi-intercept](https://github.com/cdent/wsgi-intercept) [why bother?].

Upon invocation, one or more[TBC; CLI?] [YAML files](http://gabbi.readthedocs.org/en/latest/format.html) are parsed and turned into a test suite containing a sequence of tests:

       +-----------+                              Legend:
       | YAML file |
       +-----------+                              +--------+
             |                                    | entity |
             |                                    +--------+
             v
         /-------\                                /-----------\
         | parse |                                | operation |
         \-------/                                \-----------/
             |
             |
             v
     +---------------+
     | * fixtures    |- - - - - - - - - - - - - - - +
     | * defaults    |                              :
     | * test dicts¹ |                              :
     +---------------+                              :
             |                                      :
             |                                      :
             v                                      v
    /-----------------\                      +--------------+
    | merge defaults² |                      | `GabbiSuite` |
    \-----------------/                      +--------------+
             |                                      ^
             |                                      |
             v                                      |
      +-------------+     /----------\     +------------------+
      | test dicts¹ |---->| validate |---->| `HTTPTestCase`s¹ |
      +-------------+     \----------/     +------------------+

¹ ordered sequence

² includes both gabbi and per-suite defaults

[!] validation includes response handlers - replacers too?

[!] @cdent: "HttpTestCase operates as a metaclass …"

[?] what's the purpose of fixtures here; essentially just setup and teardown functions sharing state?

----

… test execution: make request, check response - includes invoking response handlers and replacers …

----

[?] "gabbi": capitalize at the beginning of a sentence?

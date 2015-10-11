Gabbi's purpose is to turn textual descriptions of HTTP request/response cycles into executable tests, thus verifying the behavior of HTTP server applications.

Gabbi can be invoked either via a programmatic Python API [what's the entry point?] or as a command-line (CLI) application (`gabbi-run`). When using the Python API, in addition to targeting any HTTP server over the network, the network connection can be short-circuited by using [wsgi-intercept](https://github.com/cdent/wsgi-intercept) [why bother?].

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

_In an email to @FND @cdent followed up with the following but now he's worried it will get lost so pasting it here for safe keeping._

As we talked yesterday one of the main difference between the way `gabbi-run` runs tests and the way driver:build_tests does is that the latter allows for test discovery and selection.

In both runners the HTTPTestCases and suites are generated as we described earlier: yaml file -> case -> suite.

In the unittest world both a case and a suite have the same interface to make them "run" (perform the test or tests within). This is effectively what allows a suite to contain other suites and a suite to contain cases and cases to contain tests[1]. That interface is usually run(). In old school unittests if you run a suite, it does run() on its contents. This is effectively what happens under the covers of gabbi-run: the suite is created and given to ConciseTestRunner to run.

When using build_tests a different process happens after creation.  build_tests creates a suite and then returns it to whatever calls it.  In all extant uses the caller is an implementation of the load tests protocol[2]. The test harness/runner then chooses how it will actually run() the tests. This can vary quite a bit based on the runner involved. For example testr will call build_tests multiple times. It:

* creates lists of tests by running load_tests in each module that has it (two in the case of gabbi), each of these will call build_tests
* splits those lists according to concurrency plans[3]
* calls load_tests again (once for each cpu normally) to match the lists against the available tests and run those selected

Ideally the cost of instantiating an HTTPTestCase is low and the effort is in its run()ing. This is part of what drives the structure of fixtures and the need for lots of data to live on the HTTPTestCase: we want any single instantiated test case to know how to establish its required context so that the independent calling described above will work.

Whatever the runner is, it will a results class in which the runner will accumulate the results. You can see this in gabbi.reporter.

I hope this gives you a bit more to chew on and generates more questions.

[1] It's probably important to keep in mind that a unittest TestCase is a class that can contain multiple test methods (each of which can have multiple assertions). These are aggregated in a sequence on the TestCase. In gabbi the HTTPTestCase has only one test method because it was easier to manage the state of the http request (including things like `prior` with an instance rather than a method).

[2] https://docs.python.org/2/library/unittest.html#load-tests-protocol

[3] If you look in .testr.conf in the gabbi repo you'll see `group_regex`. This makes sure that tests from the same file will end up on the same processor, this helps remove duplication of individual tests runs. If two tests named in the same file are split to two different processes then all the tests prior to the individual test will be run in that process causing duplicated results across the two processes.

Within the same process it is possible for testr (or any other runner) to ask for tests out of order (testr, for example, randomizes the order of test cases). To preserve ordering and protect against duplication an HTTPTestCase has two tools at its disposal:

* if the current test has already run it will not run (gabbi.case~127)
* if it has not run it will check to see if its prior has run and run it if not (gabbi.case~133)

So while it is possible for the tests to be asked to run weirdly, they will not. Getting this part right revealed a lot about testrunners.


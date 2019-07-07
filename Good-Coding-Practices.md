
GENERAL PRINCIPLES
------------------------

These are things to take to heart.  If you aren’t thinking, acting, and implementing based on these you WILL have issues.  It will then lead to pulling your hair out (which I’ve already done), fussing, maybe screaming, being temperamental, getting bored, getting frustrated, and generally pushing one self to BURN OUT!  Nobody wants that!  So read up on these Wikipedia articles (yeah, these are concrete unlike the not so useful parts of Wikipedia, so I don’t wanna hear any lip about it)

* http://en.wikipedia.org/wiki/KISS_principle
* http://en.wikipedia.org/wiki/Don%27t_repeat_yourself
* http://en.wikipedia.org/wiki/Separation_of_concerns
* http://en.wikipedia.org/wiki/You_Ain%27t_Gonna_Need_It
* http://en.wikipedia.org/wiki/Anti-pattern#Software_design

TO BE READ:

Detecting code smells - http://blog.codinghorror.com/code-smells/
How To Write Unmaintainable Code - https://www.doc.ic.ac.uk/~susan/475/unmain.html


A good API must be designed to be used from **FRAMEWORK, TESTS, and SCRIPTS**. Being able to use advanced server features from a command-line or a quick script, in production, is a must-have.
It means that classes and function must avoid side effects, take a minimal set of (as basic as possible) arguments, and offer "dependency injection", whenever possible.
It also means that some intermediate ("wrapper") functions may be created only for the purpose of simplifying command-line usage.


**The Zen of Python**

> Beautiful is better than ugly.
> Explicit is better than implicit.
> Simple is better than complex.
> Complex is better than complicated.
> Flat is better than nested.
> Sparse is better than dense.
> Readability counts.
> Special cases aren't special enough to break the rules.
> Although practicality beats purity.
> Errors should never pass silently.
> Unless explicitly silenced.
> In the face of ambiguity, refuse the temptation to guess.
> There should be one-- and preferably only one --obvious way to do it.
> Although that way may not be obvious at first unless you're Dutch.
> Now is better than never.
> Although never is often better than *right* now.
> If the implementation is hard to explain, it's a bad idea.
> If the implementation is easy to explain, it may be a good idea.
> Namespaces are one honking great idea -- let's do more of those!




PYTHON REMARKS
----------------

A good summary to start : http://sametmax.com/message-de-service-aux-debutants-en-python/

Separate decisional ("business") algorithms from actual provisioning operations, and test them specifically

Follow http://www.python.org/dev/peps/pep-0008/ (ex. comments stuck to code like "my_var = 3#this is a comment" are ugly)

Be consistent, in your naming, with surrounding code

Put some lines (or even explanatory comments) between meaningful chunks of code, especially in long tests

Docstrings and comments must be kept up-to-date, and inform about any non-obvious design choice or functional corner-cases (make them appear in RED or other visible color)

Use assertions to help maintainers determine which values are nullable or not, and which types the "unusual variables" may have (=> the implicit "contract" of the method)

Also use assertions to securize hard-to-test invariants and behaviours

Mockups must be thoroughly tested, and the same tests must pass against REAL partner staging servers.

Use NATURAL types and exceptions inside the framwork, no "0" strings, nor meaningless integers instead of ENUMs.

NEVER `try...except: pass`

NEVER `raise MyException()` without an explicit error message

Use MEANINGFUL names for methods and variables (http://www.wordreference.com/), and respect their meaning

Webservice clients and servers (soap, rpc...) libraries are meant to CONVERT broken external objects into natural, simple, handy python objects which expose all necessary information directly (preferably with PEP8 naming rules)

Design functions so that they are easy to call from CODE, TESTS, and from SHELL too

Python is not C : except in some "shortcut" getters, errors must propagate via Exceptions, not C-style error codes or "None" values.

Py.test syntax is consensually more concise and elegant than its Junit-like counterpart, and this tool is future-proof ; except for "history-related code consistency" considerations, why not benefit from it?



Meaningful naming
----------------------

Function and variable names are of the utmost importance, they can easily make the difference between clear and unreadable code.

Not only these names must be coherent with the surrounding code (or, by default, with the language's guideline, i.e python_case or camelCase), but they must respect some implicit contracts regarding their behaviour, especially inputs/outputs.

Some advice: http://www.makinggoodsoftware.com/2009/05/04/71-tips-for-naming-variables/

* VARIABLE NAMES *

Variables like is<smth> or has<smth> should be booleans, and unless well documented so, shouldn't be None.

In rare cases, it's useful to specify the type of variable at the end of the name (eg. user_properties_list), needless to see that this type should then be a real parent class of the variable.

* CALLABLE NAMES *

<pre>

- is<smth>() or has<smth>() : readonly boolean getters
  - must return booleans (or very rarely, ternary values True/False/None, if properly documented)
  - shouldn't raise functional exceptions
  - should be idempotent, and side-effects free
- get<smth>() : standard getter
  - must return the value asked for, whatever its type
  - should raise exceptions if value can't be gotten
  - should be idempotent
  - side effects should be limited to fetching/computation operations, and caching of values
  - in rare case, may return "None" if value can't be gotten, instead of raising exception (but then the name of the function had better reflect it, eg. get_user_or_none())
- set<smth>() or delete<smth>(): standard setter/deleter
  - will most of the time have no return value
  - might raise exceptions
  - will often be idempotent (unless specific workflows are enforced)
  - may lead to lots of side effects
- ensure<smth>() : execute task if needed, to reach normalized state
  - should most of the time have no return value
  - will raise functional exceptions if the task can't be done
  - should modify the system, but then be idempotent, 
- check<smth>() or validate<smth>() : check values and alert if failure
  - might return coerced values, if properly documented so 
  - should raise proper exceptions if state is not as expected
  - rarely, such APIs notify wrong values just by return false (but it's an error-prone behaviour)
  - should be idempotent, and mostly side-effects free
- <action><smth>() : standard action (eg. restart_server())
  - might return values
  - should raise proper exceptions if action couldn't be performed
  - will probably have lots of side effets, and be non-idempotent

</pre>

For FILENAMES : there are no universal guidelines, but capitals should be avoided (problems with case-insensitive OS like windows, especially with Git). 
And most importantly, STAY CONSISTENT with the naming of surrounding files, be it jquery.myplugin.js, jquery-myplugin.js or jquery_myplugin.js.

Nomenclature : éviter d'utiliser, pour les concepts importants de l'application, des identifiants qui sont invalides dans un des langages utilisés ; donc préférer les underscores aux tirets pour les IDs qui devront être accessibles de javascript, et fuir les mots réservés comme "class", "switch","boolean".


Good testing
-----------------

- TESTS ARE CODE ; so all the usual best practices (DRY, readability, meaningful names and comments...) apply. Tests should be architectured with about the same level of engineering as the APIs that they target, by using class hierarchies, decorators, and frameworks/runners like pytest
- utilities and algorithms must be thoroughly tested, since they are the "bricks" on which higher level "orchestration" functions are built
- don't skip the testing of low level, technical errors, like network timeouts ; they can be faked by mockups and monkey-patching, and they WILL happen in prod
- end-to-end tests are also very important, even if we then only seek to test "nominal cases" and "some error cases" ; do not believe that if all small utilities work, end-to-end will naturally work
- it's normal to have some redundancy in the testing of some utilities, when testing different levels of an API ; thus, breaking end utilities might break BOTH their dedicated unit-tests, and higher-level tests
- the end-to-end of traditional webpages (not webservices) might be very hard to test, especially if it includes javascript or canvas. Selenium tests and the like can help, but it's reasonable to skip some testing here, as long as problems are easily visible when using the website, and as the code concerned is only specific to this page (thus a simple non-regression check after evolutions should suffice)
- code (or, better, branch) coverage is important, but not sufficient to determine if an API is tested enough ; white-box testing (checking the internals of your functions) is helpful for that ; a code-coverage below 100% (but above 90%) might be OK, as long as only "corner-case error logging/handling" is concerned 
- tests must have a balanced level of precision. They mustn't all break every time a minor modification is made (so use coherence tests, which compare the output of different API methods). But on the other end it's valuable to have a FEW very strict checks on each function, so that even retrocompatible changes (like adding a fied to a dict) force you to check and update your tests
- randomizing your inputs is a handy way of increasing the robustness of your API. Just ensure that random values are well stored in intermediate variables, so that on failure the test reporter will give you enough info to investigate. Having a non-reproduceable, or difficult-to-investigate, test failure, can be quite irritating
- beware of useless tests, like those looping on an empty container ; it's useful to "test your tests", by randomly modifying your API, and checking that it makes your tests fail (some even use automated "fuzzers", but it might be overkill) ; and the "code coverage" of your test files should, naturally, be around 100%
- beware of BUZZ concepts like test-driven-development (TDD) or behaviour-driven-development (BDD) ; fighting with the implementation of an API, until its architecture is robust, loose-coupled, and upgradeable, is the PRIMARY concern ; tests can very well be done later, using standard tools like pytest, and the advice above about "testing your tests"


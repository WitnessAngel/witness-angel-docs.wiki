
# GENERAL PRINCIPLES


These are things to take to heart.  If you aren’t thinking, acting, and implementing based on these you WILL have issues.

* http://en.wikipedia.org/wiki/KISS_principle
* http://en.wikipedia.org/wiki/Don%27t_repeat_yourself
* http://en.wikipedia.org/wiki/Separation_of_concerns
* http://en.wikipedia.org/wiki/You_Ain%27t_Gonna_Need_It
* http://en.wikipedia.org/wiki/Anti-pattern#Software_design

Detecting code smells - http://blog.codinghorror.com/code-smells/

How To Write Unmaintainable Code - https://www.doc.ic.ac.uk/~susan/475/unmain.html


A good API must be designed to be used from **FRAMEWORK, TESTS, and SCRIPTS (or shell)**.
One should be able to use advanced server features from a command-line or a quick script, in production.
It means that classes and function must avoid side effects, take a minimal set of (as basic as possible) arguments, and offer "dependency injection" (e.g. class objects provided as arguments) whenever possible.
It also means that some intermediate ("wrapper") functions may be created only for the purpose of simplifying command-line usage.


# Python Advice

## The Zen of Python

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



## Miscellaneous remarks

A good summary to start (FR only) : http://sametmax.com/message-de-service-aux-debutants-en-python/

Separate decisional ("business") algorithms from actual data-modifying operations, to test them specifically

Follow http://www.python.org/dev/peps/pep-0008/, but most importantly use "Black" code formatter

Be consistent, in your naming conventions, with surrounding code

Put some lines (or even explanatory comments) between meaningful chunks of code, especially in long tests

Docstrings and comments must be kept up-to-date, and inform about any non-obvious design choice or functional corner-cases (make them appear in RED or other visible color in your IDE)

Use assertions in code to help maintainers determine which values are nullable or not, and which types the "unusual variables" may have (=> the implicit "contract" of the method); or use function annotations

Also use assertions in code to securize hard-to-test invariants and behaviours

Mockups must be thoroughly tested, and the same tests must pass against REAL third-party servers.

Use NATURAL types and exceptions inside the framwork, no "0" strings, nor meaningless integers instead of ENUMs.

NEVER `try...except: pass`

NEVER `raise MyException()` without an explicit error message

Use MEANINGFUL names for methods and variables (http://www.wordreference.com/), and respect their meaning

Webservice clients and servers (soap, rpc...) libraries are meant to CONVERT broken external objects into natural, simple, handy python objects which expose all necessary information directly (preferably with PEP8 naming rules)

Python is not C : unless for some "shortcut" getters, errors must propagate via Exceptions, not C-style error codes or "None" values.

Pytest syntax is consensually more concise and elegant than its Junit-like counterpart, and this tool is future-proof ; except for "history-related code consistency" considerations, it should be used instead of stdlib unittest



## Meaningful naming

Function and variable names are of the utmost importance, they can easily make the difference between clear and unreadable code.

Not only these names must be coherent with the surrounding code (or, by default, with the language's guideline, i.e python_case or camelCase), but they must respect some implicit contracts regarding their behaviour, especially inputs/outputs.

Some advice: http://www.makinggoodsoftware.com/2009/05/04/71-tips-for-naming-variables/

* NAMES of VARIABLE *

Variables like is<smth> or has<smth> should be booleans, and unless well documented so, shouldn't be None.

In rare cases, it's useful to specify the type of variable at the end of the name (eg. user_properties_list), needless to see that this type should then be a real parent class of the variable.

* NAMES of CALLABLES *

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

Avoid using, for important concepts of the application, identifiers that are invalid in one of the languages used; therefore prefer underscores to hyphens for IDs that should be accessible from javascript, and avoid reserved words like "class", "switch", "boolean".


## Testing

- TESTS ARE CODE ; so all the usual best practices (DRY, readability, meaningful names and comments...) apply. Tests should be architectured with about the same level of engineering as the APIs that they target, by using class hierarchies, decorators, and frameworks/runners like pytest
- utilities and algorithms must be thoroughly tested, since they are the "bricks" on which higher level "orchestration" functions are built
- don't skip the testing of low level, technical errors, like network timeouts ; they can be faked by mockups and monkey-patching, and they WILL happen in prod
- end-to-end tests are also very important, even if we then only seek to test "nominal cases" and "some error cases" ; do not believe that if all small utilities work, end-to-end will naturally work
- it's normal to have some redundancy in the testing of some utilities, when testing different levels of an API ; thus, breaking end utilities might break BOTH their dedicated unit-tests, and higher-level tests
- the end-to-end of traditional webpages (not webservices) might be very hard to test, especially if it includes javascript or canvas. Webtest, Selenium tests and the like can help, but it's reasonable to skip some testing here, as long as problems are easily visible when using the website, and as the code concerned is only specific to this page (thus a simple non-regression check after evolutions should suffice)
- code (or, better, branch) coverage is important, but not sufficient to determine if an API is tested enough ; white-box testing (checking the internals of your functions) is helpful for that ; a code-coverage below 100% (but above 90%) might be OK, as long as only "corner-case error logging/handling" is concerned 
- tests must have a balanced level of precision. They mustn't all break every time a minor modification is made (so use coherence tests, which compare the output of different API methods). But on the other end it's valuable to have a FEW very strict checks on each function, so that even retrocompatible changes (like adding a fied to a dict) force you to check and update your tests
- randomizing your inputs is a handy way of increasing the robustness of your API. Just ensure that random values are well stored in intermediate variables, so that on failure the test reporter will give you enough info to investigate. Having a non-reproduceable, or difficult-to-investigate, test failure, can be quite irritating
- beware of broken tests, like those looping on an empty container ; it's useful to "test your tests", by randomly modifying your API, and checking that it makes your tests fail (some even use automated "fuzzers", but it might be overkill) ; and the "code coverage" of your test files should, naturally, be around 100%
- beware of BUZZ concepts like test-driven-development (TDD) or behaviour-driven-development (BDD) ; fighting with the implementation of an API, until its architecture is robust, loose-coupled, and upgradeable, is the PRIMARY concern ; tests can very well be done later, using standard tools like pytest, and the advice above about "testing your tests"






## Internationalization and Localization

Keep in mind that everything can differ from one culture to another: dates, number formats, numbers of different plurals, reading skills...

Be careful to translate the strings as late as possible, to facilitate language change on the fly (but use "gettext_noop()" to mark the strings as soon as they appear in the code).

Original strings in normal ENGLISH must be used, not identifiers such as "INTRO_PAGE_LABEL", because it provides an acceptable fallback, simplifies the translators' autonomy and accuracy, and ensures that changes in the English language will be reflected in all languages.

Do not translate technical identifiers (lists, classes and identifiers...), only interface texts.

IMPORTANT ADVICE: http://www.gnu.org/software/gettext/manual/gettext.html#Preparing-Strings


## HTML/CSS WEB


We can use "ids" for unique components (e. g. a launch button...), but always classes for styles that will be shared between several components; note that CSS linters go further, and prescribe to ban ids.... 

In CSS, always separate the intrinsic styles of an object (color, background, minimum sizes and margin/padding) from its positioning in the layout (display, alignment, special margins...); we must thus be able to change the layout of the pages by reusing without problem the same graphic widgets.

Make a HARMONIOUS css layout: the blocks must stack logically, without constantly using hacks (negative margins, huge line-height, block overlaps...); this allows to be robust and portable between browsers.

Do not auto close tags that are supposed to have children (e. g. no <script/> or <div/>, put <script></script> or <div></div> instead), this can cause big bugs on some browsers or when loading angularJS templates.

When using SCSS : the colors must be grouped into SCSS variables at the beginning of the chain, to facilitate the "skinning" of the application.

- use "box-sizing: border-box" by default for any layout (much more logical than the historical CSS layout)
- if there is a problem with the readability of titles and texts, "text-shadow" is a good solution
- a jpeg quality of 85% is more than enough and greatly reduces the size of the big images
- resize (under paint.net, Gimp...) the images exactly to the max size they will be given in the web page, otherwise it makes the page heavier, and it shows visual defects during the automatic resizing (do not leave images 2800px wide, in any case); easy easy-thumbnails for dynamic image resizing
- never upsize (resize by increasing the size) the images, because it makes them pixelated or blurry; start from the original, high definition image.
- in general, ALWAYS work with transparent PNGs for icons (and jpgs for backgrounds)
- never use non-ascii characters in img/js/css WEB file names (=> anyway, stay in English) because URLs are ascii-only on most websites.
- do not expose an email address, nor an email form, without an anti-spam system (obfuscation, invisible fields...)
- the keys of a javascript object are NOT ordered (during a for..in or Object.keys()), so think about sorting them if necessary, even if some browsers seem to keep them in the order of definition. In Python, we have OrderedDicts and other "collections" for these particular cases.
- we cannot put variables or operations in the keys of a literal javascript object: {"key": "value"} and {key: "value"} are identical, and {prefix+"k "+"e "+"y": "value"} is prohibited; therefore use a mini-function of the type "pairs_to_object([[prefix+"k "+"ey", "value"],[prefix+"k "+"ey2", "value2"])" to dynamically construct the value keys directly in a large literal data tree (or use the notation myobj["K "+"ey"]=value after having created the object in question). 
- the dimensions, and especially the margins and paddings, which are in "%" can be treacherous (percentage of what?), check each time if px are not more appropriate.
- think about checking the design under firefox, chrome and Edge, and Safari if available
- tabindex property: add them only if it is really necessary, because the browser often does better than us
- put unbreakable spaces before the colon or other separate punctuation to avoid line breaks (ALT+255 for gettext translations): http://fr.wikipedia.org/wiki/Espace_ins%C3%A9cable

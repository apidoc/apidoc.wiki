# Introduction

apiDoc 0.x has grown with its functions, so that i think we are now at the point where complete parts must be reimplemented.

In the issue- and todo-list are many points, that could not so easy included in the current state. That is why some issues are opened since a long time.

I would like to use the opportunity and assemble here informations for the new version.

**Contributers are welcome!**
I appreciate any help for collecting information here and implement later parts of apiDoc.


# Generator

## Engine

The parser "modules" are ok at the moment, but the engine around the modules must be reimplemented to allow things as order of parameters. But this can be implemented in the template too (low priority).


## Output

Users have different use cases for apiDoc, so the output should support this:
* a fixed .html-file documentation
* a fixed .md-file documentation
* dynamic js documentation (this is version 0.x)
* dynamic js documentation with function (this is version 0.x -> with e.g. the compare function)
* stream of the data, for further processing
* stream of the files, for further processing


## grunt -> gulp

Move from grunt to gulp. The development setup should be changed to gulp, and apiDoc should support stream handling. I think gulp is the future and i start using it in all my other projects too. But on the other side -> never change a running system ;-) (low priority)


# Template

Replace current handlebar template: handle the complexer documentation with its functionality (compare, optional data, sorting, ...) more as an application than as a simple output template. (high priority)

Separate data and handling, the current handlebar template is really polluted and it should be reimplemented in a cleaner way. I check at the moment [react](http://facebook.github.io/react/) for this, i don't want to use a fat framework.


# Plugin

Separate functionality from base template, e.g. add sample request form as a separate module (jQuery?). 
Implement a plugin interface.


## Sample request plugin

Separate module.


# Tests

Extend the automatic tests. Not only a simple data output test should be implemented (error-prone and hard to control).

Implement the small test cases that are used to understand the problems from the issues as a part of the default tests.


# Documentation

A new responsive website with a clean usage and findability for the api-functions.

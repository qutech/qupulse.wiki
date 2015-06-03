# Code
Written code must be compliant to the [PEP 0008 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/).
Additionally, type-checking should be performed where appropriate. To this aim, method parameters should be annotated (annotation rules have to be established and will follow here). A @typecheck decorator will be implemented ([Issue #17](/qutech/qc-toolkit/issues/17)).

## Type Annotations
TODO: Declare rules for type annotations.

# Documentation
Every package, module, class, method, attribute intended for public use should be documented according to [PEP 0257 -- Docstring Conventions](https://www.python.org/dev/peps/pep-0257/).
Tools like [doxygen](http://www.stack.nl/~dimitri/doxygen/index.html) or [docutils](https://www.python.org/dev/peps/pep-0257/) will be used to extract the documentation from the code.

# Testing
(Methods of) All classes should be thoroughly tested using Python's [unit testing framework](https://docs.python.org/dev/library/unittest.html). Tests should aim to achieve path coverage to a reasonable degree.
Correct/graceful handling of wrongly typed arguments should also be tested. Alternatively, a static type-checking tool may be used (cf. [this discussion on StackOverflow](http://stackoverflow.com/questions/35470/are-there-any-static-analysis-tools-for-python)) which would eliminate the need to test this explicitly.
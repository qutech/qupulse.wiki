# Code
Written code must be compliant to the [PEP 0008 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/).

*Private* class attributes or functions should be preceeded by "__".
*Protected* class attributes or functions should be precced by "_".

Additionally, type-checking should be performed where appropriate ([Issue #17](/qutech/qc-toolkit/issues/17)). To this aim, function parameters should be annotated according to [PEP 0484 -- Type Hints](https://www.python.org/dev/peps/pep-0484/). A @typecheck decorator will be implemented to facilitate (optional) run-time type checks and static type-checking tools such as [mypy](http://mypy-lang.org/) will be employed.

Small example:

    class Foo(Bar):
        
        @typecheck()
        def __init__(self):
            self.x = 0     # public
            self._foo = 7  # protected
            self.__bar = 1 # private
            self.some_long_name =  "Obdulia Goodrum"

        @typecheck()
        def calculate_stuff(self, arg1: int, another_arg: List["Foo"] = None) -> List[float]:
            # some implementation

# Documentation
Every package, module, class, method, attribute intended for public use should be documented according to [PEP 0257 -- Docstring Conventions](https://www.python.org/dev/peps/pep-0257/).
Tools like [doxygen](http://www.stack.nl/~dimitri/doxygen/index.html) or [docutils](https://www.python.org/dev/peps/pep-0257/) will be used to extract the documentation from the code.

# Testing
(Methods of) All classes should be thoroughly tested using Python's [unit testing framework](https://docs.python.org/dev/library/unittest.html). Tests should aim to achieve path coverage to a reasonable degree.
Correct/graceful handling of wrongly typed arguments should also be tested.
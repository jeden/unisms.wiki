# Reliability Issues

1. Closures executed asynchronously (such as in network calls) must always use [weak self]. Failing to do so may result in crashes if the view controller is dismissed and the closure is executed later.

1. Never use forced unwrapping!!! Unless you are 110% sure it's not nil (such as you checked right before). If a closure passes an optional variable, it means that it can potentially be nil. Use optional binding instead, with early exit, and, if initiated by a user action, report the error back to the caller.

1. In case of user initiated actions, errors must always be reported to users. Failing to do so will results in users wondering why a feature doesn't work, since they tap and nothing happens. That leads to bad app reviews.

1. A pattern that I've found in your coding is to completely disregard errors. This cause bad user experience, because the user will never know that an operation failed - it might ok to not provide a reason, but the user deserves at least a generic "Sorry, an error occurred. Please try again later.".

# Styling, Readibility and Maintainability Issues

1. Avoid code nesting when you can achieve the same result using a guard statement or an if with optional binding and early exit. The code is a lot easier to read if it's top to bottom rather than left to right.

1. Avoid code repetition. If you have to copy 3 or more lines of code, refactor to method or local function. It's a lot more maintainable and less error prone.

1. Make methods and properties private when they are supposed to not be used externally. Ideally all properties (including, and expecially, outlets) should be private, except for some rare cases. If you're not sure when to make private or public, just add methods and properties always private, and then turn to public if you need to. This helps making clear what is supposed to be used from the outside.
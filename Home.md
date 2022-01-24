Spiker is a code spike generator for Ruby, adding lightweight boilerplate to your spike directory so that your spike can be developed under test.

## A Generator for Spikes?

The Big Idea with spikes is they're supposed to be as lightweight as possible... right?

[Wikipedia - Coding Spike](https://en.wikipedia.org/wiki/Spike_(software_development))

Sure.  But remaining lightweight does *not* mean that a spike must neglect testing (whether to prove correctness or to guide design via TDD), and that's where Spiker comes in.  The minimal boilerplate that Spiker creates in your spike directory removes a number of hurdles to testing.  Testing, in turn, can have the effect of making the ideas developed in the spike easier to reason over and comprehend as well as more portable.  Win-win!

As a generator, Spiker does not define a DSL or other abstraction that might confuse or distract.  The generated files are the immediate dependencies of utilities like Guard or Bundler, or are the spike Ruby files themselves.  This again lends to ease of understanding and portability.



## Why not IRB?

IRB and so many tools in the Rubyverse are amazing, so why not "yes"?  :)

If the question or idea truly is entirely trivial, Spiker may not be necessary.  The few interactions in the console that get a `#strftime()` statement worked out - those should probably live entirely in the console.  Work in a spike can quickly grow beyond that, and when it does it could be time to add some structure and rigor to your spike.

## Spiker for Education

... more thoughts to come...
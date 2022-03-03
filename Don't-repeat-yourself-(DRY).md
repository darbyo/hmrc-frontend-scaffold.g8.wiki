On the applicability of DRY

(Don't repeat yourself) DRY is an often cited principle for producing quality software.  The principle appears simple and easy to understand, it provides a good rule to follow and it's clear and obvious when it's being breached. So much so that automatic code analysis tools have been developed to help detect where we are repeating ourselves.

http://www.harukizaemon.com/simian/

But we all know that the world is more complex than that and that judgement is always needed. A lot of the understanding of it comes from the pithy acronym and they strive to avoid duplication.

Looks to have been coined in the pragmatic programmer, but the latest edition has some deeper explanations and acknowledges that the original edition didn’t do a good job here 

“In the  first edition of this book we did a poor job of explaining just what we meant by  Don’t Repeat Yourself. Many people took it to refer to code only: they thought that DRY means  ‘don’t copy-and-paste lines of source.’”

Conveniently, the appropriate chapter is available online as a PDF

Similarity is not necessarily repetition, code that has the same shape in multiple places does not always need refactoring 

Many coding principles are couched in such vague terms that they demand interpretation in context but DRY appears pretty clear in it’s entreaty to *never* repeat yourself but this is about the repetition of encoded knowledge or intent in your whole system.  The DRY principle is however actively harmful to maintainability when applied over-zealously.

The danger comes with the binding together of things that reducing repetition inevitably brings.  There are two ways change could come to you you could be asked to change something everywhere it occurs, “Please capitalise all the headings” or you could be asked to change one of a group of things “We need to add a special note to this page to explain things”

Maintaining consistent abstraction levels???

You should avoid simply introducing indirection into the system in order to reduce the lines of code that are repeated.  If there is no simplifying abstraction there, you have just made any problem harder to spot.


Be careful that you are introducing an abstraction not a generalisation. A strong abstraction will be robust to future changes in the way the DRY principle intends.  A useful abstraction will simplify things in some way, removing some of the detail that was the repetition. A valid abstraction should be expressible, that is you should be able to describe what the abstraction is in plain language. In contrast, a generalisation will simply be moving code so that you don’t have to type in multiple times and future changes will require special cases in the generalisation to accommodate individual requirements

Relevance to Scaffolds ??

Refactoring backwards should something become too far removed from its source… ??

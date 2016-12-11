In DA-Hol we use [_abstract HOL_ as a "universal" representation for knowledge](HOL for Knowledge Representation).

Here we sketch some of the key aspects of how that works.

The deductive cloud comes in two principal ways:

* [Native](#native)
    - [Logical Contexts](#logical-contexts)
    - [Abstract Theories](#abstract-theories)
    - [Concrete Theories](#concrete-theories)
* [Interpreted](#interpreted)

## Native
### Logical Contexts

All knowledge representation is to be done in languages obtained by extension of the core abstract HOL language.
In these abstract languages.
In the distributed deductive cloud, each context has a Universal Resource Identifier and a new context would be represented by a file which refers to the context or contexts which it extends or combines using the URI for that context including a hash of the definition of the context, and digitally signed by the agent which created the context.
This is a pattern which is repeated for all the resources in the deductive cloud.
Resources are new files with an associated URI (often a URL) which extend by reference using URI and hash of the resources being extended supplemented by the details of the extension, the whole signed by the creating authority.

Because the internal language is abstract, the contexts are spartan.
The abstract language is extended by adding new vocabulary, and the new vocabulary is given meaning by some _constraint_ which is a sentence in HOL which will be true only if the values of the new names is as required.
Often this will be a _definition_, but sometimes some constraint which does not wholly determine the value of the new names may be used.

More detail on the structure of [logical contexts](Logical Contexts)

### Abstract Theories

When new results are deduced, these are saved in the deductive cloud as _theories_.
A theory consists of three main parts.
It has references to two logical contexts, and it provides a number of judgements which detail the results of the deductions, certain new theorems together with information about how these theorems were obtained.
The two logical contexts required are a context for the object language in which the proven theorem is expressed, and one for the meta-theory containing the necessary vocabulary for a high-level description of the proof of the theorem.

As in LCF systems generally the language in which proofs are expressed is extensible, and as theories are developed the vocabulary used to describe proofs is often extended as well.
In this case this language is abstract HOL, but as with all other uses of abstract HOL, the concrete presentation may be chosen to suit the users of the system.

### Concrete Theories

A concrete theory is a theory together with information controlling how that theory may be presented to agents which require something more concrete than the abstract structures, typically people, and which facilitates the entry of extensions (of contexts or theories).
Once again, HOL is used to define the concrete presentations, and a context is needed which provides the necessary vocabulary for defining the concrete presentation, this is a kind of meta-context and may itself come as a concrete theory.





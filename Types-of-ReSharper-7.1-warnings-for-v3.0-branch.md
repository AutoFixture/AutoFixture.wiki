Analysis is based on commit 7cb08eb0e and __includes only AutoFixture.sln__.

Only issue types are provided to start discussion. In total there are almost three thousand issues reported by ReSharper only. Complete report is available upon request.

I've __emphasized__ those issues which _seem_ to be more important, and marked <del>deleted</del> those which are clearly false positives (after checking them in source code).

The rationale for fixing these issues is that most of them are useful and it is easy to automate both finding and fixing them. Also ReSharper can be integrated in the build server, e.g., TeamCity supports it very well. (A license would be required, so probably it is not worth doing that.)

# Warnings

## Common Practices and Code Improvements

* __Specify a culture in string conversion explicitly__	([more...](http://confluence.jetbrains.net/display/ReSharper/Specify+a+culture+in+string+conversion+explicitly))

## Compiler Warnings

* CS0612,CS0618:Use of obsolete symbol	
* CS1030:'#warning' directive	
* CS1574:Ambiguous reference in XML comment	
* CS1584:Syntax error in XML comment	_In this case, a non-existing code element is referenced_

## Constraints Violations

* __Possible 'null' assignment to entity marked with [IsNotNull] attribute__
([more...](http://confluence.jetbrains.net/display/ReSharper/Possible+'null'+assignment+to+an+entity+marked+with+'Value+cannot+be+null'+attribute))
* Inconsistent Naming	

## Potential Code Quality Issues

* Access to modified closure	([more...](http://confluence.jetbrains.net/display/ReSharper/Access+to+modified+closure))
* __Call to 'base.Equals(...)' is reference equality__
* __Overriden GetHashCode calls base 'Object.GetHashCode()'__
* __Co-variant array conversion__	([more...](http://confluence.jetbrains.net/display/ReSharper/Co-variant+array+conversion+may+cause+exception+on+write+operation))
* __Possible compare of value type with 'null'__	([more...](http://confluence.jetbrains.net/display/ReSharper/Possible+compare+of+value+type+with+null))
* __Virtual member call in constructor__	([more...](http://confluence.jetbrains.net/display/ReSharper/Virtual+method+call+in+constructor))
* <del>Similar expressions comparison</del> _it was intended: `sut.Equals(sut)` (although I usually assign to a `copy` variable before comparing to clarify my intentions)_
* <del>Function never returns</del> _By design_
* Implicitly captured closure	
* Non-readonly field referenced in 'GetHashCode()'	
* Cannot resolve symbol in text argument	
* Parameter hides member	
* Possible 'System.InvalidOperationException'	
* Possible multiple enumeration of IEnumerable	([more...](http://confluence.jetbrains.net/display/ReSharper/Possible+multiple+enumeration+of+IEnumerable))
* __Possible 'System.NullReferenceException'__
* __Possible unintended reference comparison__
* Return value of pure method is not used	([more...](http://confluence.jetbrains.net/display/ReSharper/Return+value+of+pure+method+is+not+used)) _E.g.: `sut.Repeat(() => result++).ToList();` could be replaced with `foreach` iteration_
* __Suspicious type conversion or check__ E.g., comparing a `string` and a `bool` variables
* Unassigned readonly field E.g., `public class ReadOnlyFieldHolder<T>{public readonly T Field;}`
* Auto-implemented property accessor is never used: Non-private accessibility	
* Auto-implemented property accessor is never used: Private accessibility	
* <del>'value' parameter is not used</del>	([more...](http://confluence.jetbrains.net/display/ReSharper/%27value%27+parameter+is+not+used)) _This is intended, used for testing ill-behaved property._

## Redundancies in Code

_There are no problems in this section, just redundancies._

* Expression is always 'true' or always 'false'	
* Expression is always 'null'	
* Assignment is not used _(checked: in this case it is not a bug)_
* Redundant 'base.' qualifier
* Redundant cast	
* Redundant empty argument list on object creation expression	
* Redundant explicit type in array creation	
* Redundant lambda parameter explicit type specification	
* Redundant lambda signature parentheses	
* Redundant name qualifier	
* Redundant 'this.' qualifier	
* Redundant 'object.ToString()' call	
* Redundant type arguments of method	
* Redundant using directive	([more...](http://confluence.jetbrains.net/display/ReSharper/Redundant+using+directive))

## Redundancies in Symbol Declarations

_There are no problems in this section, just redundancies._

* Empty constructor	([more...](http://confluence.jetbrains.net/display/ReSharper/Empty+static+constructor+is+redundant))
* Type or type member is never used: Private accessibility	
* Unused local variable	

# Suggestions

## Common Practices and Code Improvements

* Convert 'if' to '||'	
* Convert local variable or field to constant: Private accessibility	
* Field can be made readonly: Private accessibility	([more...](http://confluence.jetbrains.net/display/ReSharper/Field+can+be+made+read-only))
* Member can be made private: Non-private accessibility	
* Member can be made protected: Private accessibility	
* Parameter type can be IEnumerable<T>: Private accessibility	([more...](http://confluence.jetbrains.net/display/ReSharper/Parameter+type+can+be+IEnumerable+of+T))
* Make constructor in abstract class protected	([more...](http://confluence.jetbrains.net/display/ReSharper/Make+constructor+in+abstract+class+protected))
* Replace with single assignment: Replace with single assignment	
* Replace with single call to Any(..): Replace with single call to Any(..)	
* Return type can be IEnumerable<T>: Non-private accessibility	
* Simplify conditional ternary expression	([more...](http://confluence.jetbrains.net/display/ReSharper/Simplify+conditional+ternary+expression))
* Type parameter could be declared as covariant or contravariant	
* Use 'is' operator: Use 'is' operator	
* Use method IsInstanceOfType(..): Use method IsInstanceOfType(..)

## Language Usage Opportunities

* Convert anonymous method to method group	
* 'if' statement can be re-written as '?:' expression	
* Convert to lambda expression	
* Introduce optional parameters: Non-private accessibility	
* Convert static method invocation to extension method call	
* Loop can be converted into LINQ-expression	([more...](http://confluence.jetbrains.net/display/ReSharper/Loop+can+be+converted+into+a+LINQ+expression))
* Use 'var' keyword when initializer explicitly declares type	([more...](http://confluence.jetbrains.net/display/ReSharper/Use+'var'+keyword+when+initializer+explicitly+declares+type))

## Potential Code Quality Issues

* Class is never instantiated: Non-private accessibility	
* Class is never instantiated: Private accessibility	
* Unassigned field: Non-private accessibility	

## Redundancies in Code

* Redundant explicit argument name specification

## Redundancies in Symbol Declarations

* Class with virtual(overridable) members never inherited: Non-private accessibility	
* Type or type member is never used: Non-private accessibility	
* Type member is never accessed via base type: Non-private accessibility	
* Unused parameter: Non-private accessibility	
* Virtual(overridable) member is never overridden: Non-private accessibility	

# Hints

## Common Practices and Code Improvements

* Member can be made static(shared): Non-private accessibility	
* Member can be made static(shared): Private accessibility	
* Parameter can be declared with base type	

## Language Usage Opportunities

* 'if-return' statement can be re-written as 'return' statement	
* Convert 'if' statement to 'switch' statement	
* Convert property to auto-property with private setter	
* Invert 'if' statement to reduce nesting	([more...](http://confluence.jetbrains.net/display/ReSharper/Invert+'if'+to+reduce+nesting))
* Part of loop's body can be converted into LINQ-expression	
* Use 'var' keyword when possible	
* Use object or collection initializer when possible	

## Redundancies in Code

* Redundant explicit argument name specification for literal expression	
* Redundant 'object.ToString()' call for value types	

JTransc uses Minitemplates in several places.

Minitemplates is an embedded simple template engine created for JTransc based on [twig](http://twig.sensiolabs.org/documentation), my project [atpl.js](https://github.com/soywiz/atpl.js), [liquid](https://shopify.github.io/liquid/) among others.

## Use cases:
* When embedding external code in anotations
* When including target language files
* When specifying a custom command line for building
* When defining a target custom bootstrap main
* When generating project files requiring for build tools

## What can I do with Minitemplates?

Inside Minitemplates you have access to [parameters/configuration variables](https://github.com/jtransc/jtransc/wiki/Available-Maven-Options#mandatory) for that build.
Also you can get actual target generated names for: `classes`, `methods` and `fields`.
Generated names could not match ones from the original source in some targets. Also minimizing/obfuscating names could lead to totally different names.

## Syntax

Minitemplates allow you to use tags and expressions.

Basic syntax:
```
{% tag ... %}                - A self-closed tag
{% tag ... %}...{% end %}    - A tag that opens and then ends (and can contain other meaningful tags inside)
{{ expression }}             - A expression that evaluates
```

## Expressions:

Expressions are like other's language expressions. In there you can use normal unary and binary operators, access fields/elements with `.` or `[]` just like in ecmascript based languages.
And there is an addition called filters. Filters are in postfix positions and are similar to extension methods, and are denoted with pipe `|` symbol. So for example the upper filter could be used like this `{{ "mystring"|upper }}`.
You can have literals: strings, numbers and arrays.

## Available Standard Tags:

```
{% if expression %}...{% end %}                 - Just evaluates fragment inside tag in the case expression evaluates as truthful
{% if expression %}...{% else %}...{% end %}    - Evaluates if or else blocks depending on the expression result
{% for var in expression %}...{% end %}         - Loops over an iterable expression and holds each value in the specified var
{% assign var = expression %}                   - Assigns the result of an expression to a variable
{% debug expression %}                          - Outputs debug information
```

## Tags to statically reference classes, fields and methods

```
{% SINIT fqname.to.Class %}                   - Replaces with a complete statement with a static initializer for a class. You must call this before calling or accessing static methods and fields.
{% CONSTRUCTOR fqname.to.Class:descriptor %}  - Replaces with a class instantiation code for a specific constructor, requires appending brackets later.
{% CLASS fqname.to.Class %}                   - Replaces with the fully qualified name of the class.
{% METHOD fqname.to.Class:name:descriptor %}  - Replaces with the method name.
{% FIELD fqname.to.Class:name:descriptor %}   - Replaces with the field name.
{% SMETHOD fqname.to.Class:name:descriptor %} - It is a shortcut for CLASS + METHOD tags for calling static methods.
{% SFIELD fqname.to.Class:name:descriptor %}  - It is a shortcut for CLASS + FIELD tags for accessing static fields.
```

**Note:** On METHOD and SMETHOD descriptor is optional when there is just one single method overloading. Otherwise a method descriptor looks like: `(II)Ljava/lang/String;` and you can find more about [Method Descriptors](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.3) in the java specification.

An example using this for Haxe generated code could be:

```
static public function init() {
    {% SINIT com.jtransc.media.JTranscInput %}
}

private function mouseInfo() return {% SFIELD com.jtransc.media.JTranscInput:mouseInfo %};

override public function onMouseUp(window:Window, x:Float, y:Float, button:Int):Void {
	mouseInfo().{% METHOD com.jtransc.media.JTranscInput$MouseInfo:setScreenXY %}(Std.int(x), Std.int(y));
	mouseInfo().{% FIELD com.jtransc.media.JTranscInput$MouseInfo:buttons %} &= ~(1 << button);
	inputImpl().{% METHOD com.jtransc.media.JTranscInput$Handler:onMouseUp %}(mouseInfo());
}

```
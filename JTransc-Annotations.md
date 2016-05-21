JTransc unsderstand some annotations that are defined in the `jtransc-rt-core` repository. You can find the [complete list of annotations here](https://github.com/jtransc/jtransc/tree/master/jtransc-rt-core/src/com/jtransc/annotation).

## General

* `@JTranscIgnoreDependencies()` - It will ignore referenced classes, methods and fields in that method because it will include a specific method body. Use this carefully.
* `@JTranscInline` - Marks a specific method as inline. When supported it will inline its body in the callee. Use this carefully, on small one-liner methods, as this could lead to worse performance in some cases.
* `@JTranscInvisible` - Marks the class, method or field as invisible reflection-wise, so no reflection information is available at runtime, reducing output size.
* `@JTranscInvisibleExternal({"fq.class1","fq.class2"})` - From another class, externally allows to mark several other classes as invisible reflection-wise.
* `@JTranscKeep` - Keeps all methods/fields in this class, or a specific field or method on the output when performing dead code elimination.
* `@JTranscKeepName` - Keeps the original name of a class, method or field. Unadvised. Use Minitemplates to reference stuff from the outside.
* `@JTranscNative` - Keeps the original name of a class, method or field. Unadvised. Use Minitemplates to reference stuff from the outside.
* `@JTranscNativeClass` - Marks a class as Native and specifies an external fqname for it.
* `@KeepConstructors`  - Keep all the constructors of the class and inherited classes even when not referenced. Used when instantiating a class reflectively at runtime.
* `@KeepFields` - Keep all fields in the class and inherited classes, so they can be written or readed reflectively.
* `@KeepMethods` - Keep all methods in the class and inherited classes, so they can be called at runtime reflectively

## Haxe specific

When targeting to Haxe, there are some annotations you can use:

* `@HaxeAddAssets` - 
* `@HaxeAddFilesBeforeBuildTemplate` - 
* `@HaxeAddFilesRaw` - 
* `@HaxeAddFilesTemplate` - 
* `@HaxeAddLibraries` - 
* `@HaxeAddMembers` - 
* `@HaxeAddSubtarget` - 
* `@HaxeAddSubtargetList` - 
* `@HaxeCustomBuildCommandLine` - 
* `@HaxeCustomMain` - 
* `@HaxeImports	` - 
* `@HaxeMeta` - 
* `@HaxeMethodBody	` - 
* `@HaxeMethodBodyList` - 
* `@HaxeMethodBodyPost` - 
* `@HaxeMethodBodyPre` - 
* `@HaxeNativeConversion` - 
* `@HaxeRemoveField` - 

## Deprecated

* `@JTranscField("name")` - Specify a field name on external classes.
* `@JTranscMethod("name")` - Specify a field name on external classes.
* `@JTranscGetter("name")` - Specify that a method is the getter of an specific field on an external class.
* `@JTranscSetter("name")` - Specify that a method is the setter of an specific field on an external class.
* `@JTranscNativeClassImpl` - Deprecated
* `@JTranscPackageClass` - Deprecated
* `@JTranscPackageClassImpl` - Deprecated
* `@JTranscReferenceClass` - Deprecated
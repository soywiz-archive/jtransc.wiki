You can declare existant haxe classes using the `@JTranscNativeClass` annotation and marking methods as native.

An example could be:
```java
@JTranscNativeClass("haxe.crypto.Adler32")
private static class HaxeAdler32 {
	public HaxeAdler32() { }
	native public boolean equals(HaxeAdler32 that);
	native public int get();
	native public void update(byte[] b, int pos, int len);
	native static public int make(byte[] b);
	native static public HaxeAdler32 read(InputStream i);
}
```

Or:

```java
@JTranscNativeClass("StringTools")
static private class HaxeStringTools {
	native static String htmlEscape(String s);
	native static String htmlEscape(String s, boolean quotes);
}
```

Take into account that some types are converted when called this way.

* Primitive types: integral types will be converted to `Int`, but `long` that will be converted to `haxe.Int64`, and `float` and `double` will be converted to haxe `Float`.
* `byte[]` will be converted into `haxe.io.Bytes`
* `java.lang.String` will be converted into `haxe.String`.
* `java.io.InputStream` will be converted into `haxe.io.Input`. When returning, it will do the opposite.
* Other classes marked with `@JTranscNativeClass` will work directly without conversions.
* There is [`@HaxeNativeConversion`](JTransc-Annotations#haxe-specific) to specify a custom conversions.

This approach just works when targeting Haxe, so plase before using it, ensure you are using JTransc. Calling `JTranscSystem.isJTransc()` for example or with different mains injecting dependencies.
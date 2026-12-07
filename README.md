# Types for Kotlin

Types for Kotlin [Open Runtime](https://github.com/open-runtimes/open-runtimes/)

Add it as `compileOnly`: the runtime provides these classes and Javalin when the function runs, so bundling them into your jar would load a second copy.

```groovy
dependencies {
    compileOnly 'io.openruntimes:types-for-kotlin:<version>'
}
```

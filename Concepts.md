_JDeps Mvn_ runs _jdeps_ and parses the output into a list of [dependencies](#dependencies), which are then compared to a set of [rules](#rules) to determine their [severity](#severity).
Depending on the outcome this will result in log messages or build failures.

The rules are configurable and a first set of them can automatically be created from a _JDeps Mvn_ run.


## Dependencies

_JDeps Mvn_ executes `jdeps -jdkinternals` on the classes compiled by previous steps in the build lifecycle.
This means that exactly those dependencies that are reported by _jdeps_ find their way into the plugin.
Note that which these are can change between minor JDK versions.
For more details on _jdeps_ see [the official documentation](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jdeps.html) or [the OpenJDK wiki](https://wiki.openjdk.java.net/display/JDK8/Java+Dependency+Analysis+Tool).

Dependencies are of the form `dependent -> dependee`, where both are fully qualified class names.


## Rules

Rules are of the form `dependent -> dependee: severity`, where both the dependent and the dependee are fully qualified class or package names.
Rules can be configured in several ways.

The most basic rules are used to define severeties for class-to-class dependencies:

```
	org.food.fruits.Mango -> sun.misc.BASE64Decoder: INFORM
	org.food.fruits.Mango -> sun.misc.BASE64Encoder: INFORM
	org.food.fruits.Banana -> sun.misc.Unsafe: INFORM
```

But it is also possible to create broader rules. For example this will set all uses of `Unsafe` in `org.food.fruits` to `INFORM`:

```
	org.food.fruits -> sun.misc.Unsafe: INFORM
```

### Resolution

Since rules can be expressed for packages and classes there might be cases where more than one rule matches a dependency identified by _jdeps_.
This is how these cases are resolved:

> Given a pair of types, a rule is said to **match** if its dependent contains the first type and its dependee contains the second type.
> The **best match** for a pair of types is the matching rule that has the most specific dependant.

Wat:interrobang:

#### Example

Let's say we have three rules:

1. `org.food.fruit -> sun.misc.Unsafe: WARN`
2. `org.food.fruit -> java.lang: WARN`
3. `org.food.fruit.Mango -> sun.misc: WARN`

For `org.food.fruit.Banana -> sun.misc.Unsafe` the only match will be _1_.
This is because _3_'s `org.food.fruit.Mango` does not contain `Banana` and _2_'s `java.lang` does not contain `Unsafe`.

For `org.food.fruit.Mango -> sun.misc.Unsafe` the best match is _3_.
Because `Mango` and `Unsafe` are contained in the left and right side of both _1_ and _3_ both rules match. But _3_ has the most specific dependent so it is the best match.

For `org.food.fruit.Mango -> java.lang.String` the best match will be _2_.
So even though _3_ defines a more specific dependant (an exact match to be precise) it does not define a matching dependency so it does not match as a whole rule.

### Flat vs Hierarchical

#### Flat

For the Java compiler and virtual machine packages are flat, i.e. there is no hierarchical relationship between, e.g. `org.food` and `org.food.fruits`.
When interpreting rules, this is also the default behavior of _JDeps Mvn_.

In that scenario a rule like `org.food -> java.lang; WARN` will not match, e.g. `org.food.fruit.Mango -> java.lang.String` because `Mango` is not in `org.food`.

#### Hierarchical

But it is not uncommon that projects _do_ organize their packages as if there were such a hierarchical relationship and _JDeps Mvn_ can be configured to understand that.

In that case a rule like `org.food -> java` is applicable not only to classes in `org.food` but also to classes in all packages `org.food.*`. So it will match, e.g. `org.food.fruit.Mango -> java.lang.String`.

As can be seen from the last example, this applies to both parts of a dependency.


## Severity

Severeties determine how _JDeps Mvn_ will handle individual dependencies. The following levels exist:

* `IGNORE`: Ignores such dependencies and makes no mention of them.
* `SUMMARIZE`: Logs one _INFO_-message for all such dependencies, mentioning how many there are.
* `INFORM`: Logs each individual dependency on level _INFO_.
* `WARN`: Logs each individual dependency on level _WARN_.
* `FAIL`: Logs each individual dependency on level _ERROR_. If at least one such dependency is found, the build will fail.

The severeties can be configured in rules for specific dependencies or as default severity for all others.
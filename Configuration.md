[[Rules|Concepts#rules]] are used by _JDeps Mvn_ to determine the [[severity|Concepts#severity]] of [[dependencies|Concepts#dependencies]] that were identified by _jdeps_.

While rules are generally [configured manually](#configure-rules) it is possible to have _JDeps Mvn_ [write rules](#output-rules) for each of the dependencies it encounters.

## Configure Rules

### Default Severity

Defines which severity is assignd to those dependencies to which no rules apply.

* Name: `defaultSeverity`
* Values: see [[Concepts: Severity|Concepts#severity]]
* Default Value: `WARN`

### Package Inclusion

Determines whether packages include other packages or not. See [[Flat vs Hierarchical|Concepts#flat-vs-hierarchical]] for details.

* Name: `packageInclusion`
* Values:
	* `FLAT`: package names are interpreted as by the JVM and do not include "subpackages"; e.g. `org.food` does not contain `org.food.fruits`
	* `HIERARCHICAL`: package names are interpreted as folders, which contain subfolders; e.g. `org.food` contains `org.food.fruits`
* Default Value: `FLAT`

### Dependency Rules

Rules can be configured in different ways.

#### XML

With the full glory of XML:

```xml
<xmlDependencyRules>
	<xmlRule>
		<dependent>org.food.fruit.Mango</dependent>
		<dependency>sun.misc.BASE64Decoder</dependency>
		<severity>INFORM</severity>
	</xmlRule>
	<xmlRule>
		<dependent>org.food.fruit.Mango</dependent>
		<dependency>sun.misc.BASE64Encoder</dependency>
		<severity>INFORM</severity>
	</xmlRule>
	<xmlRule>
		<dependent>org.food.fruit.Banana</dependent>
		<dependency>sun.misc.Unsafe</dependency>
		<severity>INFORM</severity>
	</xmlRule>
</xmlDependencyRules>
```

#### Arrow

Alternatively, rules can be configured in a more succinct format which is based on how _jdeps_ formats dependencies:

```xml
<arrowDependencyRules>
	<arrowRules>
		org.food.fruits.Mango -> sun.misc.BASE64Decoder: INFORM
		org.food.fruits.Mango -> sun.misc.BASE64Encoder: INFORM
		org.food.fruits.Banana -> sun.misc.Unsafe: INFORM
	</arrowRules>
</arrowDependencyRules>
```

Those who don't like `>` in their XML can use `on` instead:

```xml
<arrowDependencyRules>
	<arrowRules>
		org.food.fruits.Mango on sun.misc.BASE64Decoder: INFORM
	</arrowRules>
</arrowDependencyRules>
```

## Output Rules

_JDeps Mvn_ can be configured to **append** the dependencies it encounters to a file. This is a convenient way to create an initial configuration, which informs about known dependencies but fails the build for new ones.

The file is appended to so that a single configuration can easily be created for a multitude of projects.

### Output Rules For Violations

This flag enables the creation of an rule file.

* Name: `outputRulesForViolations`
* Values:
	* `false`: no output is written
	* `true`: an output file is written; the build will not fail even if such dependencies are encountered 
* Default Value: `true`

:boom: Note what it says when the parameter is set to `true`! This is necessary to gather a configuration across many projects with a single Maven run. But this also means that the parameter should not be left turned on.

### Rule Format

* Name: `outputRuleFormat`
* Values:
	* `XML`: creates [[XML rules|#xml]]
	* `ARROW`: creates [[arrow rules|#arrow]]
	* `ON`: creates [[arrow rules|#arrow]] but with `on` instead of `->`
* Default Value: `XML`

### File

* Name: `outputFilePath`
* Value: any path
* Default Value: `${project.build.outputDirectory}/dependency_rules.xml`

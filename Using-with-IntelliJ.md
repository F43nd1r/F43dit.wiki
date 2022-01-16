An online editor is nice and convenient, but sometimes you want autocompletion features of a modern IDE.

This Tutorial shows how to set up a local project using IntelliJ and gradle. It assumes you're already familiar with IntelliJ.

### 1. Create a new gradle project

Tick "Kotlin DSL build script" and "Kotlin/JVM"

### 2. Edit build.gradle.kts
Add 
```kotlin
repositories {
    ...
    mavenCentral()
}

dependencies {
    ...
    implementation("com.faendir.om:dsl:1.3.1")
}
```

### 3. Create a new Kotlin File in the main sourceset
```kotlin
import com.faendir.om.dsl.api.solution
import com.faendir.om.parser.solution.SolutionParser
import okio.buffer
import okio.sink
import java.io.FileOutputStream

fun main() {
    val solution = solution {
        ...
    }
    SolutionParser.write(solution, FileOutputStream("output.solution").sink().buffer())
}
```
In there you can edit the solution as you would in the online editor.

### 3.1. Optional: Use a base solution

Drop your base solution file next to your `build.gradle.kts`, then use this instead of the snippet above
```kotlin
import com.faendir.om.dsl.api.toBuilder
import com.faendir.om.parser.solution.SolutionParser
import okio.buffer
import okio.sink
import okio.source
import java.io.FileInputStream
import java.io.FileOutputStream

fun main() {
    val base = SolutionParser.parse(FileInputStream("input.solution").source().buffer())
    val solution = base.toBuilder {
        ...
    }.build()
    SolutionParser.write(solution, FileOutputStream("output.solution").sink().buffer())
}
```

If you use `tape` with this, it will only override the instructions of arms you mention.

### 4. Run
Click the Green arrow next to the main function and select "Run YourFilekt". Your solution will be generated next to your `build.gradle.kts`
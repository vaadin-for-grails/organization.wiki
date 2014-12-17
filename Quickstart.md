If your'r not using an IDE like [IntelliJ](https://www.jetbrains.com/idea/), run the following commands in a console.

If you're new to Grails, have a look at [Quick Start](https://grails.org/Quick+Start) for Grails first!

### Link the Vaadin for Grails Plugins
Add the following lines to your `BuildConfig.groovy`:

    repositories {
        mavenRepo "https://oss.sonatype.org/content/groups/public"
    }

    plugins {
        compile "com.github.vaadin-for-grails:vaadin-builders:1.0-SNAPSHOT"
    }






If you're new to Grails, have a look at [Quick Start](https://grails.org/Quick+Start) for Grails first!

### Link the Vaadin for Grails Plugins
Add the following lines to your `BuildConfig.groovy`:

    repositories {
        mavenRepo "https://oss.sonatype.org/content/groups/public"
    }

    plugins {
        compile "com.github.vaadin-for-grails:vaadin-core:2.1-SNAPSHOT"
        compile "com.github.vaadin-for-grails:vaadin-builders:1.0-SNAPSHOT"
    }

Now run `grails compile`. This will download and install the plugins.

A file called `VaadinConfig.groovy` will automatically be created if it doesn't exist:

    vaadin {
        mappings {
            "/vaadin" {
                ui = "default"
                theme = "valo"
            }
        }
    }



If you're new to Grails, have a look at [Quick Start](https://grails.org/Quick+Start) for Grails first!

### Install the Vaadin Core Plugin
Add the following lines to your `BuildConfig.groovy`:

    repositories {
        mavenRepo "https://oss.sonatype.org/content/groups/public"
    }

    plugins {
        compile "com.github.vaadin-for-grails:vaadin-core:1.0-SNAPSHOT"
    }

Now run `grails compile`. This will download and install the plugins.

A file called `VaadinConfig.groovy` will automatically be created if it doesn't exist:

    vaadin {
        mappings {
            "/vaadin" {
                ui = com.vaadin.grails.ui.DefaultUI
                theme = "valo"

                fragments {}
            }
        }
    }

### Create a View Class

    class SomeView extends CustomComponent implements View {
    
        @Override
        void enter(ViewChangeListener.ViewChangeEvent viewChangeEvent) {
            compositionRoot = new Label(value: "Hello World!")
        }
    }

### Map an URI fragment to your View
Add a `fragments` section to your UI mapping:

    "/vaadin" {
        ui = com.vaadin.grails.ui.DefaultUI
        theme = "valo"

        fragments {
            "index" {
                view = SomeView
            }
        }

    }



### Run the Grails (Vaadin) App
Run the grails app with `grails run-app` and go to:

    http://localhost:8080/my-vaadin-app/vaadin

Done.
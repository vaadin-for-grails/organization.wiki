If you're new to Grails, have a look at [Quick Start](https://grails.org/Quick+Start) for Grails first!

### Install the Plugins
Add the following lines to your `BuildConfig.groovy`:

    repositories {
        mavenRepo "https://oss.sonatype.org/content/groups/public"
    }

    plugins {
        compile "com.github.vaadin-for-grails:vaadin-core:2.1-SNAPSHOT"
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

### Create a View Class

    @VaadinView
    class SomeView extends CustomComponent implements View {
    
        @Override
        void enter(ViewChangeListener.ViewChangeEvent viewChangeEvent) {
            compositionRoot = new Label(value: "Hello World!", styleName: "h1")
        }
    }

### Map a URI fragment to your View

            "/vaadin" {
                ui = "default"
                theme = "valo"
                fragments {
                    "index" {
                        view = "some"
                    }
                }
            }



### Run the Grails (Vaadin) App
Run the grails app with `grails run-app` and go to:

    http://localhost:8080/my-vaadin-app/vaadin

Done.
If you want to use Plugins from the Vaadin Directory, you must define a custom widgetset and compile it. The Vaadin Core Plugin provides a Gant Script for the compilation task.

As an example we will compile the [CKEditor wrapper for Vaadin](https://vaadin.com/directory#addon/ckeditor-wrapper-for-vaadin:vaadin) Add-On.

## Create a custom Widgetset
The first thing you've to do, is creating an `widgetset.gwt.xml` in a package of your choice, e.g. `com.mycompany` (Below `src/java`).

    <!DOCTYPE
        module PUBLIC "-//Google Inc.//DTD Google Web Toolkit 2.0//EN"
        "http://google-web-toolkit.googlecode.com/svn/releases/2.0/distro-source/core/src/gwt-module.dtd">
    <module>
        <inherits name="org.vaadin.openesignforms.ckeditor.widgetset.VaadinCKEditorWidgetset"/>
    </module>

## Compile the custom Widgetset
Next call `grails vaadin-compile-widgetset com.mycompany.widgetset`.

## Assign it to your UI
Finally assign your custom Widgetset to an UI in `VaadinConfig.groovy`:

    mappings {
        "/vaadin" {
            ui = com.vaadin.grails.ui.DefaultUI
            widgetset = "com.mycompany.widgetset"
        }
    }

Done. Now you can use the `CKEditorTextField` anywhere in your code.

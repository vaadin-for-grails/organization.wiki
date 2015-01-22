# The ComponentBuilder class

Build Vaadin component trees using [Groovy Builders](http://groovy.codehaus.org/Builders).

# Usage
Create a simple builder

    def builder = new ComponentBuilder()
    // or 
    Vaadin.build {...}

## Basics
Create components by using the property name representation of any Vaadin component

    builder.button(caption: "My Button", styleName: "primary small")

Or you write

    builder {
        button(caption: "My Button", styleName: "primary small")
    }

### Custom Components

`builder.button(...)` is shorthand for `builder."com.vaadin.ui.button"(...)` because the package `com.vaadin.ui` is the default package. If you'd like to build your own components, you've to prepend your package like `"com.mycompany.myComponent"(...)`.

Components can be nested as followed

    builder {
        verticalLayout() {
            button(caption: "First Button")
            button(caption: "Second Button")
        }
    }


## Data binding
A `ComponentBuilder` uses `FieldGroup`s for data binding.

    builder.setFieldGroup("my", myFieldGroup)
    builder {
        build(propertyId: "foo")
    }
    
If you register more than one field group you've to reference it explicitly.

    builder.setFieldGroup("some", someFieldGroup)
    builder.setFieldGroup("another", anotherFieldGroup)
    builder {
        build(propertyId: "foo", fieldGroup: "some")
        build(propertyId: "bar", fieldGroup: anotherFieldGroup)
    }
    
# Examples

    verticalLayout(margin: true) {
        verticalLayout(width: "690px", componentAlignment: Alignment.TOP_CENTER) {
            horizontalLayout(width: "100%", spacing: true) {
                menuBar(expandRatio: 1, width: "100%") {
                    menuItem(caption: "Item 1")
                    menuItem(caption: "Item 2")
                    menuItem(caption: "Item 3")
                }
                menuBar() {
                    menuItem(caption: "User") {
                        menuItem(caption: "Account")
                        menuItem(separator: true)
                        menuItem(caption: "Logout")
                    }
                }
            }
            label(value: "Headline 1", styleName: "h1")
            horizontalSplitPanel(splitPosition: 40) {
                verticalLayout(margin: true, spacing: true, width: "100%") {
                    textField(inputPrompt: "Search", styleName: "small", width: "100%")
                    tree(width: "100%") {
                        treeItem(itemId: "1", caption: "First entry") {
                            treeItem(itemId: "1.1", caption: "Submenu 1")
                            treeItem(itemId: "1.2", caption: "Submenu 2") {
                                treeItem(itemId: "1.2.1", caption: "Even deeper")
                            }
                        }
                        treeItem(itemId: "2", caption: "Second entry")
                        treeItem(itemId: "3", caption: "Third entry")
                    }
                }
                tabSheet() {
                    tab(caption: "Some Form") {
                        verticalLayout(margin: true) {
                            formLayout() {
                                textField(caption: "First Name", width: "100%")
                                textField(caption: "Last Name", width: "100%")
                                dateField(caption: "Birthday", width: "100%")
                                checkBox(caption: "Vaadin Developer", width: "100%", value: true)
                                horizontalLayout(spacing: true, width: "100%") {
                                    button(caption: "Save", styleName: "primary", expandRatio: 1, componentAlignment: Alignment.MIDDLE_RIGHT)
                                    button(caption: "Reset", styleName: "quiet")
                                }
                            }
                        }
                    }
                    tab(caption: "Another Tab") {
                        label(value: "Hi dude")
                    }
                }
            }
        }
    }
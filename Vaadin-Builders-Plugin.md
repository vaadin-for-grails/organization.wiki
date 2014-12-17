The Vaadin Builders Plugin provides classes for easily build Vaadin component trees using the Groovy Builder syntax.

## Setup
This Plugin depends on [[Vaadin Core Plugin]].

Add the following lines to your `BuildConfig.groovy`.

    plugins {
        compile "com.github.vaadin-for-grails:vaadin-builders:1.0-SNAPSHOT"
    }

![](https://github.com/vaadin-for-grails/grails-vaadin-builders-plugin/raw/master/grails-vaadin7-builders-demo/screenshots/demo1.jpg?raw=true)

```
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
```
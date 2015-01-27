# Woking with the UI scope

When you have a lot of views with some common components, for example a sidebar, it's a good idea to store a single instance of your component in the UI scope.


    class Sidebar extends CustomComponent {
    
        static Sidebar getInstance() {
            def sidebar = UIUtils.getAttribute(Sidebar)
            if (sidebar == null) {
                sidebar = new Sidebar()
                UIUtils.setAttribute(Sidebar, sidebar)
            }
            sidebar
        }
    
        Sidebar() {
            init()
        }
    
        protected void init() {
            compositionRoot = Vaadin.build {
                panel(sizeFull: true) {
                    verticalLayout(margin: true, sizeFull: true) {
                        tree(sizeFull: true) {
                            treeItem(itemId: "1", caption: "One")
                            treeItem(itemId: "2", caption: "Two")
                            treeItem(itemId: "3", caption: "Three")
                        }
                    }
                }
            }
        }
    }

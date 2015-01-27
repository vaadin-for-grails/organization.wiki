# Working with Themes
Create a new theme, e.g. `carnival`, by running the following command.

    grails vaadin-create-theme carnival


A new folder with the name of your theme will be created: `web-app/VAADIN/themes/carnival`.

    @import "../valo/valo";

    .$themeName {
      @include valo;
    }


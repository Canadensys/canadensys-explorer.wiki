It is possible to change the complete look and feel of the Explorer.

## Before you start
* The canadensys-explorer repository is [forked](https://help.github.com/articles/fork-a-repo).
* The sources are setup, the tests and build targets are working properly according to the [SourceSetup](SourceSetup) page.
* You have (or you are ready to acquire) some very basic skills in [Freemarker](http://freemarker.org/), HTML and CSS.

## How it works
The Canadensys Explorer holds its theme in a different project: [canadensys-web-theme](https://github.com/Canadensys/canadensys-web-theme). A such approach allows to separate the theme-related files from the main project allowing other organizations to use their own 'web-theme' package. It also enables to put the theme files under source control and having theme versions separated from the main application. The web-theme package simply becomes a dependency of the main project. At build time, Gradle will use a plugin (see [war overlay](http://maven.apache.org/plugins/maven-war-plugin/overlays.html)) to 'merge' the theme package with the main application. Since the web-theme and the main application are using the same folder structure, all files from the theme package are copied at the right place and packaged with the main application. See [example diagram](https://raw.githubusercontent.com/Canadensys/canadensys-explorer/dev/doc/structure/warOverlay.png) of WAR overlay.

## Layout
The layout defines how to put different parts of a page together. It can be seen as the generic skeleton for all generated pages where you specify the main CSS and the header/footer fragments. The Canadensys layout is defined by `/src/main/webapp/decorators/layout.ftl`. This layout is used to render all pages (except one error page). 

To avoid any conflicts with future pulls to the Explorer code that may overwrite a customized layout, create a layout and all new template files in a separate folder. Then, refer to this folder by changing the layout used in `/src/main/webapp/WEB-INF/sitemesh3.xml`.

[Sitemesh3](https://github.com/sitemesh/sitemesh3) is used to apply the template to all dynamically generated pages.

## Theme
The headers and footer fragments (theme) and their associated text are packaged in a library called [canadensys-web-theme](https://github.com/Canadensys/canadensys-web-theme). The library is a [war overlay](http://maven.apache.org/plugins/maven-war-plugin/overlays.html), which means that it is merged with the Explorer at compile time.

The preferred way to put your own theme on the Explorer is to copy and modify our [theme](https://github.com/Canadensys/canadensys-web-theme). Then, you can package it as a war overlay using a different name. While developing your theme you can put your theme files into the `webapp` folder and update your `layout.ftl` to use them but this should not be used after the development to avoid any conflict with future version of the application.
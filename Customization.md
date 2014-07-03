It is possible to change the complete look and feel of the Explorer.

## Before you start
* The canadensys-explorer repository is [forked](https://help.github.com/articles/fork-a-repo).
* The sources are setup, the tests and build targets are working properly according to the [SourceSetup](SourceSetup) page.
* You have (or you are ready to acquire) some very basic skills in [Freemarker](http://freemarker.org/), HTML and CSS.

## Layout
The layout defines how to put different parts of a page together. It can be seen a the generic skeleton for all generated pages where you specify the main CSS and the header/footer fragments. The Canadensys layout is defined by `/src/main/webapp/decorators/layout.ftl`. This layout is used to render all the pages (except one error page). 

To avoid any conflicts with future pulls to the Explorer code that may overwrite a customized layout, create a layout and all new template files in a separate folder. Then, refer to this folder by changing the layout used in `/src/main/webapp/WEB-INF/sitemesh3.xml`.

For informational purposes, [sitemesh3](https://github.com/sitemesh/sitemesh3) is used to apply the template to all dynamically generated pages.

## Theme
The headers and footer fragments and their associated text are packaged in a library called [canadensys-web-theme](https://github.com/Canadensys/canadensys-web-theme). This library is 'merged' with the Explorer at compile time. To customize the Explorer, you need to create your own header and footer fragments. We suggested you to start from our theme.
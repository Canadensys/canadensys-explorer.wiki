To set a custom look and feel to the Explorer, you need to define a page layout based on `/src/main/webapp/decorators/layout.ftl`.

In the current Explorer, this layout is used to render all the pages (except one error page). This layout allows the addition of custom CSS as well as header and footer fragments.

The Canadensys theme has possible options for customizing the look and feel:
https://github.com/Canadensys/canadensys-web-theme

To avoid any conflicts with future pulls to the Explorer code that may overwrite a customized layout, create a layout and all new template files in a separate folder. Then, refer to this folder by changing the layout used in `/src/main/webapp/WEB-INF/sitemesh3.xml`.
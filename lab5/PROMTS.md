# декларація використання ші

Ші було використано для:

1. фінальної компановки готового plantuml для кращої читабельності (що тим не менш не вирішило всі проблеми)

промт: {текст .puml-а} як зробити щоб групи знаходились одна над іншою? рендер виглядає дивно

2. хтмл рендеру.

промт: {текст .puml-а} take this plant uml component diagram and generate an html-based render of it. you cannot use any tool that parses puml and renders automatically, you need to create the layout, create every component and connection as html elements. The key is it needs to be readable, and all the elements of a component diagram need to be intact (the icon on top right of the component, lollipop syntax, connections to lollipop, packages (groups) etc). aim for top to down layout: UI group goes on top, the lollipop for rest api is below it, futher below is API etc. make it so when mouse is pointed on a component, only the connections that have to do with this component are displayed. make it possible to move and zoom

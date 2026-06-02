# Xpath et CSS Selector

### Xpath

    XPath = //tagname[@Attribute=’Value’]

- // :          désigne le nœud courant
- tagname :     désigne le tagname du nœud courant
- @ :           est l'attribut Select
- Attribute :   désigne l'attribut du nœud
- Value :       désigne la valeur de l'attribut choisi

##### Xpath : recherche d 'un element contenant du text.

Text match

    //button[text()="Submit"]  

Text match (substring)  

    //button[contains(text(),"Go")]

  
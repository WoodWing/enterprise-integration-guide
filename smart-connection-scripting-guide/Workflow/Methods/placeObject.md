---
layout: chapter
title: placeObject
sortid: 102
permalink: 1175-placeObject
---

## Syntax

![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesign.png %}) ![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesignserver.png %})

```javascript
Workflow.placeObject(id, where, position);
```

### Parameters

**id** _String_

The object’s id.

**where** _Page or Spread_

The page or spread to place the article on.

**position** _Array of 2 Units_

The left top starting point used for placing the article’s template, in the form (top, left). The origin of the place is the top left corner of the page or spread object given.

**Return value** _Array of PageItem_

The array of PageItem objects that were placed on the layout. InDesign and InDesign Server return the same page items: one frame for each placed component of the article.

## Description

The `placeObject()` method places a Studio Server article on the active layer of the layout. The layout must be saved in Studio Server.

The `position` parameter defines the offset from the top-left corner of the given page or spread, in the form `[top, left]`.

When the article contains template information (an article created from an article template), all its components are placed and keep their positions relative to each other, as defined in the article template. A single-component article without template information is placed as one frame.

The user must be logged in to Studio Server before calling this method. Throws an exception in case of an error, for example:

| Error message                                                            | Cause                                       |
| ------------------------------------------------------------------------ | ------------------------------------------- |
| The operation could not be completed because the user is not logged in. | The user is not logged in to Studio Server. |
| The document needs to be saved first.                                    | The layout is not saved in Studio Server.   |
| Cannot place this type of object                                         | The object is not an article.               |

Other errors give a general error message. When placing fails, the layout is not changed.

## Examples

**Place an article on the first page**

```javascript
// Place the article with id "1234" on the first page at position top=30, left=30.
var doc = app.activeDocument;
var page = doc.pages.item(0);
try {
  var placed = doc.entWorkflow.placeObject("1234", page, [30, 30]);
  alert("Placed " + placed.length + " page item(s).");
} catch (e) {
  alert("Place failed: " + e.message);
}
```

**Place an article on the first spread**

```javascript
// Place the article at the zero point of the first spread.
var doc = app.activeDocument;
var spread = doc.spreads.item(0);
var placed = doc.entWorkflow.placeObject("1234", spread, [0, 0]);
```

**Place an article in InDesign Server**

```javascript
// Open layout "5678", place article "1234" on its first page and check the layout in.
var doc = app.openObject("5678", true);
try {
  var placed = doc.entWorkflow.placeObject("1234", doc.pages.item(0), [30, 30]);
  doc.entWorkflow.checkIn();
  placed.length + " page item(s) placed";
} catch (e) {
  doc.entWorkflow.abortCheckOut();
  "Place failed: " + e.message;
}
```

## Supported versions

| Adobe Version | Supported |
| ------------- | --------- |
| 2023          | ✔         |
| 2024          | ✔         |
| 2025          | ✔         |
| 2026          | ✔         |

## See also

- [PageItem.placeObject](../../PageItem/Methods/placeObject.md)
- [beforePlace](../../z1-ScriptingEvents/beforePlace.md)
- [afterPlace](../../z1-ScriptingEvents/afterPlace.md)
- [entWorkflow](../../Document/Properties/entWorkflow.md)

---
layout: chapter
title: afterDetachArticle
sortid: 117
permalink: 1181-afterDetachArticle
---

## When

After detaching an article from a layout. When several articles are detached at once, the event is broadcasted once
for each detached article.

## Where

![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesign.png %}) ![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesignserver.png %})

## Arguments in

| Key     | Description                                     |
| ------- | ----------------------------------------------- |
| Core_ID | The object ID of the article that was detached. |

## Arguments out

n/a

## Notes

This event is broadcasted when an article is detached with:

- The Detach Article action.
- The [ManagedArticle.detach()](../ManagedArticle/Methods/detach.md) scripting method.

It is not broadcasted when:

- The article is detached by deleting it from the layout.
- Frames or components are detached with [ManagedArticle.detachFrame()](../ManagedArticle/Methods/detachFrame.md),
  [ManagedArticle.detachComponent()](../ManagedArticle/Methods/detachComponent.md) or the Detach and Delete Component
  From Article action. The article stays linked to Studio Server in these cases.
- The detach did not succeed.

## Examples

**Using afterDetachArticle**

```javascript
var msg = "Detached article ID: " + app.scriptArgs.get("Core_ID");
alert(msg);
```

## Supported versions

| Adobe Version | Supported |
| ------------- | --------- |
| 2023          | ✔         |
| 2024          | ✔         |
| 2025          | ✔         |
| 2026          | ✔         |

## See also

- [Scripting Events](./index.md)
- [beforeDetachArticle](./beforeDetachArticle.md)
- [ManagedArticle.detach()](../ManagedArticle/Methods/detach.md)

---
layout: chapter
title: replaceEnterpriseFile
sortid: 106
permalink: 1273-replaceEnterpriseFile
deprecated: true
---

<div class="ww-deprecated-note" markdown="1">
{% include deprecated-icon.html %} **Deprecated:** the `replaceEnterpriseFile()` method is deprecated since Studio for InDesign 21.1.2 for InDesign 2026. Use [replaceStudioFile](./replaceStudioFile.md) instead, which behaves the same.
</div>

## Syntax

![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesign.png %}) ![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesignserver.png %})

```javascript
Workflow.replaceEnterpriseFile(id);
```

### Parameters

**id** _string_

The object ID of the Studio Server layout whose file should be replaced.

**Return value**

The `replaceEnterpriseFile()` method does not return a value.

## Description

The `replaceEnterpriseFile()` method replaces the cached file of the Studio Server layout identified by `id` with the document. See [replaceStudioFile](./replaceStudioFile.md) for a full description.

The user must be logged in to Studio Server before calling this method. Throws an exception in case of an error.

## Examples

**Replace the cached file of a Studio Server layout**

```javascript
// Replace the Enterprise file of object "1234" with the current document's file.
try {
  app.activeDocument.entWorkflow.replaceEnterpriseFile("1234");
  alert("Enterprise file replaced successfully.");
} catch (e) {
  alert("Replace failed: " + e.message);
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

- [replaceStudioFile](./replaceStudioFile.md)
- [entWorkflow](../../Document/Properties/entWorkflow.md)

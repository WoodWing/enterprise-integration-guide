---
layout: chapter
title: replaceStudioFile
sortid: 107
permalink: 1408-replaceStudioFile
---

## Syntax

![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesign.png %}) ![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesignserver.png %})

```javascript
Workflow.replaceStudioFile(id);
```

### Parameters

**id** _string_

The object ID of the Studio Server layout whose file should be replaced.

**Return value**

The `replaceStudioFile()` method does not return a value.

## Description

The `replaceStudioFile()` method replaces the cached file of the Studio Server layout identified by `id` with the document. The document is saved to the location of that layout in the local file cache of the Studio Server plug-ins, overwriting the cached copy of the layout and receives the metadata of that layout. After the call the document refers to the file in the local file cache.

The document does not need to have been saved before. The method does not check out, lock or upload anything on Studio Server.

The method replaces the deprecated [replaceEnterpriseFile](./replaceEnterpriseFile.md) method and behaves the same.

The user must be logged in to Studio Server before calling this method. Throws an exception in case of an error, for example:

| Error message                                                            | Cause                                                                |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| The operation could not be completed because the user is not logged in. | The user is not logged in to Studio Server.                          |
| The object could not be found.                                           | No object with the given ID exists, or its metadata is not complete. |
| Failed to save the document.                                             | The document could not be saved to the local file cache.            |

## Examples

**Replace the cached file of a Studio Server layout**

```javascript
// Replace the Studio file of object "1234" with the current document's file.
try {
  app.activeDocument.entWorkflow.replaceStudioFile("1234");
  alert("Studio file replaced successfully.");
} catch (e) {
  alert("Replace failed: " + e.message);
}
```

## Supported versions

| Adobe Version  | Supported |
| -------------- | --------- |
| 2023           |           |
| 2024           |           |
| 2025           |           |
| 2026 (v21.1.2) | ✔         |

## See also

- [replaceEnterpriseFile](./replaceEnterpriseFile.md)
- [entWorkflow](../../Document/Properties/entWorkflow.md)

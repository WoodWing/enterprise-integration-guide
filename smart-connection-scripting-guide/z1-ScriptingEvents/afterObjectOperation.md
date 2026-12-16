---
layout: chapter
title: afterObjectOperation
sortid: 122
permalink: 1250-afterObjectOperation
---

## When

Triggered after an Object Operation on a layout has been handled successfully.

Object Operations are processed when a layout is opened in InDesign or InDesign Server. This also includes opening a
layout in read-only mode on InDesign Server to generate previews for the Print Editor.
Studio for InDesign and InCopy handles an Object Operation by executing a script named after the operation type, such
as AutomatedPrintWorkflow.jsx.
Immediately after the script completes successfully, the afterObjectOperation event is triggered.
If multiple Object Operations are processed, the event is triggered separately for each operation. If an event script
named afterObjectOperation exists, it is executed for each successfully completed Object Operation, with the arguments
listed below.

## Where

![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesign.png %}) ![]({{ site.baseurl }}{% link smart-connection-scripting-guide/images/indesignserver.png %})

## Arguments in

| Key                                | Description                                                                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------------------- |
| documentId                         | The object ID of the layout.                                                                        |
| id                                 | The ID of the Object Operation.                                                                     |
| name                               | The name of the Object Operation, for example _PlaceDossier_.                                       |
| type                               | The type of the Object Operation, for example _AutomatedPrintWorkflow_.                             |
| _parameter name_<sup>①</sup>       | One argument for each parameter of the Object Operation, with the value of that parameter.          |

① Notes about the parameters of the Object Operation:
* Which parameters are available depends on the Object Operation, for example _DossierId_, _EditionId_,
  _InDesignArticleId_, _ArticleId_, _ElementId_, _ImageId_ or _SplineId_.
* These are the same arguments as passed to the script that handled the Object Operation, plus the _type_ argument.
* A parameter with the name _documentId_, _id_ or _name_ overrides the argument with that name.
* The _type_ argument overrides a parameter with the name _type_.

## Arguments out

n/a

## Notes

The event is not triggered when:

- There is no script for the type of the Object Operation.
- The script for the type of the Object Operation failed, because the operation did not take place.
- The Object Operation is skipped while generating a preview, because the frame it targets is not on one of the spreads
  in the preview.
- The Object Operation was already handled before.
- The layout is opened read-only, except when it is opened to generate a preview.

Object Operations are not handled in InCopy, so the event is not triggered there.

The event is also triggered while generating a preview. The script runs once for every Object Operation, so keep it
fast to prevent slowing down opening layouts and generating previews.

An error in the afterObjectOperation script does not stop the handling of the next Object Operation or the opening of
the layout.

On InDesign Server, a message is shown in the console when the afterObjectOperation script starts and when it ends.

For more information about Object Operations, see
[Automated Print Workflow](../../web-services-guide/ent-in-action/automated-print-workflow.md) in the Web Services guide.

## Examples

**Using afterObjectOperation**

```javascript
// afterObjectOperation.jsx - runs after each handled Object Operation

// Alerts are not possible on InDesign Server, so write to its console instead.
function report( message ) {
	if( app.name.indexOf( "Server" ) >= 0 ) {
		app.consoleout( message );
	} else {
		alert( message );
	}
}

function afterObjectOperation() {
	var operationType = app.scriptArgs.get( "type" );
	var operationName = app.scriptArgs.get( "name" );
	var message = "Object Operation [" + operationType + ":" + operationName + "]\n";
	message += "Layout ID = [" + app.scriptArgs.get( "documentId" ) + "]\n";
	message += "Operation ID = [" + app.scriptArgs.get( "id" ) + "]\n";

	if( operationName === "PlaceImage" ) {
		message += "ImageId = [" + app.scriptArgs.get( "ImageId" ) + "]\n";
		message += "SplineId = [" + app.scriptArgs.get( "SplineId" ) + "]\n";
	} else if( operationName === "PlaceArticleElement" ) {
		message += "ArticleId = [" + app.scriptArgs.get( "ArticleId" ) + "]\n";
		message += "ElementId = [" + app.scriptArgs.get( "ElementId" ) + "]\n";
		message += "SplineId = [" + app.scriptArgs.get( "SplineId" ) + "]\n";
	}
	report( message );
}

afterObjectOperation();
```

## Supported versions

| Adobe Version  | Supported |
| -------------- | --------- |
| 2023           |           |
| 2024           |           |
| 2025           |           |
| 2026 (v21.1.1) | ✔         |

## See also

- [Scripting Events](./index.md)
- [Automated Print Workflow](../../web-services-guide/ent-in-action/automated-print-workflow.md)

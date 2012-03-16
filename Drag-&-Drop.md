This document explains how Drag & Drop works in XWT, and which methods and events are involved.

## Starting a drag operation automatically

A widget can be configured as a drag source, so XWT will start a drag operation when the user clicks and drags on the widget.

<table>
<tr>
<td></td>
<td>Drag Source</td>
</tr>
<tr>
<td valign="top">1</td>
<td>
<p>The source calls <b>Widget.SetDragSource</b>, which sets a widget as an automatic drag source. For example:</p>
<p><pre>
someWidget.SetDragSource (TransferDataType.Text);
</pre></p>
</td>
</tr>
<tr>
<td valign="top">2</td>
<td>
<p>When the user clicks and drags on the widget the <b>DragStarted</b> is fired on the widget. The drag operation can be set up in the handler for the event. For example:</p>

<p><pre>
someWidget.SetDragSource (TransferDataType.Text);
someWidget.DragStarted += delegate (object sender, DragStartedEventArgs args) {
    var dragOper = args.DragOperation;
    dragOper.Data.AddValue ("Hi there!");
    var img = Image.FromResource (GetType(), "someNiceIcon.png");
    dragOper.SetDragImage (img, 0, 0);
    dragOper.AllowedActions = DragDropAction.All;
}
</pre></p>

</td>
</tr>
</table>

## Starting a drag operation manually

This procedure is useful when you want to have more control on when and how a drag operation is started.

<table>
<tr>
<td></td>
<td>Drag Source</td>
</tr>
<tr>
<td valign="top">1</td>
<td>
<p>The source calls <b>Widget.CreateDragOperation</b> to start a new drag operation. This method returns a DragOperation object which can be used to set the data to be dragged, and the drag icon to be used. For example:</p>

<p><pre>
var dragOper = someWidget.CreateDragOperation ();
dragOper.Data.AddValue ("Hi there!");
var img = Image.FromResource (GetType(), "someNiceIcon.png");
dragOper.SetDragImage (img, 0, 0);
dragOper.AllowedActions = DragDropAction.All;
dragOper.Start ();
</pre></p>
</tr>
</table>

## Dragging over a target

This sequence starts when the users moves the mouse over a widget while dragging.

<table>
<tr>
<td></td>
<td>Drag Source</td>
<td>Drop Target</td>
</tr>
<tr>
<td valign="top">1</td>
<td></td>
<td>
<p>The <b>DragOverCheck</b> is raised.</p>

<p>The handler of the event can specify in AllowedAction which drop operations are supported, or None if drop is not supported. If AllowedAction is set to something other than Default the mouse cursor is updated to reflect the new state and the sequence ends here (DragOver won't be raised in this case)</p>

</td>
</tr>

<tr>
<td valign="top">2</td>
<td>
If the <b>DragOver</b> event is subscribed in the target, XWT retrieves the data from the source. If the <b>DataRequestCallback</b> was set in the drag data source, it will be invoked now.
</td>
<td>
</td>
</tr>

<tr>
<td valign="top">3</td>
<td>
</td>
<td>
<p>The <b>DragOver</b> event is raised.</p>

<p>The handler of the event must specify in AllowedAction which drop operations are supported, or None if drop is not supported. The mouse cursor is updated to reflect the new state.</p>
</td>
</tr>

<tr>
<td valign="top">4</td>
<td>
</td>
<td>
At any point of the sequence, if the mouse is moved outside of the widget the <b>DragLeave</b> event is raised.
</td>
</tr>
</table>

## Dropping

<p>This sequence starts when the user releases the mouse button while over the target widget.</p>

<table>
<tr>
<td></td>
<td>Drag Source</td>
<td>Drop Target</td>
</tr>

<tr>
<td valign="top">2</td>
<td>
XWT retrieves the drag data from the source. If the <b>DataRequestCallback</b> was set in the drag data source, it will be invoked now. All this is only done if the data was not already retrieved in a DragOver event.
</td>
<td>
</td>
</tr>

<tr>
<td valign="top">3</td>
<td></td>
<td>
<p>The <b>DragDrop</b> event is raised.</p>
<p>The handler must set the <b>Success</b> property to True if the drop operation was successfully completed.</p>
</td>
</tr>

<tr>
<td valign="top">4</td>
<td>
<p>The <b>Finished</b> event is raised in the source drag operation object.</p>
<p>The <b>DeleteSource</b> property of the event arguments is set to True if the drag operation was a <b>Move</b>.
</td>
<td>
</td>
</tr>
</table>
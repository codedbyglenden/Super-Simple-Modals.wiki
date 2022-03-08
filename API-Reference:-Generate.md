The generate function is used to, you guessed it, generate a modal & display it on the page. Under the hood it also handles bindings to remove the modal, as well as how to proceed in the event of a confirm button click. 

Below is the current table of contents for the generate function.

<table>
    <thead>
        <tr>
            <th>Key</th>
            <th>Description</th>
            <th>Type</th>
            <th>Default value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>title</td>
            <td>This is the text that displays at the top of the modal in a h3 tag.</td>
            <td>string</td>
            <td>''</td>
        </tr>
        <tr>
            <td>description</td>
            <td>Provides a short description as to what you want the user to accomplish in this modal, output in p tags.</td>
            <td>string</td>
            <td>''</td>
        </tr>
        <tr>
            <td>removeText</td>
            <td>The button text assigned to the cancel, or fail state button, the user will click this when they just want to close the modal.</td>
            <td>string</td>
            <td>'Cancel'</td>
        </tr>
        <tr>
            <td>addText</td>
            <td>The button text assigned to the approve action, or the action used when the user agrees with the statements in the modal.</td>
            <td>string</td>
            <td>''</td>
        </tr>
        <tr>
            <td>mainContent</td>
            <td>This key is free text, you may wish to add form elements here, that you can then go on to make use of in the callback function.</td>
            <td>string</td>
            <td>''</td>
        </tr>
        <tr>
            <td>callback</td>
            <td>The name of the function you wish to run when the user clicks the approve button.</td>
            <td>method</td>
            <td>null</td>
        </tr>
        <tr>
            <td>params</td>
            <td>This is an object of parameters you wish to provide to the callback function.</td>
            <td>object</td>
            <td>{}</td>
        </tr>
        <tr>
            <td>initiatorButton</td>
            <td>The DOM node of the button clicked in-order to open the modal, used by the remove method to return focus to the button the user originally clicked to open the modal.</td>
            <td>Dom Node</td>
            <td>null</td>
        </tr>
    </tbody>
</table>
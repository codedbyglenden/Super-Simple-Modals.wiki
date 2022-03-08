`initiateFocusTrap` is a helpful method, that you may wish to make use of outside of your modal. It allows you to restrict the users keyboard navigation to only the children of a specific DOM node. This is helpful when you want the user to focus on a specific set of information in-order to make a decision.

In the case of a modal, it would be pretty useless if the user is navigating by keyboard, and we allow them to interact with elements that are not even relevant to the action required in the modal.

initiateFocusTrap takes one parameter which is the id of the parent element you wish to trap the user inside of.

<table>
    <thead>
        <tr>
            <th>parameter name</th>
            <th>Description</th>
            <th>Type</th>
            <th>Default value</th>
        </tr>
    </thead>
    <tbody>
         <tr>
            <td>parentId</td>
            <td>The id of the DOM element you wish to trap the users focus inside of.</td>
            <td>string</td>
            <td>null</td>
        </tr>
</tbody>
</table>
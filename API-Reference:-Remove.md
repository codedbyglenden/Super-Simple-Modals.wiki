Due to the obscure naming convention it might be confusing as to what this method does. Rest assured, this page will help you out. The `remove` method, deletes the modal from the DOM. It only takes one parameter, which is the DOM Node that you want to return the focus to once the modal is removed. As per accessibility guidelines, this should be the button used to open the modal in the first place.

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
            <td>initiatorButton</td>
            <td>The DOM node you wish to focus, once the modal is removed.</td>
            <td>false or DOM Node</td>
            <td>false</td>
        </tr>
</tbody>
</table>
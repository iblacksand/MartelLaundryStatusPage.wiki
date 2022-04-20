# Website-Server Communication

## Communication Codes

| Shortcode | Description                                                                                                                                           |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `amUser`  | Denotes the socket corresponds to a user on the website. Used as a "hello". Initialize the user with starting information. Sent from client to server |
| `updateClient`  | Updates all of the clients with the new information. Packet is JSON with information to fill the tables on client-side                                |

## Information Transferred

<table>
<tr>
    <td> Name
    <td> Data Stored
<tr>
    <td> washerTable
	<td> A string containing the html code for the table of washer data
<tr>
	<td> availableWashers
	<td> The number of available washers (int)
<tr>
	<td> nextWasher
	<td> Amount of time in minutes until the next washer is available (int)
<tr>
	<td> dryerTable
	<td> A string containing the html code for the table of dryer data
<tr>
	<td> availableDryers
	<td> The number of available dryers (int)
<tr>
	<td> nextDryer
	<td> Amount of time in minutes until the next dryer is available (int)
</table>

## Examples

### Transmitting

From [Server.js](https://github.com/iblacksand/MartelLaundryStatusPage/blob/master/server.js#L33)

```javascript
socket.emit('updateClient', {washerTable: generateWasherTables(), dryerTable: generateDryerTables(), availableWashers: availableWashers, nextWasher: nextWasher, availableDryers: availableDryers, nextDryer: nextDryer}); // Send the data to the client
});
```

### Receiving

From [StatusPage.js](https://github.com/iblacksand/MartelLaundryStatusPage/blob/master/js/StatusPage.js#L3)

```javascript
socket.on('updateClient', (data) => { // base function to update tables
    $("#wa-av").html(data.availableWashers);
    $("#wa-next").html(data.nextWasher + ' min');
    $("#washer-table-body").html(data.washerTable);
    $("#dy-av").html(data.availableDryers);
    $("#dy-next").html(data.nextDryer + ' min');
    $("#dryer-table-body").html(data.dryerTable);
})  
```


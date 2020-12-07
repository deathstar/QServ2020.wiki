Here is a way of using sauertracker.net to display information about a server on a website. "<?php echo $_SERVER['REMOTE_ADDR']; ?" gets the external dynamic IP of the machine the website is on (you can replace it with the Sauerbraten server IP if it is static, or hosted elsewhere), and 12345 is the serverport. 

```
<div class="serverinfo"></div>
    			<script>
    				$.getJSON('https://sauertracker.net/api/v2/server/<?php echo $_SERVER['REMOTE_ADDR']; ?>/12345', function(data) { 
        				var text = `Clients: ${data.clients}
        				<br>Mastermode: ${data.masterMode}
        				<br>Mode: ${data.gameMode} 
        				<br>Map: ${data.mapName} 
        				<br>Time left: ${data.timeLeftString}<hr>`
        				$(".serverinfo").html(text);
        		
        				for (i in data.players) {
    						$("body").append("&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &bull; Name: " + data.players[i].name 
    						+ ", Frags: " + data.players[i].frags 
    						+ ", Deaths: " + data.players[i].deaths 
    						+ ", Teamkills: " + data.players[i].tks
    						+ ", KPD: " + data.players[i].kpd
    						+ ", Accuracy: " + data.players[i].acc + "%"
    						+ ", Flags: " + data.players[i].flags
    						+ ", Team: " + data.players[i].team
    						+ ", Country: " + data.players[i].countryName
    						+ ", Ping: " + data.players[i].ping
    						+ "&nbsp;&nbsp;<a href='https://sauertracker.net/players' id='gotoClientStats' target='_blank'> See More Stats</a>"
    						+ "<br><hr>");
    						document.getElementById("gotoClientStats").href = "https://sauertracker.net/players/find?name=" + data.players[i].name;
						}
						for (i in data.teams) {
							$("body").append("&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Team: " + data.teams[i].name
							+ ", Score: " + data.teams[i].score+"<br><br>");
						}
    			});
    			</script>
            	</div>    
```  
Add any useful commands and best practices here.  For things that require a longer description consider creating a separate page.

### Backup server's floorplan

Run this to take a snapshot of the floorplan (remember anyone can edit it) through the HTTP API:
```shell
$ wget http://server-address:8000/api/floorplan.json
```

If running locally on the server you can use `http://localhost:8000/...`

### Restore floorplan from backup

```shell
$ curl -X POST --header "Content-Type: application/json" -d @floorplan.json http://server-address:8000/api/floorplan.json
```

### Wipe the database clean

Start with an empty floorplan, no console logs or sensor logs.  Be careful.
```shell
$ rm sensorino.db
```
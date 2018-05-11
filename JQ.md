

#### From a file
```sh
~$ jq '.[] | .body.pick_list_id' DE.ZALANDO.LOGISTICS.ALE.OUTBOUND_PROCESS_CREATION_ERROR.ver_1\#0-BEGIN.json | pbcopy
```
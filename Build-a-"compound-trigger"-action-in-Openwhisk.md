This article is about how to develop a “compound trigger” container that handles receiving multiple triggers (e.g. from git webhooks, or alarms), waiting for all to arrive, and push a file to fire a trigger when all arrive. If you have not installed alarm package, visit this tutorial: https://github.com/FLARE-forecast/FLARE/wiki/Install-alarm-package-in-Openwhisk. 

!["Wait multiple triggers" action](https://github.com/Jyuqi/FLARE_DEBUG_NODEJS/blob/master/functions/wait_triggers/wait_multiple_triggers.png)

The "Wait multiple triggers" action also interact with our gitlab server. Once it receives a trigger, it will update the "state.json" file in the gitlab server. For example, if the action is fired by a alarm trigger, it will update the "alarm" field from false to true. 

## Step 1: Build the wait_triggers container using the source code below and create the corresponding action. 

Source code: https://github.com/Jyuqi/FLARE_DEBUG_NODEJS/tree/master/functions/wait_triggers.
To build the `wait_trigger` image, you need to build the `flare-download-noaa` image first: https://github.com/FLARE-forecast/FLARE-containers/tree/flare-download-noaa. Also, go through this article and now you have the `pushtest` action prepared: https://github.com/FLARE-forecast/FLARE/wiki/Openwhisk-invoke-FLARE-container.

```sh
$ docker build -t [dockerhub_username]/wait_triggers .
$ docker push [dockerhub_username]/wait_triggers
$ wsk -i action create wait_triggers --docker [dockerhub_username]/wait_triggers
```

## Step 2: Combine `pushtest` action and `wait_triggers` action as a action sequence. 

When it collects all the triggers needed and the output for the next action, it will return success so the next action -- wait_triggers can be invoked. Otherwise it will return error and block the next action. The payload for the wait_triggers is stored in the "output" field.

```sh
$ wsk -i action create mySequence --sequence wait_triggers,pushtest
```

## Step 3: Ready to work!

The payload.json file format for pushtest should be as below. It's consistent with this article: https://github.com/FLARE-forecast/FLARE/wiki/Openwhisk-invoke-FLARE-container. 

```json
{
    "type": "payload",
    "lake": "fcre",
    "gitlab_server": "[ip address of cibr-flare3]",
    "gitlab_port": "2289",
    "username": "acis",
    "lake_name": "fcre",
    "container_name": "flare-download-noaa",
    "ssh_key": ["-----BEGIN RSA PRIVATE KEY-----", "MIIJJwIBAAKCAgEAwUcArjhUsg5IgN0lKUgaSB2yomKJjhTLupTj+aPpttC2ILsP", "...", "-----END RSA PRIVATE KEY-----"]
}

```
To send payload for pushtest,
```sh
$ wsk -i action invoke mySequence --param-file payload.json
```

The alarm_payload.json file format for alarm trigger (or the webhook_payload.json file format) should be as below. Remember to include trigger_payload in the header and modify the type field because we use a trigger to invoke action instead of invoking directly.

```json
{
    "trigger_payload":{
        "type": "alarm/webhook",
        "lake": "fcre",
        "gitlab_server": "[ip address of cibr-flare3]",
        "gitlab_port": "2289",
        "username": "acis",
        "lake_name": "fcre",
        "container_name": "triggers_state",
        "ssh_key": ["-----BEGIN RSA PRIVATE KEY-----", "MIIEowIBAAKCAQEA0aUvWehr4Dv/4doqdXaG7XbNBFkCjzr5C2LJetphon1mPUJK", "...", "-----END RSA PRIVATE KEY-----"]
    }
}
```
To trigger the action sequence, use following wsk CLI:
```sh
$ wsk -i trigger create everyEightSeconds --feed /whisk.system/alarms/alarm -p cron "*/8 * * * * *"  --param-file alarm_payload.json
$ wsk -i rule create alarm_trigger_rule everyEightSeconds mySequence
```

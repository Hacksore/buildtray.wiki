This will guide you in setting up the project to run it locally.

Prequeuistes
* At least 69 IQ
* Node
* Firebase + CLI
* Cloudflare Account + cloudflared
* GitHub App

#### Node
You need at least node v14 and npm v7.

#### Firebase + CLI
Create a new firebase project for this if you want to deploy to your own environment otherwise just continue on for local setup.
You'll need to install the latest firebase cli `npm i -g firebase-tools`.

Create a file in `apps/api` called `.runtimeconfig.json`. Add this payload to the file updating the secret with whatever you want.

```json
{
  "github": {
    "webhook": {
      "secret": "iiketurtles"
    }
  }
}
```

If you want to deploy your function then you'll need to set your remote config via this command.
`firebase functions:config:set github.webhook.secret="iiketurtles"`

#### Cloudflare
**Note: you can choose to use something else like ngrok but cloudflare tunnels are much better for long-term development.**

Setup the cloudflared cli on your system, follow [their docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/installation/).

If you are creating a tunnel for the first time use the following strategy.
```
# create the tunnel
cloudflared tunnel create buildtray

# add DNS route to the tunnel
cloudflared tunnel route dns buildtray <your sick domain>
```

If you have already set up a tunnel and it exists on your account you can pull down the config with the following command.
```
# if you are using another machine you will want to fetch the existing info - use "cloudflared tunnel list" to get the uuid
cloudflared tunnel token --cred-file $HOME/.cloudflared/<uuid of tunnel>.json <tunnelName>
```

#### Github App
Navigate to the [Github developer page](https://github.com/settings/apps)
Click "New GitHub App"
Configure your "Webhook URL" based on the tunnel URL we setup previously
`<myTunnelUrl>/buildtray/us-central1/server/v1/webhook`

<img width="748" alt="image" src="https://user-images.githubusercontent.com/996134/170726563-bf719b44-fab8-4b32-aa61-0167907ea27a.png">

Next important one is the signing secret which we created in the first base step
<img width="702" alt="image" src="https://user-images.githubusercontent.com/996134/170727337-4114d148-7248-4c2b-a2db-60f97dd70626.png">

Also, make sure to enable the permissions for webhooks as well under the Permissions & events tab on the app settings.

![image](https://user-images.githubusercontent.com/996134/170879321-23c0778a-9414-46e8-a790-bde456ab9d2b.png)

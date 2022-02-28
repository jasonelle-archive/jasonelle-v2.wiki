This is a simple example on how to change the Tabbar numbers using the WebView buttons.

## Create a WebView

Saved inside the project.

- `app.html`

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
    <button onClick="increaseBadge()">Increase Badge</button>
    <button onClick="resetBadge()">Reset Badge</button>
</body>
</html>
```

## Add to custom.js

```js
// This file is appended on each request for $webcontainer.
const increaseBadge = () => {
    $agent.logger.log("Increase");
    $agent.trigger("increase_badge");
};

const resetBadge = () => {
    $agent.logger.log("Reset");
    $agent.trigger("reset_badge");
};
```

## Prepare the app.json

```json
{
    "$jason": {
        "head": {
            "actions": {
                "$load": {
                    "type": "$set",
                    "options": {
                        "badge": null
                    },
                    "success": {
                        "type": "$render"
                    }
                },
                "increase_badge": {
                    "type": "$set",
                    "options": {
                        "badge": "{{(parseInt($get.badge) || 0) + 1}}"
                    },
                    "success": {
                        "type": "$render"
                    }
                },
                "reset_badge": {
                    "type": "$set",
                    "options": {
                        "badge": null
                    },
                    "success": {
                        "type": "$render"
                    }
                }
            },
            "templates": {
                "body": {
                    "background": {
                        "type": "html",
                        "url": "file://app.html",
                        "style": {
                            "background": "#ffffff",
                            "progress": "rgba(0,0,0,0)"
                        },
                        "action": {
                            "type": "$default"
                        }
                    },
                    "footer": {
                        "tabs": {
                            "style": {
                                "background": "rgba(255,255,255,0.8)",
                                "color:disabled": "#cecece",
                                "color": "#009efa"
                            },
                            "items": [{
                                "image": "https://raw.githubusercontent.com/Jasonette/Twitter-UI-example/master/images/home.png",
                                "text": "Home",
                                "style": {
                                    "height": "21"
                                },
                                "url": "file://hello.json"
                            }, {
                                "image": "https://raw.githubusercontent.com/Jasonette/Twitter-UI-example/master/images/notifications.png",
                                "text": "Notifications",
                                "style": {
                                    "height": "21"
                                },
                                "badge": "{{$get.badge || ''}}",
                                "url": "file://hello.json"
                            }]
                        }
                    }
                }
            }
        }
    }
}
```
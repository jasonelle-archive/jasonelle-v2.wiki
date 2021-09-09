## With Timer

If you want a splash screen before loading your website you can use this json.

You can alter the seconds it will show here:

```json
"type": "$timer.start",
                        "options": {
                            "interval": "15",
```

and modify the image it will show here

```json

{
                                    "type": "image",
                                    "url": "file://loading.gif",
                                    "style": {
                                        "top": "50%-80",
                                        "left": "43%",
                                        "align": "center",
                                        "width": "50"
                                    }
                                }
```

This is the content you have to put in your local json.


```json
{
    "$jason": {
        "head": {
            "title": "Splash Screen",
            "actions": {
                "$load": {
                    "type": "$set",
                    "options": {
                        "counter": "0"
                    },
                    "success": {
                        "type": "$timer.start",
                        "options": {
                            "interval": "15",
                            "name": "splash",
                            "repeats": "false",
                            "action": {
                                "trigger": "tick"
                            }
                        }
                    }
                },
                "tick": {
                    "type": "$set",
                    "options": {
                        "counter": "{{ $get.counter + 1 }}"
                    },
                    "success": {
                        "trigger": "{{ $get.counter > 1 ? 'show_app' : 'show_splash' }}"
                    }
                },
                "show_splash": {
                    "type": "$render"
                },
                "show_app": {
                    "type": "$timer.stop",
                    "options": {
                        "name": "splash"
                    },
                    "success": {
                        "type": "$set",
                        "options": {
                            "hideSplash": true
                        },
                        "success": {
                            "type": "$render"
                        }
                    }
                }
            },
            "templates": {
                "body": {
                    "header": {
                      "style": {
                          "background": "#ffffff"
                      },
                      "title": ""
                    },
                    "background": {
                        "type": "html",
                        "style": {
                            "background": "#ffffff",
                            "progress" : "rgba(0,0,0,0)"
                        },
                        "url": "https://www.google.com",
                        "action": {
                            "type": "$default"
                        }
                    },
                    "layers": [
                        {
                            "{{#if $get.hideSplash != true}}": [
                                {
                                    "type": "label",
                                    "text": "",
                                    "style": {
                                        "background": "#ffffff",
                                        "align": "center",
                                        "width": "100%"
                                    }
                                },
                                {
                                    "type": "image",
                                    "url": "file://loading.gif",
                                    "style": {
                                        "top": "50%-80",
                                        "left": "43%",
                                        "align": "center",
                                        "width": "50"
                                    }
                                }
                            ]
                        },
                        {
                            "{{#else}}": []
                        }
                    ]
                }
            }
        }
    }
}
```

## With HTML

You can also use an HTML view and agents to load the splash.

*splash.html*

This file will be loaded in the background as a splash screen.

```html
<html>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script>
    
        const sleep = (ms = 1000) => new Promise(resolve => setTimeout(resolve, ms));
        
        const loaded = async (params) => {
          // give a little time to show the splash
          await sleep(1000 * 2);
          $agent.trigger("router.home");
        };
    
    </script>
    <body style="background-color:#ffff3c">
        <h1>This is a Splash Screen</h1>
    </body>
</html>
```

*splash.json*

This file is the root view of the app. So it shows the splash html file.
It will make a request to the website to preload it, when ready it will trigger the `loaded` action to show the `app.json`

```json
{
    "$jason": {
        "head": {
            "title": "Splash Screen",
            "offline" : true,
            "actions": {
                "$load":{
                    "type": "$render",
                    "success": {
                        "type": "$network.request",
                        "options": {
                            "url": "http://google.com",
                            "data_type": "html"
                        },
                        "success": {
                            "type": "$agent.request",
                            "options": {
                                "id": "$webcontainer",
                                "method": "loaded",
                                "params": ["{{$jason}}"]
                            }
                        }
                    }
                },
                "router.home": {
                    "type": "$href",
                    "options": {
                        "url": "file://app.json",
                        "transition": "replace"
                    }
                }
            }
        },
        "body": {
            "background": {
                "type": "html",
                "url": "file://splash.html",
                "style": {
                    "progress": "rgba(0,0,0,0)"
                }
            }
        }
    }
}
```

*app.json*

This is your main app screen where the website is loaded.

```json
{
    "$jason": {
        "head": {
            "title": "Example",
            "description": "This example demostrate how to inject code inside a website and catch ahref links",
            "actions": {
                "$load": {
                    "type" : "$render"
                },
                "linkcatcher" : {
                    "type" : "$href",
                    "options" : {
                        "url" : "{{$jason.url}}",
                        "view": "web",
                        "transition": "modal"
                    }
                }
            },
            "templates": {
                "body": {
                    "background": {
                        "type": "html",
                        "url": "https://google.com/",
                        "action": {
                            "trigger": "linkcatcher"
                        },
                        "style": {
                            "progress": "rgba(0,0,0,0)"
                        }
                    }
                }
            }
        }
    }
}
```
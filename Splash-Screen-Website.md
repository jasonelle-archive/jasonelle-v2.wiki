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
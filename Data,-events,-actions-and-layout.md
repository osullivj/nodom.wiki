Data, events and actions are three key NoDOM organisational principles. Recall the NoDOM app loading process; once the wasm render engine has started it makes two WebSock requests. Firstly data, then layout. Consider the add_server example. For add_server, a minimal sample, data is a simple JSON object like so...

```
{
  "op1":2,
  "op2":3,
  "op1_plus_op2":5
}
```
...and layout looks like this...
```
[
    {
      "children": [
        {
          "cspec": {
            "cname": "op1",
            "step": 1
          },
          "rname": "InputInt"
        },
        {
          "cspec": {
            "cname": "op2",
            "step": 2
          },
          "rname": "InputInt"
        },
        {
          "cspec": {
            "cname": "op1_plus_op2",
            "flags": 512
          },
          "rname": "InputInt"
        },
      ],
      "cspec": {
        "menubar": "home_menu_bar",
        "title": "Server side addition",
        "title_font": "Arial",
        "window_flags": 1024
      },
      "rname": "Home"
    },
    {
      "rname": "LoadingModal",
      "widget_id": "menu_modal"
      "cspec": {
        "body_font": "CourierNew",
        "cname": "loading_message",
        "spinner_radius": 20,
        "spinner_thickness": 4,
        "title": "Menu modal...",
        "title_font": "Arial"
      },
    }
]
```

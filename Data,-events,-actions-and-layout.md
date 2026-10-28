### Data & layout
Data, events and actions are three key NoDOM organisational principles. Recall the NoDOM app loading process; once the wasm render engine has started it makes two WebSock requests. Firstly data, then layout. Consider the add_server example. For add_server, a minimal sample, data is a simple JSON object like so...

```
{
  "op1":2,
  "op2":3,
  "op1_plus_op2":5
}
```
...and layout looks like this (simplified)...
```
[
    {
      "rname": "Home"
      "cspec": {
        "title": "Server side addition",
        "title_font": "Arial"
      },
      "children": [
        {
          "rname": "InputInt"
          "cspec": {
            "cname": "op1",
            "step": 1
          }
        },
        {
          "rname": "InputInt"
          "cspec": {
            "cname": "op2",
            "step": 2
          }
        },
        {
          "rname": "InputInt"
          "cspec": {
            "cname": "op1_plus_op2",
            "flags": 512
          }
        }
      ]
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
      }
   }
]
```
Note how the three `InputInt` widgets all have `cspec:cname` referring to the data elements that the widgets edit. NoDOM expects data to be a JSON object, and it expects layout to be a JSON list. Layout is always and only ever a list of widgets. Group widgets, including `Home` can have children. That, in summary, is how NoDOM declares and connects widgets. However, there is much more than just raw layout and data to a functioning web app, and that's where events, actions, menus, functions, types and imports enter the picture.
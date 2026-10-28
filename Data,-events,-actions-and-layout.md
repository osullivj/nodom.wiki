### Data & Layout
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
Note how the three `InputInt` widgets all have `cspec:cname` referring to the data elements that the widgets edit. NoDOM expects data to be a JSON object, and it expects layout to be a JSON list. Layout is always and only ever a list of widgets. Group widgets, including `Home` can have children. That, in summary, is how NoDOM declares and connects widgets. However, there is much more than just raw layout and data to a functioning web app, and that's where , actions, events, menus, functions, types and imports enter the picture.

### Actions & Events
Actions and events are closely coupled. Consider this excerpt from the fin_server data section. Within data there are several reserved keywords: actions, menus, functions, types and imports. We should also mention entities here; an entity is the natural complement to an event. Specifically, an entity is an event source. In this case the entity is `DuckDB`, and the event is `Online`. The value assigned to `actions["DuckDB.Online"]` is a list of four actions.
```
"actions": {
    "DuckDB.Online": [
        {
            "ui_push": "instrument_loading_modal",
            "action": "Command",
            "query_id": "rebld_inst_tbl_qid",
            "cname": "rebld_inst_tbl_ckey",
        },
        {
            "ui_pop": "LoadingModal",
            "action": "Query",
            "query_id": "query_inst_tbl_qid",
            "cname": "query_inst_tbl_ckey",
        },
        {
            "action": "BatchRequest", 
            "query_id": "query_inst_tbl_qid"
        },
        {
            "action": "LiveRequest",
            "cname": "ticker_symbols"
        }
    ]
}
```
In the C++ source you'll find action reified as `struct NDAction`. An action has...

* `push_ui`: a unique `widget_id`
* `pop_ui`: `RenderMethod` of the widget we're popping eg `RenderCombo`
* `action`: `Command|Query|BatchRequest|FunctionSync|FunctionAsync|LiveRequest`
* `entity_id`: a `query_id` or function name
* `cname`: a cache name referring to an element in `data`
* `ctype`: the type of the element referred to by `cname`

In the `DuckDB.Online` example above we have an four step **action sequence**. Action sequences have implicit gating; which means that the next action in a sequence is not initiated until the prior action has completed. So in our example sequence that means step two (`action:Query`) will not execute until step one (`action:Command`) we've received a response with `nd_type:CommandResult`. So, to summarise, entities emit events which may trigger actions, which may trigger further events in turn.

### Menus & Functions
You won't be surprised to learn that menus generate `Menu` events. In the add_server example the main menubar is wired to perform increment and decrement functions by calling out to JS functions. Here is the entire data section from add_server, as opposed to the partial one at the top of the page...
```
ADDITION_DATA = dict(
    op1=2,
    op2=3,
    op1_plus_op2=5,
    loading_message=["Inc1 clicked"],
    menus=dict(
        home_menu_bar=["Inc", "Dec"],
        Inc=["Inc1", "Inc2"],
        Dec=["Dec1", "Dec2"],
    ),
    functions=["FInc1", "FInc2", "FDec1", "FDec2"],
    actions={
        "Inc1.Menu": [dict(
            action="FunctionSync",
            func_id="FInc1",
            cname="op1",
            ctype="cdInt")],
        "Inc2.Menu": [dict(
            action="FunctionSync",
            func_id="FInc2",
            cname="op1",
            ctype="cdInt")],
        "Dec1.Menu": [dict(
            action="FunctionAsync",
            func_id="FDec1",
            cname="op1",
            ctype="cdInt")],
        "Dec2.Menu": [dict(
            action="FunctionAsync",
            func_id="FDec2",
            cname="op1",
            ctype="cdInt")],
    },
)
```
In the `data` section above we define an action sequence for each of the four menu items we have spread across the two menus on the menubar. The JavaScript source for the four functions is in `src/web/incdec.js`. 

### Types and Imports
In many cases we can deduce the type of an element in `data` from context. Consider the `Combo` widget use of `cspec:cindex`, an index into the combo list. Obviously it must be an integer. What about a `data` element that is not referenced by any widget? In that scenario we introduce a `types` subsection in data...
```
"mem_edit_addr": 0,
"mem_edit_size": 0,
"mem_edit_text": "mem_edit_window_title",
"types": {
    "cdInt": ["mem_edit_size"],
    "cdStr": ["mem_edit_text"],
    "cdPtr": ["mem_edit_addr"]
}
```
The MemoryEditor widget needs three pieces of information: a title, an address, and a size. And it accesses those values via address cspecs, so we cannot know at load time which `data` elements will be used. So we create three slots under `data`, which are not directly referenced by any widget. Since there are no direct refs, we cannot deduce types. Instead we specify them in the types section. One further note on cdPtr: this is a type that does not occur in JSON. But we need it so we can declare that `mem_edit_addr` will be used to store a pointer.

**Imports** are used to expose system metadata within `data`. The fin_server example exports selection info from the instruments table.
```
"inst_sel_col": 0,
"inst_sel_row": 0,
"inst_sel_key": "",
"imports": {
    "bulk": {
        "query_inst_tbl_qid": {
            "selection_col": "inst_sel_col",
            "selected_row": "inst_sel_row",
            "selected_key": "inst_sel_key",
        }
    }
}
```
Bulk cache tables can export metadata related to GUI events. In the fin_server example the top pane has the instruments table. So the fragment above exposes the selected row and column for the `query_inst_tbl_qid` result set. And it exposes those two data as `inst_sel_row` and `inst_sel_col`. `selection_col` specifies the column that will provide the selected_key.
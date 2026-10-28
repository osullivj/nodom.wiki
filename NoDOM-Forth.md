NoDOM has an embedded Forth subsystem: NoDOM Forth, or "NDF". Think of it as NoDOM's scripting system. JavaScript isn't suitable as the cost of crossing the JS/wasm boundary it too high. Consider the fin_server sample app for an example of NDF usage. Recall that the instruments table has "Sub" and "Unsub" buttons at it's foot. Those buttons enable and disable depending on which row of the table is selected.

```
"sub_disabled": True,
"unsub_disabled": False,
```
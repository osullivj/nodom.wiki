Initially the NoDOM app loading process is very similar to that of an SPA app; however, things diverge when we get to loading wasm. Before we get into more detail, a note on terminology. We use canonical names for the first three files loaded by HTTP: shell.html, nodom.js and nodom.wasm. You'll see the names vary across the example apps. One factor that drives that variance is the use of DuckDB. The example add_server app doesn't use a bulk cache for instance. The important point to remember about those canonical names is that they define the *roles* of the files.

**shell.html**: called shell.html because it is the shell for the app loading process. shell.html has minimal HTML: body has only two child elements, canvas and script. It's primary purpose is to load nodom.js

**nodom.js**: think of nodom.js as a dynamic linker loading a DLL or .so. In this case the DLL is nodom.wasm, which has the NoDOM render engine.

<img width="2000" height="800" alt="nodom_app_load" src="https://github.com/user-attachments/assets/576601b5-e242-40df-b2c9-13549156cc2d" />

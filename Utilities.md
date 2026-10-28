NoDOM has two command line utilities: breadboard.exe and ndcc.exe

**breadboard.exe**: as its name suggests, breadboard is a testing utility. If you're debugging NoDOM, or developing a new widget, you'll find it much easier in an MSVC win32 x64 environment.

**ndcc.exe**: named after emscripten's compiler emcc. Basically, ndcc is a data layout cache, without a render engine. It parses the input and logs any error, which often makes it easier to troubleshoot than wrestling with the Chrome console scrollbar.
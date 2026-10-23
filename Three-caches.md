NoDOM has three caches: the data layout cache, the bulk cache, and finally, the live cache. 

**Data Layout Cache**: referred to as DLC or data lay in the code. The DLC holds the data and layout JSON delivered via WebSock once the initial HTTP GETs of shell.html, nodom.js and nodom.wasm have completed. Once the DLC has fetched data and layout JSON it uses emscripten::val to copy the data across from JSON into wasm memory. This is of critical importance as one of the biggest drags on wasm performance is crossing the JavaScript wasm boundary. The DLC's primary function is to ensure the render hot path is 100% in wasm.

**Bulk cache**: NoDOM has a close integration with DuckDB-WASM for bulk data. DuckDB-WASM gives NoDOM a SQL API for bulk data like cpty or instrument static. We use DuckDB-WASM to fetch parquet from our example servers for eg instrument static.

**Live cache**: NoDOM's live cache provides a fast path for market data, quotes, prices and analytics arriving by WebSock.
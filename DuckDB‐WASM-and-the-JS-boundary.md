NoDOM aims to be zero copy, zero alloc. And in fact NoDOM's win32 breadboard.exe test app uses DuckDB's native C API for direct columnar access to the data. We cannot do that in the browser as DuckDB-WASM's native API is Arrow, which presents a JS API on WASM data. And the nature of DuckDB-WASM's connection handling means we cannot hold a connection open for subsequent queries while still using a prior result set, perhaps for charting. So NoDOM uses JavaScript's Float64Array and Uint32Array to pass values extracted from a DuckDB-WASM result chunk to NoDOM's ImPlot C++ charting code. As ever, all in the service of eliminating JS/wasm boundary crosses on the render hotpath. You can see that code in `src/web/duck_module.js`, specifically the `batch_materializer` function, and the asynchronous generator that invokes it for each incoming chunk...

```
async function* batch_generator(query_id, duck_conn, duck_result) {
  for await (const batch of duck_result) {
    yield batch_materializer(query_id, batch);
  }
  duck_conn.close();
}
```

<img width="2000" height="1200" alt="nodom_wasm_dbg" src="https://github.com/user-attachments/assets/83ef5cae-bbf3-4ca0-bdc5-50198ec0bccd" />

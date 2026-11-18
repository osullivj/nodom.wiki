NoDOM aims to be zero copy, zero alloc. And in fact NoDOM's win32 breadboard.exe test app uses DuckDB's native C API for direct columnar access to the data. We cannot do that in the browser as DuckDB-WASM's native API is Arrow, which presents a JS API on WASM data. And the nature of DuckDB-WASM's connection handling means we cannot hold a connection open for subsequent queries while still using a prior result set, perhaps for charting. So NoDOM uses JavaScript's Float64Array and Uint32Array to pass values extracted from a DuckDB-WASM result chunk to NoDOM's ImPlot C++ charting code. As ever, all in the service of eliminating JS/wasm boundary crosses on the render hotpath. You can see that code in `src/web/duck_module.js`, specifically the `batch_materializer` function, and the asynchronous generator that invokes it for each incoming chunk...

```
async function* batch_generator(query_id, duck_conn, duck_result) {
  for await (const batch of duck_result) {
    yield batch_materializer(query_id, batch);
  }
  duck_conn.close();
}
```
So I had (2026-11-18) a gnarly bug in the JS-WASM layer. When the last column in a result set was type DOUBLE, the last two rows were always 0.0. It smelled like an off by one, or misalignment. But I'm still fairly new to coding [Float|Uint]64Array JS/WASM memory sharing, so I haven't yet developed the reflexes that come into play when I diagnose a `SIGSEGV` with `strace` and see a `nullptr` in a `strcpy` invocation. I proceeded with a unit test that exhibited the bug and paired down the test data to the smallest symptomatic set. Then I stepped through in the Chrome debugger making notes on memory layout as I went along...
 
<img width="2000" height="1200" alt="nodom_wasm_dbg" src="https://github.com/user-attachments/assets/83ef5cae-bbf3-4ca0-bdc5-50198ec0bccd" />

Here are the four commits I made earlier to fix...

[https://github.com/osullivj/nodom/commit/3a1d6f501a8fc98f0717fe243a5853323a052779](three distinct cases for writing to wasm mem; Date/Float/Timestamp)
[https://github.com/osullivj/nodom/commit/c6d8d343230afe01767ff342e22544a42319bb91](ensure the *64Arrays never have an odd size due to word boundaries)
[https://github.com/osullivj/nodom/commit/5a767e3c35ad2397b8851bb35344f119bddbf69b](js was working in 32 bit words, and cpp in 64bit)
[https://github.com/osullivj/nodom/commit/d0ceef7d21f5dc0e2e8d822a9ab4387915bdaba2](wasm colm preamble wasn't included in size calc)

I was amazed to discover that Flat64Array does not throw an exception on an out of bounds write in Chrome in `batch_materializer`. 
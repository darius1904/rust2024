# Archive similarity search in Rust

Search an archive collection by the directory and file names it contains. The server splits paths at `/`, builds an inverted index in parallel with Rayon, and exposes ranked results through Rocket.

## Try a two-document index

Install Rust through rustup. The [toolchain file](rust-toolchain.toml) selects `nightly-2024-04-16`. From the repository root, create a JSON Lines file with one archive per line.

```sh
cat > demo.jsonl <<'EOF_DATA'
{"name":"alpha","files":["src/main.rs"]}
{"name":"beta","files":["docs/guide.md"]}
EOF_DATA
cargo run --locked -- --build-from demo.jsonl --save-to demo.msgpack
```

Once the server starts, open [the dashboard](http://127.0.0.1:8000/dashboard/) or run this request in a second terminal.

```sh
curl -X POST http://127.0.0.1:8000/search \
  -H 'Content-Type: application/json' \
  -d '{"terms":["src","main.rs"],"min_score":0.5,"max_length":5}'
```

Expect `alpha` in the `md5` field with a score of 1.0. That field contains the input archive name. The search compares matching path components with the union of query and document terms, then sorts by descending score.

## Reuse an index

Stop the server before restarting with `cargo run --locked -- --load-from demo.msgpack`. Use `--limit 1000` with `--build-from` to index only the first thousand lines of a larger dataset.

See [request and response types](src/lib.rs) and [indexing and routes](src/main.rs). The `/search_by_file` handler parses ZIP entries but does not yet return ranked matches. Use `/search` for results.

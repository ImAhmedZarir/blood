<div align="center">

<img src="docs/assets/blood.svg" alt="Blood" width="320">

**যেকোনো কিছু তৈরির জন্য অবিশ্বাস্য রকম দ্রুত একটি ভাষা।**

[ওয়েবসাইট](https://blood-lang.org) · [শুরু করুন](#শুরু-করুন) · [গাইড](docs/guide/README.md) · [উদাহরণ](examples/README.md)

</div>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.bn.md">বাংলা</a>
</p>

https://github.com/user-attachments/assets/57507bdd-90f0-4909-9957-9301376fa681

> [!WARNING]
> **Blood এখনো early pre-alpha পর্যায়ে আছে এবং এতে অনেক পরিবর্তন আসবে; 1.0-এর আগে backward compatibility থাকবে না।**
> Ownership checker-এ কিছু [পরিচিত সীমাবদ্ধতা](.github/SECURITY.md#what-blood-does-and-doesnt-protect) রয়েছে। Cryptography ও TLS-এর জন্য [ক্রিপ্টোগ্রাফি ও TLS](#ক্রিপ্টোগ্রাফি-ও-tls) অংশটি দেখুন।

Blood একটি general-purpose programming language। এটি native code ও WebAssembly-তে compile হয়।

- **Incremental check।** `blood check` আগের ফলাফল পুনরায় ব্যবহার করে, আর `blood test` যেসব test-এর ফলাফল বদলাতে পারে না সেগুলো বাদ দিয়ে যায়। Blood-এর নিজের ৩৬ লাখ লাইন কোডে, compiler-এর একটি function-এ এক লাইনের পরিবর্তন check করতে প্রায় 0.2 সেকেন্ড লেগেছিল।
- **সহজে test করা যায়।** Functionগুলো নিজেদের ব্যবহৃত service-এর তালিকা দেয়, যেমন file system বা clock, ফলে test-এ সেগুলো বদলে দেওয়া যায়। Compiler compile time-এই service callগুলো resolve করে।
  - **Property-based testing** তৈরি করা input দিয়ে test চালায় এবং failure-কে ছোট উদাহরণে সংকুচিত করে।
  - **Model checking** [`verify`](pkg/verify/) library ব্যবহার করে একটি finite model-এর প্রতিটি reachable state-এ একটি শর্ত পরীক্ষা করে।
- **Memory safety।** Blood compile time-এ ownership check করে, কোনো garbage collector বা lifetime parameter ছাড়াই।
- **Structured concurrency।** Taskগুলো একে অপরের সঙ্গে race করতে, parallel চলতে, বা নির্দিষ্ট সময়সীমার মধ্যে থাকতে পারে। একটি scope তার সব task শেষ হওয়ার পরই return করে।
- **Compile-time code generation।** `@derive` JSON, command-line ও HTTP code তৈরি করে।
- **সবকিছুই অন্তর্ভুক্ত।** Repository-তে [native UI, SQL, HTTP সহ আরও অনেক কিছুর](#সবকিছুই-অন্তর্ভুক্ত) library রয়েছে।
- **ছোট WebAssembly।** Gzip compression-এর পর আমাদের benchmark moduleটি [Rust version-এর চেয়ে 25% থেকে 27% ছোট](bench/wasm/README.md#size)।

## শুরু করুন

Terminal-এ এই commandগুলো চালান:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

blood new hello && cd hello
blood test
blood run
```

অথবা এই promptটি আপনার coding agent-কে দিন:

```text
Set up Blood from https://github.com/anomalyco/blood and read its skill.
```

| Platform | যা লাগবে |
|---|---|
| Apple Silicon-এ macOS 15+ | Xcode Command Line Tools |
| Linux x86-64 | glibc 2.27+, Clang 16+, Intel Haswell বা AMD Zen CPU অথবা তার চেয়ে নতুন |
| Linux arm64 | glibc 2.27+, Clang 16+, AWS Graviton2 বা Raspberry Pi 5 CPU অথবা তার চেয়ে নতুন |
| Windows 10/11 x86-64 | পরীক্ষামূলক, [Windows guide](docs/windows-bootstrap.md) দেখুন |

পুরোনো CPU-র জন্য build করতে `BLOOD_CPU=generic` set করুন। WebAssembly build-এর জন্য `wasm-ld` লাগবে। সব `--target` value-র জন্য [`docs/targets.md`](docs/targets.md) দেখুন।

macOS ও Linux-এ `blood update` সর্বশেষ release install করে, আর কোনো project যে compiler version pin করে রেখেছে তা আপনার কাছে না থাকলে Blood সেটি download করে নেয়। Windows-এ installerটি আবার চালান। macOS বা Linux-এ একটি project-কে এক release থেকে অন্য release-এ migrate করতে `blood rewrite --to X.Y.Z` চালান (preview; লিখতে `--apply` যোগ করুন); `blood guide upgrading` দেখুন। Blood কোনো usage data পাঠায় না এবং নিজে থেকে কখনো update check করে না।

v0.0.23 থেকে Blood তার cache project-এর বাইরে, `~/.cache/blood`-এ রাখে (Windows-এ `%LOCALAPPDATA%\blood\cache`)। [কীভাবে এটি সরাবেন, সীমিত করবেন বা পরিষ্কার করবেন](docs/compiler-workflow.md#the-cache) তা দেখুন।

## উদাহরণ

`hello` project-এর `main.blood` ফাইলের শেষে একটি উদাহরণ paste করে `blood test` চালান।

### Test-এ একটি service বদলে দেওয়া

`provide` এই test-এর জন্য `page_size`-কে একটি in-memory file system দেয়।

```rust
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}

test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```

### Pagination-এর একটি ভুল খুঁজে বের করা

এই property testটি fail করে, কারণ শেষ pageটি আংশিক পূর্ণ থাকলে `page_count` নিচের দিকে round করে।

```rust
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

Seed 0 দিয়ে `blood test` input-কে 535 row থেকে সংকুচিত করে 1 row-তে নিয়ে আসে। ছাপানো `--replay` commandটি চালালে `assertion_failed: 0 < 1` দেখা যায়।

### দুটি request-এর race

`race` প্রথম ফলাফলটি নেয়, অন্য simulated requestটি cancel করে এবং সেটি থামা পর্যন্ত অপেক্ষা করে।

```rust
test "the faster replica responds first" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}
```

## সবকিছুই অন্তর্ভুক্ত

Native UI, database, networking, data format, compression সহ আরও অনেক কিছুর জন্য Blood-এর নিজস্ব library রয়েছে। সেগুলো compiler-এর একই repository-তেই থাকে।

### Native app

`ui` library GPU-তে native window আঁকে এবং এতে control, layout, text ও animation রয়েছে।

<img src="docs/assets/ui.png" alt="চারটি switch, একটি progress bar ও একটি Publish buttonসহ একটি release checklist app" width="400">

এই কোডটি switch ও buttonগুলো আঁকে এবং সেগুলোর click handle করে। [পুরো appটি](pkg/ui/examples/checklist.blood) 59 লাইনের।

```rust
v.col("card", ui.Box { style: card }) { mut v =>
    for i in 0..4u64 {
        if i > 0 { ui.kit.divider_h(mut v, "d${i}", .Dark) }
        ui.kit.switch(mut v, ITEMS[i], ITEMS[i], s.done[i], .Toggle(i), .Dark)
    }
}
ui.kit.button(mut v, "publish", label, btn, .Dark, .Publish)
```

```rust
fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match msg {
        .Toggle(i) => { s.done[i] = !s.done[i]; s.published = false }
        .Publish => s.published = true
    }
    move cmds
}
```

Appটি চালাতে:

```sh
git clone https://github.com/anomalyco/blood && cd blood
blood run ui.checklist.main
```

macOS-এ `ui`-এর জন্য Xcode Command Line Tools 16.3 বা তার চেয়ে নতুন version লাগবে। Linux-এ লাগবে Clang 19 বা তার চেয়ে নতুন, একটি Vulkan driver, `/usr/local`-এ `wgpu-native` v29, এবং Wayland, XCB, xkbcommon, FreeType, HarfBuzz ও Fontconfig-এর development package। Browser appগুলো আলাদা [`ui.web`](pkg/ui/web/) package ব্যবহার করে।

### SQL

`sql` query-র ফলাফলকে struct-এ map করে। এই উদাহরণে `bsqlite` ব্যবহার করা হয়েছে, যা Blood-এ লেখা একটি SQLite implementation। একটি PostgreSQL client-ও রয়েছে। কোনো project-এ এটি ব্যবহার করতে `sql` ও `sql.sqlite` [package দুটি যোগ করুন](docs/guide/packages.md)।

```rust
@derive(sql.Row)
struct Order { customer: str, total: i64 }

test "find orders over 100" {
    provide { std.sys.Clock.Live, std.sys.Random.Live, sql.sqlite.Memory } {
        sql.exec_script("CREATE TABLE orders(customer TEXT, total INTEGER)")?
        let _ = sql.exec(
            "INSERT INTO orders(customer, total) VALUES(?, ?), (?, ?)",
            [sql.text("Acme"), sql.int(45), sql.text("Beacon"), sql.int(180)],
        )?
        let query = "SELECT customer, total FROM orders WHERE total > ?"
        let rows = sql.query_as<Order>(query, [sql.int(100)])?
        assert rows.len() == 1 && rows[0].customer == "Beacon"
    }
}
```

### HTTP ও JSON

`@derive(http.Api)` একটি definition থেকেই একটি router ও একটি client তৈরি করে। Testটি কোনো socket না খুলেই API-কে call করে। এই উদাহরণের জন্য `http` packageটি লাগবে।

```rust
@derive(std.Json, Eq, Show)
struct User { id: i64, name: str }

@derive(http.Api)
service Users {
    @http.get(path: "/users/{id}")
    fn get(id: i64) -> User
}

layer Users.Live: Users {
    fn get(id: i64) -> User { User { id, name: "Ada" } }
}

test "get a user" {
    provide { Users.Live, Users.Http.App, http.Call.Loopback } {
        assert Users.Http.Client { base: "http://local" }.get(42)?.name == "Ada"
    }
}
```

### আরও library

| ক্ষেত্র | Package |
|---|---|
| App ও terminal | [`ui`](pkg/ui/), [`tui`](pkg/tui/), [`terminal`](pkg/terminal/), [`vt`](pkg/vt/), [`motion`](pkg/motion/) |
| Database | [`sql`](pkg/sql/), [`bsqlite`](pkg/bsqlite/), [`pg`](pkg/pg/), [`redis`](pkg/redis/), [`kv`](pkg/kv/) |
| Networking ও monitoring | [`http`](pkg/http/), [`grpc`](pkg/grpc/), [`jsonrpc`](pkg/jsonrpc/), [`otel`](pkg/otel/), [`metrics`](pkg/metrics/) |
| Cryptography ও TLS | [`crypto`](pkg/crypto/), [`crypto.awslc`](pkg/crypto/awslc/), [`tls`](pkg/tls/), [`tls.awslc`](pkg/tls/awslc/), [`jwt`](pkg/jwt/) |
| Data format | [`toml`](pkg/toml/), [`yaml`](pkg/yaml/), [`csv`](pkg/csv/), [`cbor`](pkg/cbor/), [`msgpack`](pkg/msgpack/), [`proto`](pkg/proto/), [`md`](pkg/md/) |
| Compression ও archive | [`std.compress`](std/compress/) (deflate, gzip, zstd), [`lz4`](pkg/lz4/), [`xz`](pkg/xz/), [`snappy`](pkg/snappy/), [`zip`](pkg/zip/), [`tar`](pkg/tar/) |
| Text | [`regex`](pkg/regex/), [`diff`](pkg/diff/), [`fuzzy`](pkg/fuzzy/), [`syntax`](pkg/syntax/) |
| Image, audio ও math | [`image`](pkg/image/), [`audio`](pkg/audio/), [`color`](pkg/color/), [`math`](pkg/math/) |

### Tool

`blood` command কোড build, check, lint, test, benchmark ও profile করে। এটি package-ও manage করে এবং এতে একটি language server রয়েছে। [Editor support](editors/README.md)-এর আওতায় রয়েছে VS Code, Zed, Neovim ও Sublime Text।

## ক্রিপ্টোগ্রাফি ও TLS

Blood আপনার হয়ে কোনো crypto বা TLS library বেছে দেয় না। `http`, `grpc`, `pg`, `redis` ও `jwt`-এর মতো packageগুলো `crypto.Crypto` বা `tls.Tls` চায়, আর আপনি `main`-এ একটি provide করেন:

- **AWS-LC (আসল app-এর জন্য এটি ব্যবহার করুন):** [`crypto.awslc`](pkg/crypto/awslc/) ও [`tls.awslc`](pkg/tls/awslc/) [AWS-LC](https://github.com/aws/aws-lc)-কে wrap করে, যা BoringSSL-এর একটি audited, production-proven fork, সঙ্গে reference Argon2 library। Blood এটি স্বয়ংক্রিয়ভাবে download করে আপনার একক binary-র সঙ্গে link করে দেয়, আলাদা করে কিছু install করতে হয় না। `package.blood`-এ `allow_ffi: true` দিয়ে এগুলো যোগ করুন। (এগুলোর চারপাশে আমাদের পাতলা wrapperটি নতুন এবং আলাদাভাবে audit করা হয়নি।)
- **Native Blood (কাজ চলছে, unaudited):** `crypto.Unaudited` ও `tls.Unaudited` আমাদের নিজস্ব pure-Blood version, কোনো C কোড ছাড়াই। এগুলোর কাজ এখনো চলছে এবং audit হয়নি, তাই শুধু test ও পরীক্ষা-নিরীক্ষার জন্য ব্যবহার করুন (`std.crypto`, BLAKE3, `bls`, `kzg`, `merkle` ও `secp256k1`-এর ক্ষেত্রেও একই কথা)।
- **TLS নেই:** `tls.Disabled` TLS বন্ধ করে দেয় এবং যেকোনো TLS connection প্রত্যাখ্যান করে; এটি এমন app-এর জন্য যেগুলো শুধু plain local `http://`-তে কথা বলে বা একটি unencrypted database-এর সঙ্গে যুক্ত হয়।

```rust
provide { crypto.awslc.Sys, crypto.awslc.Live, tls.awslc.Sys, tls.awslc.Live } {
    // http, grpc, pg, redis and jwt all use AWS-LC here
}
```

## Repository

| Directory | যা আছে |
|---|---|
| [`examples/`](examples/README.md) | ছোট program |
| [`apps/`](apps/) | [`bgrep`](apps/bgrep/), [`bfd`](apps/bfd/) ও [`bjq`](apps/bjq/)সহ application |
| [`std/`](std/) | Standard library |
| [`pkg/`](pkg/) | First-party package |
| [`editors/`](editors/README.md) | VS Code, Zed, Neovim ও Sublime Text-এর জন্য editor setup |
| [`compiler/`](compiler/) | Self-hosting compiler |
| [`bench/wasm/`](bench/wasm/README.md) | WebAssembly benchmark |
| [`skills/blood/`](skills/blood/SKILL.md) | Coding agent-দের জন্য নির্দেশনা |

## Issue ও license

[Issue](https://github.com/anomalyco/blood/issues)-তে bug report ও idea স্বাগত। আমরা বাইরের pull request নিচ্ছি না। নিরাপত্তা সমস্যা [গোপনে](.github/SECURITY.md) report করুন।

Blood [MIT license](LICENSE)-এর অধীনে প্রকাশিত।

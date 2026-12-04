{
  "title": "omerrubi-amzn",
  "login": "omerrubi-amzn",
  "avatar_url": "https://avatars.githubusercontent.com/u/169974275?v=4",
  "score": 16,
  "commit_count": 16,
  "review_count": 0,
  "repos": [
    "valkey",
    "valkey-glide",
    "valkey-io.github.io"
  ],
  "commit_list": [
    {
      "sha": "bddc3c7ac0",
      "message": "perf(core): cluster single-node fast path from the caller's task (#7532)",
      "date": "2026-12-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7532",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bddc3c7ac088f45871499d7a01eac21a16906ac2"
    },
    {
      "sha": "0682f238f8",
      "message": "perf(core): cut per-command allocations on the standalone request path (#7529)",
      "date": "2026-11-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7529",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0682f238f8bfc6d0ba1fe52eed758c4faf1f86fe"
    },
    {
      "sha": "d47160d1c7",
      "message": "perf(redis): split small reply frames off the read buffer; exact-capacity command send (#7531)",
      "date": "2026-11-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7531",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d47160d1c7e44aa27d2f063754dd087991566e0c"
    },
    {
      "sha": "c4f4a185c2",
      "message": "fix(core): send ASKING in the same write as the redirected command (#7778)",
      "date": "2026-11-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7778",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c4f4a185c273564e8bd1500df8151be21c635b0a"
    },
    {
      "sha": "2c11a10f49",
      "message": "Fix false sharing in IO thread active-time and job-finished counters (#4976)",
      "date": "2026-10-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4976",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2c11a10f4915adfb26a7260ab28c7ea56edacc55"
    },
    {
      "sha": "0dcfdd7a98",
      "message": "Add featured image for KV caching on Valkey blog post (#709)",
      "date": "2026-10-22",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/709",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/0dcfdd7a98138fbcd80316a8b4c33d71f978981d"
    },
    {
      "sha": "8b73b97349",
      "message": "Fix false sharing in per-thread memory usage counters (#4107)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4107",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8b73b9734965c6c6622cbf8c69f4859831e22a8a"
    },
    {
      "sha": "526d136a64",
      "message": "Add author photo for Omer Rubinstein (#708)",
      "date": "2026-10-21",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/708",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/526d136a64b96d6ae2cf8d4f52db38d9ed799c72"
    },
    {
      "sha": "66798fb338",
      "message": "perf(core): zero-copy receive path for GET/MGET (#6559)",
      "date": "2026-07-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6559",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/66798fb33824ee9c14ab094542dff3fc802ecd53"
    },
    {
      "sha": "dbe2d47f88",
      "message": "refactor(core): Value::BulkString holds bytes::Bytes (zero-copy foundation) (#6524)",
      "date": "2026-07-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6524",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dbe2d47f88a8d763b6693c3b34daa8f1bd9d254a"
    },
    {
      "sha": "710e202312",
      "message": "perf(core): vectored zero-copy send for large command args (#6523)",
      "date": "2026-07-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6523",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/710e20231286e1e287b5e5c4d97bb0b053602cff"
    },
    {
      "sha": "28e99a6897",
      "message": "feat(python): Add configurable lib_name and client_info_tag to client config (async + sync) (#6389)",
      "date": "2026-07-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6389",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/28e99a6897a2697af22d49f5dcfa748e31bbb1b3"
    },
    {
      "sha": "bd4e35bca0",
      "message": "perf(glide-core): reduce per-command hot-path overhead (+12\u201316% cluster throughput) (#6399)",
      "date": "2026-07-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6399",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bd4e35bca0e2693d122006fabbda43675a2d700b"
    },
    {
      "sha": "cb6a47371a",
      "message": "fix(python): use response_buffer.nbytes for buffer GET capacity (#6311)",
      "date": "2026-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6311",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cb6a47371a53cdfe093b56de90f2802456894754"
    },
    {
      "sha": "3e44f331f2",
      "message": "feat(python-sync): add response buffer support to get() to improve performance by reducing copies (#5493)",
      "date": "2026-03-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5493",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3e44f331f2c2a0b306abaae60a130d73877bf95a"
    },
    {
      "sha": "d4139c3830",
      "message": "feat(python-sync): enable zero-copy SET by accepting bytearray and memoryview in command args (#5492)",
      "date": "2026-03-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5492",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d4139c3830786e02677126ef1123fe5311f94288"
    }
  ],
  "review_list": []
}

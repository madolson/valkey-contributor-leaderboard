{
  "title": "charsyam",
  "login": "charsyam",
  "avatar_url": "https://avatars.githubusercontent.com/u/439301?v=4",
  "score": 27,
  "commit_count": 19,
  "review_count": 8,
  "repos": [
    "valkey",
    "valkey-proxy"
  ],
  "commit_list": [
    {
      "sha": "c5abc0720e",
      "message": "Parse pipelined client input in place (#105)",
      "date": "2026-12-29",
      "repo": "valkey-proxy",
      "pr_url": "https://github.com/valkey-io/valkey-proxy/pull/105",
      "commit_url": "https://github.com/valkey-io/valkey-proxy/commit/c5abc0720edc90e46e2397a1b68dc681af1424fb"
    },
    {
      "sha": "b530548717",
      "message": "Fix buffered command payload limit (#96)",
      "date": "2026-12-17",
      "repo": "valkey-proxy",
      "pr_url": "https://github.com/valkey-io/valkey-proxy/pull/96",
      "commit_url": "https://github.com/valkey-io/valkey-proxy/commit/b530548717ef84347438e46ef88fe9f72b0c8b1a"
    },
    {
      "sha": "8b2319409c",
      "message": "Fix monotonic condition waits on macOS (#94)",
      "date": "2026-12-15",
      "repo": "valkey-proxy",
      "pr_url": "https://github.com/valkey-io/valkey-proxy/pull/94",
      "commit_url": "https://github.com/valkey-io/valkey-proxy/commit/8b2319409c982f3e08dbad6daffe03abdcb7486c"
    },
    {
      "sha": "ce330c3c27",
      "message": "Keep HSETEX keys named like validation flags when propagating (#4947)",
      "date": "2026-12-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4947",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ce330c3c279026501280398b8811fbf681a784b7"
    },
    {
      "sha": "faec379ecd",
      "message": "Fix GEOSEARCH repeated BYPOLYGON memory leak (#4995)",
      "date": "2026-10-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4995",
      "commit_url": "https://github.com/valkey-io/valkey/commit/faec379ecd35a9f9d333b2bf42667f5b4fa408c7"
    },
    {
      "sha": "e50b62d0bb",
      "message": "[correctness] Fix LSET modifying elements for out-of-range 64-bit indexes (#4823)",
      "date": "2026-10-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4823",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e50b62d0bb33dedb0222f65ef36d9537f9e864ea"
    },
    {
      "sha": "e23cab1355",
      "message": "Optimize B+tree ZSCAN with item references and prefetch (#4856)",
      "date": "2026-10-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4856",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e23cab13559a8950eadc19c6c88e7843e1136c51"
    },
    {
      "sha": "0704408262",
      "message": "aof: write directly to server.aof_buf in feedAppendOnlyFile (#3496)",
      "date": "2026-10-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3496",
      "commit_url": "https://github.com/valkey-io/valkey/commit/070440826261994f8133a2914010f16f821e2e09"
    },
    {
      "sha": "d379883ae8",
      "message": "Optimize B+tree ZPOP by detaching edge items (#4852)",
      "date": "2026-10-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4852",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d379883ae8d7573a7f2b364f7d787643c3414731"
    },
    {
      "sha": "b3a1356376",
      "message": "Optimize infoCommand with SDS pre-allocation (#3413)",
      "date": "2026-10-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3413",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b3a13563766cecbf9d859c7641d1ed00bf75108e"
    },
    {
      "sha": "c79f17d251",
      "message": "zset: add in-place fast path for score updates in listpack encoding (#3491)",
      "date": "2026-09-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3491",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c79f17d251038cfb660a5ad836053d06d25d8342"
    },
    {
      "sha": "47b497e4e3",
      "message": "Fix stale MY_PRIMARY_FAIL gossip flag (#4533)",
      "date": "2026-09-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4533",
      "commit_url": "https://github.com/valkey-io/valkey/commit/47b497e4e39a1b05f1244a30a134818d9f7b4a5c"
    },
    {
      "sha": "bb88665578",
      "message": "hashtable: fix dismissHashtable madvise size (#3533)",
      "date": "2026-04-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3533",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bb88665578b8da8ef94e9b17d32859c25b09688d"
    },
    {
      "sha": "9709843446",
      "message": "Optimize HGETDEL to pause auto shrink when deleting multiple items (#3535)",
      "date": "2026-04-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3535",
      "commit_url": "https://github.com/valkey-io/valkey/commit/97098434463c4687f8ed1f4567717fea4c6bce21"
    },
    {
      "sha": "c4db208e9b",
      "message": "enhance raxLowWalk: use memchr() for child-edge lookup in non-compressed nodes (#3472)",
      "date": "2026-04-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3472",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c4db208e9b2c1d41b3a8c6db8a8b982df2dc11c0"
    },
    {
      "sha": "be52d8b81a",
      "message": "Fix trivial double-free issue in rdbLoadObject (#3453)",
      "date": "2026-04-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3453",
      "commit_url": "https://github.com/valkey-io/valkey/commit/be52d8b81a82b81d3b3482ff89236513d195e3b1"
    },
    {
      "sha": "2585f60ebc",
      "message": "Fix RDB expiry write length and leak when loading zipmap (#3422)",
      "date": "2026-04-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3422",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2585f60ebc93c7b44a23e4df9fb02f2012e185fd"
    },
    {
      "sha": "48277209b9",
      "message": "Fix valkey-cli memory leak (#2177)",
      "date": "2025-06-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2177",
      "commit_url": "https://github.com/valkey-io/valkey/commit/48277209b991253c4fa0e9a718b0651494708048"
    },
    {
      "sha": "b5e012a108",
      "message": "Fix invalid functionname processMultibulkBuffer typo in comments. (#2097)",
      "date": "2025-06-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2097",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b5e012a1083cbfda3ab27c6df3fc8d82534d6a80"
    }
  ],
  "review_list": [
    {
      "sha": "15de98769d",
      "message": "Remove freed rdb-channel client from replicas_waiting_psync (#4962)",
      "date": "2026-12-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4962",
      "commit_url": "https://github.com/valkey-io/valkey/commit/15de98769d64830f5559fb747434581085424f53"
    },
    {
      "sha": "c0e9bcc3e9",
      "message": "Fix AOF/slot-migration dropping deleted stream PEL entries (#4973)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4973",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c0e9bcc3e9c5a4394de0fa8ab30ca5fd2e952e4b"
    },
    {
      "sha": "55eebf210f",
      "message": "Propagate BITFIELD when OVERFLOW FAIL only creates or grows the key (#5611)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5611",
      "commit_url": "https://github.com/valkey-io/valkey/commit/55eebf210f8b0712d83e76fd6ea20f19260284b8"
    },
    {
      "sha": "b8d6a54e7a",
      "message": "Skip pubsub channel defrag while a pending reply holds a reference (#4971)",
      "date": "2026-11-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4971",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b8d6a54e7a5eb2adf7e71a18a8731e83f548d767"
    },
    {
      "sha": "0a9fe22aff",
      "message": "Guard NULL replica_primary_host in Sentinel INFO handling (#4929)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4929",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0a9fe22affefa7d36c63bb4c13db896682133782"
    },
    {
      "sha": "0a9fe22aff",
      "message": "Guard NULL replica_primary_host in Sentinel INFO handling (#4929)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4929",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0a9fe22affefa7d36c63bb4c13db896682133782"
    },
    {
      "sha": "f2ca837edc",
      "message": "Fix memory leak in GetCommandKeysWithFlags (#5046)",
      "date": "2026-10-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5046",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f2ca837edc75e2238f880d89ade60babb6e6ed9e"
    },
    {
      "sha": "7c7436bfc9",
      "message": "Deflake Dual-channel load converges after primary repl-compression test (#4966)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4966",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7c7436bfc909bd5cf2b3f52c8b4fb3e028265171"
    }
  ]
}

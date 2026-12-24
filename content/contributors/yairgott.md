{
  "title": "yairgott",
  "login": "yairgott",
  "avatar_url": "https://avatars.githubusercontent.com/u/19560967?v=4",
  "score": 144,
  "commit_count": 43,
  "review_count": 101,
  "repos": [
    "valkey",
    "valkey-doc",
    "valkey-io.github.io",
    "valkey-json",
    "valkey-search"
  ],
  "commit_list": [
    {
      "sha": "73dbb80710",
      "message": "fix(vector-registry): handle RENAME/MOVE while keys await pending unshare (#1676)",
      "date": "2026-11-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1676",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/73dbb80710b62a3847b7a5a0d0ad12951bd3a4c1"
    },
    {
      "sha": "da73185d9d",
      "message": "fix(vector-registry): guard ValkeyModule_HashHasStringRef against missing hash fields (#1675)",
      "date": "2026-11-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1675",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/da73185d9d537d8ae85ca6926f4e5586c7c85093"
    },
    {
      "sha": "6788bf8615",
      "message": "ci: add Codecov workflow for unit and integration test coverage (#1319)",
      "date": "2026-10-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1319",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6788bf86158a0c6f159352fafc4a2981e6785bf0"
    },
    {
      "sha": "c24e745818",
      "message": "perf: Restore HNSW ingestion and search throughput to 1.2 levels (#1487)",
      "date": "2026-10-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1487",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c24e745818604649df079e25aa7b9d93218c089b"
    },
    {
      "sha": "c7c4579dc4",
      "message": "Fix HNSW insertion failure on tombstone clusters and self-heal root (#1362)",
      "date": "2026-09-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1362",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c7c4579dc4a181a8949c7dfbd6d0e014bb15d5ca"
    },
    {
      "sha": "df38d5f17d",
      "message": "Fix VectorRegistry lifecycle management, multi-DB isolation, and server event handling (#1325)",
      "date": "2026-09-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1325",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/df38d5f17d497b39d16af6622e511b4748727f78"
    },
    {
      "sha": "f737938b56",
      "message": "Run integration tests in parallel (reduces runtime from ~12 minutes to ~95 seconds) (#1355)",
      "date": "2026-09-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1355",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f737938b5639c6c770db27e3e415beeb5029769f"
    },
    {
      "sha": "ad9ea08b54",
      "message": "vmsdk: keep std symbols local in versionscript.lds required due to recent change in allocation strategy (#1374)",
      "date": "2026-09-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1374",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ad9ea08b546b5fc066752a37accfea8d4c5932e2"
    },
    {
      "sha": "5662dc10c7",
      "message": "Changing HNSWLib to store raw vectors (#1232)",
      "date": "2026-08-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1232",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5662dc10c7a33dad87e715c4760158ab0c5c63dc"
    },
    {
      "sha": "0f3c267cd6",
      "message": "Hnswlib templatized vectors (#1168)",
      "date": "2026-08-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1168",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0f3c267cd65a5144cdb0f6174c7b163ffb346fde"
    },
    {
      "sha": "12e5e384d2",
      "message": "Fix TLS infinite busy loop when write/read handlers are removed (#3510)",
      "date": "2026-08-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3510",
      "commit_url": "https://github.com/valkey-io/valkey/commit/12e5e384d22fb07d9d524bfc1673dfcb2d6df680"
    },
    {
      "sha": "87978b530a",
      "message": "The query vector is not normalized on the prefiltering query execution path (#1222)",
      "date": "2026-07-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1222",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/87978b530ad6b18396f51d597e7b5ebb49e13106"
    },
    {
      "sha": "9e51a16eca",
      "message": "Fixing debug mode compilation failure related to simsimd (#1223)",
      "date": "2026-07-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1223",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9e51a16eca58887d02f7862313fff1396c5e9945"
    },
    {
      "sha": "21de43864d",
      "message": "untrack missing fields to properly support negate queries (#740)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/740",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/21de43864d484840966e4c2246ba6c128b31b2f3"
    },
    {
      "sha": "69658d902d",
      "message": "Introduce ShardedAtomic for zero-contention, high-concurrency counters (#622)",
      "date": "2026-02-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/622",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/69658d902d5b96f210f8af24492ad9b435492c58"
    },
    {
      "sha": "016e983bea",
      "message": "Avoid deadlock while processing  MULTI/EXEC mutations (#629)",
      "date": "2026-01-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/629",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/016e983bea949d62113c82a66286c94c60d8dc10"
    },
    {
      "sha": "4f003bf673",
      "message": "Addressing memory deallocation overhead by minimizing the mutex contension (#591)",
      "date": "2026-01-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/591",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4f003bf6731c90629f474c86162bc67542a75141"
    },
    {
      "sha": "e9014fd02b",
      "message": "Adding support for sharing memory between the module and the engine (#2472)",
      "date": "2025-12-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2472",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e9014fd02b6e378ea647013097452558c20f0540"
    },
    {
      "sha": "a3148e1d9b",
      "message": "addressing non-vector search issues (#400)",
      "date": "2025-10-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/400",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a3148e1d9b84ee092dd0b80fdbb4fea3b6653aff"
    },
    {
      "sha": "e8b166bfd7",
      "message": "Early return mutation handling on record not found and not tracked (#382)",
      "date": "2025-09-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/382",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e8b166bfd7791857dde6f8f0d35bfca0b6808509"
    },
    {
      "sha": "c04c5bab0e",
      "message": "Add support to retrieving JSON values via the JSON shared API (#287)",
      "date": "2025-08-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/287",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c04c5bab0e9202246324b6877e5f2cc0667d43ef"
    },
    {
      "sha": "91035f6f88",
      "message": "Fix attribute alias handling in filters when running in CME mode (#243)",
      "date": "2025-07-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/243",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/91035f6f88959b7796b9d2e80dfc7d047f9fe6e8"
    },
    {
      "sha": "5ff98b6ddf",
      "message": "Supporting tsan build and addressing the time slice mutex test issues (#236)",
      "date": "2025-07-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/236",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5ff98b6ddff7c2783f2c15a002c69e8b32f0e1d9"
    },
    {
      "sha": "fe501b0f79",
      "message": "Introducing Vector Semantic Search To Valkey (#276)",
      "date": "2025-07-07",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/276",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/fe501b0f7994bede44e412ab537068d9563ec1f2"
    },
    {
      "sha": "41c4ff082a",
      "message": "Fixing empty vector query clause ft.search cmd parsing (#138)",
      "date": "2025-05-22",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/138",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/41c4ff082a584c599c2c4b6155e2ea61bf7e0c42"
    },
    {
      "sha": "5001de38f1",
      "message": "renaming total_indexed_hash_keys to total_indexed_documents (#137)",
      "date": "2025-05-22",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/137",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5001de38f1a39b1c10bf371a9746b5529ba901f1"
    },
    {
      "sha": "12ec716c17",
      "message": "Command registration permissions alignment with ACL prefix permissions (#125)",
      "date": "2025-05-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/125",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/12ec716c17195774d7e493e0192ee06076b1ae96"
    },
    {
      "sha": "b1c7da23cc",
      "message": "Mind the db number while creating an index (#120)",
      "date": "2025-05-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/120",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b1c7da23cc038d1e27a4607159b085d561c1b8c9"
    },
    {
      "sha": "4e3fa7f2b2",
      "message": "Rename ValkeySearch to valkey-search (#119)",
      "date": "2025-05-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/119",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4e3fa7f2b2902b4a93b7c69472860dfccb525031"
    },
    {
      "sha": "2cd8b1fb24",
      "message": "Exposing search subscription info just if built with the macro DEBUG_INFO (#109)",
      "date": "2025-05-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/109",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2cd8b1fb24fa22c50f8a9f98fecead694e38e5ee"
    },
    {
      "sha": "a87755dd72",
      "message": "Fixing asan issues (#101)",
      "date": "2025-04-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/101",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a87755dd725a0d01f3efbfdd0385ddfaf597f45e"
    },
    {
      "sha": "1e30f71147",
      "message": "adding support for blocking clients during keyspace notification (#95)",
      "date": "2025-04-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/95",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1e30f711473dccfa9643d1e7570b264b8cf05b82"
    },
    {
      "sha": "3a36767480",
      "message": "avoid unsafe code in ValkeySearch::Info  during crashdump (#98)",
      "date": "2025-04-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/98",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/3a36767480d2c3d55de6b06ecbff3e759e1a0e61"
    },
    {
      "sha": "38846504dc",
      "message": "blocking client followup fix related to log_req_res (#1989)",
      "date": "2025-04-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1989",
      "commit_url": "https://github.com/valkey-io/valkey/commit/38846504dcfc39c088b016ada7da18def7abfb25"
    },
    {
      "sha": "57118a4754",
      "message": "Fix engine crash on module client blocking during keyspace events (#1819)",
      "date": "2025-04-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1819",
      "commit_url": "https://github.com/valkey-io/valkey/commit/57118a47545e3e81b8432f3b0a8b96744664c271"
    },
    {
      "sha": "508b0cf54a",
      "message": "Adding json and flat integration tests (#88)",
      "date": "2025-04-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/88",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/508b0cf54a1d4199651f3b71fc7c137a9e015c4e"
    },
    {
      "sha": "fc55e14071",
      "message": "bazel cleanup (#80)",
      "date": "2025-03-28",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/80",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fc55e140712248e0aac82ed790d6185b094a7d44"
    },
    {
      "sha": "bd3e82bcf5",
      "message": "Update README.md (#78)",
      "date": "2025-03-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/78",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/bd3e82bcf5b78728c0f1039e92a2cc9b5f396438"
    },
    {
      "sha": "902b8fa199",
      "message": "fixing rdb load to use a detached context (#77)",
      "date": "2025-03-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/77",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/902b8fa199d0c7f5a21330de30b60bcb1b8d4339"
    },
    {
      "sha": "4fd545d954",
      "message": "fixing github integration tests (#76)",
      "date": "2025-03-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/76",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4fd545d954d57a3ef95d2ac9c2b9f9b822372a23"
    },
    {
      "sha": "2b055c9bb4",
      "message": "fixing integration tests to work with cmake (#73)",
      "date": "2025-03-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/73",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2b055c9bb404ef25b63bea774c443bacb0c548a8"
    },
    {
      "sha": "9304c8ccfa",
      "message": "Fix parsing double/float from string (#64)",
      "date": "2025-03-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/64",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9304c8ccfa55179e513e3233905c69c7b1884cba"
    },
    {
      "sha": "a332bc0080",
      "message": "Enforce vector indexed attribute (#63)",
      "date": "2025-03-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/63",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a332bc0080fa8b88a097b15ae073221b1f94b84d"
    }
  ],
  "review_list": [
    {
      "sha": "d0d87fadfe",
      "message": "fix: make Google Benchmark opt-in (#1437)",
      "date": "2026-12-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1437",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d0d87fadfedde88eac14fe7162b81fdab18eddc0"
    },
    {
      "sha": "3bc95d30eb",
      "message": "Use a larger cron migration batch under memory pressure (#1826)",
      "date": "2026-12-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1826",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/3bc95d30ebe808d2d0d48f2feeb3dec10f54a3c5"
    },
    {
      "sha": "49a4a70048",
      "message": "Round calloc's total, not each element, to 16 bytes (#1818)",
      "date": "2026-12-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1818",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/49a4a7004889dd1c29937ee3015f7a9741ca05e3"
    },
    {
      "sha": "d83472278d",
      "message": "Fix flaky eviction test under random eviction policies (#1466)",
      "date": "2026-12-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1466",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d83472278d6604d93adfe0a8b84b4cc333e34199"
    },
    {
      "sha": "ab8e70a222",
      "message": "docs: add a scoring topic page (#1506)",
      "date": "2026-11-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1506",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ab8e70a22275bea81709286876ad94e4b8b28d47"
    },
    {
      "sha": "cb9e6042fb",
      "message": "Add case function in aggregation expressions (#1433)",
      "date": "2026-11-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1433",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cb9e6042fbdbf3cd5a589ef75f6fe8b1bf6784a7"
    },
    {
      "sha": "5ca6f4950a",
      "message": "Reject every NaN spelling in numeric parsing and sort NaN last in SORTBY (#1554)",
      "date": "2026-11-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1554",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5ca6f4950a1f560921f374f28b2074cdab009b5e"
    },
    {
      "sha": "6e403afa19",
      "message": "feat(vector-range): add epsilon-aware HNSW range traversal (#1546)",
      "date": "2026-11-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1546",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6e403afa19bd5e3835a1da6c88f78b21f80ecdee"
    },
    {
      "sha": "d11b591026",
      "message": "[BUG fix] Fix FT.AGGREGATE ignoring VERBATIM, INORDER and SLOP (#1606)",
      "date": "2026-10-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1606",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d11b591026281dcc56beb5e3a8e3422607fca340"
    },
    {
      "sha": "fb5cfc828a",
      "message": "Make SimSIMD dynamic dispatch thread-safe to fix a NULL-call race (#1396)",
      "date": "2026-10-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1396",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fb5cfc828aa98644d83bcc1e4815990730541d2b"
    },
    {
      "sha": "2dcbf630f7",
      "message": "Enable slash commands to work for benchmarking runs (#1470)",
      "date": "2026-10-28",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1470",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2dcbf630f7981f59501349928c3c01de70417363"
    },
    {
      "sha": "4d50a150be",
      "message": "fix FT.AGGREGATE reports BM25 relevance instead of the KNN distance for hybrid text=>[KNN] queries (#1410) (#1494)",
      "date": "2026-10-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1494",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4d50a150be66db0860fbabfd2c564ee76c8418f4"
    },
    {
      "sha": "e335d9ea36",
      "message": "Remove dead duplicate Verify() from ft_search_parser (#1367)",
      "date": "2026-10-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1367",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e335d9ea36e32c32a1f67074fd7c43cc2fa0870b"
    },
    {
      "sha": "c672fd7a7e",
      "message": "fix: hybrid tag => KNN queries return correct score (issue #1414) (#1490)",
      "date": "2026-10-23",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1490",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c672fd7a7e9de1e655e2de35930fbdd66a8f0fc3"
    },
    {
      "sha": "2c41b1e412",
      "message": "optimized pickle regen from 5 minutes to 15 seconds (#1486)",
      "date": "2026-09-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1486",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2c41b1e412fa5dc6f127b093b58bdcef74784a41"
    },
    {
      "sha": "04e7934755",
      "message": "[BUG] Fix build-dependent FT.HYBRID cosine tests failing in debug builds (#1480)",
      "date": "2026-09-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1480",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/04e7934755ff196e3c14ebb22eb03887c5767032"
    },
    {
      "sha": "41e65646fd",
      "message": "Fix flaky test_vector_registry_advanced_coverage (#1477)",
      "date": "2026-09-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1477",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/41e65646fd65c4919ebfc3fc53bd413b93e2fc83"
    },
    {
      "sha": "207aa05913",
      "message": "Remove continue in OnFlushDBEnded, to async free when recreate fails (#1204)",
      "date": "2026-09-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1204",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/207aa05913eecbcc30425fdbbd356611c9f3f78a"
    },
    {
      "sha": "feccde4ad3",
      "message": "fix: guard HNSW prefetches against empty neighbor lists (#1320)",
      "date": "2026-09-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1320",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/feccde4ad36b9b9acec6c091a4467d64beddba5b"
    },
    {
      "sha": "20efe9774e",
      "message": "Add CODEOWNERS to auto-request team review on all PRs (#1294)",
      "date": "2026-08-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1294",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/20efe9774e1079c1654399935637990a7220362f"
    },
    {
      "sha": "92efaa6004",
      "message": "Fix SIGSEGV in LatencySampler when hdr_init fails (#1230)",
      "date": "2026-08-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1230",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/92efaa60041305ef31b7e20cd6acef523dbd7212"
    },
    {
      "sha": "a9a8b9ad21",
      "message": "Handle kOneReplicaPerShard in GetTargetsForSlot for single-slot indexes (#1226)",
      "date": "2026-07-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1226",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a9a8b9ad2183e59c33b76dd6dd4f210990f42506"
    },
    {
      "sha": "96763ade54",
      "message": "Fix Deferred Reply Placeholders in Active Deferred Buffers (#3578)",
      "date": "2026-05-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3578",
      "commit_url": "https://github.com/valkey-io/valkey/commit/96763ade54998de6002b76a6fc574f050cd0490c"
    },
    {
      "sha": "3570431895",
      "message": "Allow local node to have no primary endpoint (#633)",
      "date": "2026-01-28",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/633",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/3570431895802f0aa02ab1ebec00b480793f20d0"
    },
    {
      "sha": "0d9851fda4",
      "message": "Document SCORE and SORTABLE on FT.CREATE (#394)",
      "date": "2026-01-06",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/394",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/0d9851fda48e8d1bc8badd116ecf887ada3d9389"
    },
    {
      "sha": "1b165430e7",
      "message": "Fix tag OR syntax in hybrid queries and add filter expression tests (#452)",
      "date": "2025-12-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/452",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1b165430e7eda1f70ea1e15234f6660fae735abf"
    },
    {
      "sha": "990efa0ee4",
      "message": "Fix replica crash by using legacy ACL path during replication (#510)",
      "date": "2025-12-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/510",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/990efa0ee4f8b15f452f74bbad68a99e23c73548"
    },
    {
      "sha": "990efa0ee4",
      "message": "Fix replica crash by using legacy ACL path during replication (#510)",
      "date": "2025-12-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/510",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/990efa0ee4f8b15f452f74bbad68a99e23c73548"
    },
    {
      "sha": "cad62657f8",
      "message": "Implement queue wait time aware local node preference in fanout operations (#428)",
      "date": "2025-11-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/428",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cad62657f888dc602d80dad2e991940503aa2f6e"
    },
    {
      "sha": "c2c1e7b953",
      "message": "Revise Save/Restore for true pit snapshot. (#401)",
      "date": "2025-11-22",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/401",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c2c1e7b953f77bc8afa4930bf226e3a2303dba6c"
    },
    {
      "sha": "0b8c620f2a",
      "message": "Update ProcessKeyspaceNotification to not return before trying out all attributes (#489)",
      "date": "2025-11-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/489",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0b8c620f2a5a740192d5042c84ae3362967931fb"
    },
    {
      "sha": "65f6ed48e4",
      "message": "FT.INFO parser (#466)",
      "date": "2025-11-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/466",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/65f6ed48e4c78c3bc31c531d7327a167a084f5bb"
    },
    {
      "sha": "f3f7225feb",
      "message": "RFC for geospatial indexing (#87)",
      "date": "2025-10-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/87",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f3f7225feb221bf7546d529183b6c769fa6b78f2"
    },
    {
      "sha": "090c082a88",
      "message": "prevent Valkey crash when module is loaded twice (#415)",
      "date": "2025-10-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/415",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/090c082a88ae9565068df7440fb0981e87acc617"
    },
    {
      "sha": "80bbbcf6fe",
      "message": "Fix memory leak in deferred reply buffer (#2615)",
      "date": "2025-09-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2615",
      "commit_url": "https://github.com/valkey-io/valkey/commit/80bbbcf6fe321b513b95d68c15d270de4f18edf6"
    },
    {
      "sha": "af2e9a8e0d",
      "message": "added and removed stats and attributes from ft.info (#370)",
      "date": "2025-09-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/370",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/af2e9a8e0d02884a521ed0724a83acfa9f1085b8"
    },
    {
      "sha": "7182af06da",
      "message": "Remove command alloed acl checks is it is already done by Valkey (#387)",
      "date": "2025-09-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/387",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7182af06da90cb341e0fe31af1fcb8dc36df0169"
    },
    {
      "sha": "cac7af75ed",
      "message": "Add configurable thread pool fairness mechanism with comprehensive testing (#362)",
      "date": "2025-09-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/362",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cac7af75ed789f095d10301bf6e7215a37c15067"
    },
    {
      "sha": "fe9b048582",
      "message": "Implement SharedAPI interface that mimics JSON.GET (#71)",
      "date": "2025-08-26",
      "repo": "valkey-json",
      "pr_url": "https://github.com/valkey-io/valkey-json/pull/71",
      "commit_url": "https://github.com/valkey-io/valkey-json/commit/fe9b048582a88a3b4d3c8701394c85f1ca7490a0"
    },
    {
      "sha": "fe9b048582",
      "message": "Implement SharedAPI interface that mimics JSON.GET (#71)",
      "date": "2025-08-26",
      "repo": "valkey-json",
      "pr_url": "https://github.com/valkey-io/valkey-json/pull/71",
      "commit_url": "https://github.com/valkey-io/valkey-json/commit/fe9b048582a88a3b4d3c8701394c85f1ca7490a0"
    },
    {
      "sha": "35be0592c7",
      "message": "Update clang tidy/format github job and apply formatting (#321)",
      "date": "2025-08-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/321",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/35be0592c7fdf8ea374f1e449599d4dc315371e1"
    },
    {
      "sha": "1b26dd10b0",
      "message": "Update Vector HNSW output field format (#312)",
      "date": "2025-08-23",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/312",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1b26dd10b0f33a47620ad046d3de47dbff24252e"
    },
    {
      "sha": "e78b45d1e2",
      "message": "Expose global symbols so that crash dump backtraces are useful (#329)",
      "date": "2025-08-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/329",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e78b45d1e2c3cf0283b1795f927cc43ee9ad350b"
    },
    {
      "sha": "cb39bf3f70",
      "message": "Strip the complete build path from logs (#308)",
      "date": "2025-08-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/308",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cb39bf3f70d20e420392855d280df53d397aab1f"
    },
    {
      "sha": "2d040c3241",
      "message": "Stop impersonating Mozilla (#242)",
      "date": "2025-08-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/242",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2d040c32417451fdc0fed3f809a3a573e123bd27"
    },
    {
      "sha": "a90471352f",
      "message": "Update 3 fields returned type of FT.INFO (#319)",
      "date": "2025-08-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/319",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a90471352ffe202d6f0ab1b9a915e824800e831c"
    },
    {
      "sha": "7b759eb68e",
      "message": "Add gc_stats, cursor_stats, dialect_stats, Index Errors field part for FT.INFO returned fields (#290)",
      "date": "2025-08-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/290",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7b759eb68e6cde9bac458e4302559838a943b021"
    },
    {
      "sha": "7b759eb68e",
      "message": "Add gc_stats, cursor_stats, dialect_stats, Index Errors field part for FT.INFO returned fields (#290)",
      "date": "2025-08-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/290",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7b759eb68e6cde9bac458e4302559838a943b021"
    },
    {
      "sha": "7bea873c04",
      "message": "Adding command flags to match ACL permissions. (#285)",
      "date": "2025-08-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/285",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7bea873c04b092a36f05dacbccdd0ff5fd99f5ac"
    },
    {
      "sha": "e001f91ca6",
      "message": "Fix num_docs not getting reset across a flushall. Add flushall test (#288)",
      "date": "2025-08-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/288",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e001f91ca6b983665056981ff87ca0d8dcedb760"
    },
    {
      "sha": "350fd52742",
      "message": "Update issue templates (#278)",
      "date": "2025-08-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/278",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/350fd5274222c3fb9038b19d5e862b982c752f95"
    },
    {
      "sha": "54ffb1b04a",
      "message": "Add Comprehensive Tests for Time Slice Mutex Metrics (#237)",
      "date": "2025-07-28",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/237",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/54ffb1b04aeb7fc3a9f2deaac1dc6059d2ac364e"
    },
    {
      "sha": "526c4c5856",
      "message": "Fix WrongArity function to wrap command names with single quotes for Valkey consistency (#248)",
      "date": "2025-07-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/248",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/526c4c5856e7a3fb4cb9acb80a993c9aa45d97ba"
    },
    {
      "sha": "64dfbc9894",
      "message": "Adding support for non vector queries (#218)",
      "date": "2025-07-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/218",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/64dfbc9894ca86ee9d7a76c889a7ea341138de4c"
    },
    {
      "sha": "b91e54993e",
      "message": "Rebranding module to use Valkey instead of Redis (#194)",
      "date": "2025-07-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/194",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b91e54993e9468d1ebce9735eb91013710e1140b"
    },
    {
      "sha": "254b2cb53c",
      "message": "Spelling (#173)",
      "date": "2025-06-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/173",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/254b2cb53cad6e21ca2f3d18c0b50fe44f2228bc"
    },
    {
      "sha": "09411fb98c",
      "message": "The module can now be built on macOS (#178)",
      "date": "2025-06-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/178",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/09411fb98c77aef659721e13d41e1e9cb21425af"
    },
    {
      "sha": "0730baaebc",
      "message": "Refactored protobuf generation code (cmake) (#172)",
      "date": "2025-06-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/172",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0730baaebc532b9168e771120a6e9e04602f1fbc"
    },
    {
      "sha": "cd26f4d1da",
      "message": "Fix GetRedisLocalPort function to support TLS (#144)",
      "date": "2025-06-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/144",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cd26f4d1dae82d7b110f9ea0b1aff7208695276c"
    },
    {
      "sha": "cd26f4d1da",
      "message": "Fix GetRedisLocalPort function to support TLS (#144)",
      "date": "2025-06-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/144",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cd26f4d1dae82d7b110f9ea0b1aff7208695276c"
    },
    {
      "sha": "8f17a7c72c",
      "message": "Alpine Linux related fixes (#168)",
      "date": "2025-06-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/168",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8f17a7c72cde52f399a9d017c4974855f2e1ec25"
    },
    {
      "sha": "a835a46398",
      "message": "Fixed drop index bug (#166)",
      "date": "2025-06-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/166",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a835a46398d6a284eb1ef67d3e44cf8f15feaf6b"
    },
    {
      "sha": "316c4265b1",
      "message": "Search trigger for Valkey Extension Automation (#163)",
      "date": "2025-06-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/163",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/316c4265b1ff14285097c9f3b9eceacc5ddf5601"
    },
    {
      "sha": "73f2d5302e",
      "message": "Enable integration tests + ASan (#162)",
      "date": "2025-06-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/162",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/73f2d5302e08e44d0f0b4a840498ab657ad10be6"
    },
    {
      "sha": "4d1dd25390",
      "message": "CI updates (#161)",
      "date": "2025-05-31",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/161",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4d1dd25390317d223a2ee321f9a5aabe12c95c4c"
    },
    {
      "sha": "1a4e2db863",
      "message": "Use a managed pointer for thread safe context in coordinator (#159)",
      "date": "2025-05-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/159",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1a4e2db86326be27390d12e80420a3a6b467329b"
    },
    {
      "sha": "80e3d9a41a",
      "message": "Use differnt ubuntu mirror (#158)",
      "date": "2025-05-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/158",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/80e3d9a41ac9539906d5a8f36e11863423288d2c"
    },
    {
      "sha": "e06cf7a931",
      "message": "Small integ tests fixes (#148)",
      "date": "2025-05-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/148",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e06cf7a931fd845e3a87e7320ae880bb82c5e577"
    },
    {
      "sha": "ef08ab65e0",
      "message": "Module-Config: fix a possibility of of a double free (#149)",
      "date": "2025-05-28",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/149",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ef08ab65e068aa0cde1c66e01822c89524f0f960"
    },
    {
      "sha": "8c3fb12568",
      "message": "Added docs for Valkey Search commands (#275)",
      "date": "2025-05-27",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/275",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/8c3fb12568626647b44a0dcd7e02b8d9e8c9e6ed"
    },
    {
      "sha": "ca578e70b2",
      "message": "Dropped the deprecated `--threads` flag (#146)",
      "date": "2025-05-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/146",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ca578e70b2d34b9dea529abebbd4d6bf475140cc"
    },
    {
      "sha": "2af78ef310",
      "message": "Allow changing the reader/writer threads count at runtime (#129)",
      "date": "2025-05-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/129",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2af78ef31027fd1bfb966bdd906ce65d3f85aab7"
    },
    {
      "sha": "37b90f2eb0",
      "message": "Use background context rather than IO context during Aux save. (#143)",
      "date": "2025-05-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/143",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/37b90f2eb0b5d3e555470d12983cff03bf8fe20a"
    },
    {
      "sha": "3e98740288",
      "message": "Add OOM checking to index backfill (#135)",
      "date": "2025-05-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/135",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/3e9874028831818c191d74ec88221b069601ffee"
    },
    {
      "sha": "6fab2d0340",
      "message": "Remove Google-internal specifics and unused code (#136)",
      "date": "2025-05-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/136",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6fab2d034019517e02fd39bacf351e0a299ff526"
    },
    {
      "sha": "c7c8ac0704",
      "message": "Introduce RFC for RDB format (#28)",
      "date": "2025-05-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/28",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c7c8ac0704a6485738c46425df4bcf2a73609a55"
    },
    {
      "sha": "aea2b9e667",
      "message": "Valkey-Search doc related files (#118)",
      "date": "2025-05-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/118",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/aea2b9e667d0dc7b6f7209517141962f40435f7b"
    },
    {
      "sha": "eff3e03bfa",
      "message": "chore: avoid reserved gid, group name when setup for local dev env (#105)",
      "date": "2025-05-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/105",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/eff3e03bfad48f929863d5e5547e80a662692272"
    },
    {
      "sha": "5e50c97e51",
      "message": "Make backfill batch/block size configurable (#97)",
      "date": "2025-05-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/97",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5e50c97e51f37a41021e766f70795fb4f53e86d8"
    },
    {
      "sha": "8a391acfc3",
      "message": "FT.SEARCH - Update neighbor sorting to always be asc (#104)",
      "date": "2025-05-02",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/104",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8a391acfc39989fe72e69d4f2d234736b73f4f43"
    },
    {
      "sha": "8a391acfc3",
      "message": "FT.SEARCH - Update neighbor sorting to always be asc (#104)",
      "date": "2025-05-02",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/104",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8a391acfc39989fe72e69d4f2d234736b73f4f43"
    },
    {
      "sha": "94ec3e5fb3",
      "message": "More ASan build improvements (#102)",
      "date": "2025-04-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/102",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/94ec3e5fb372a65cf338aa38f66a641f37372e90"
    },
    {
      "sha": "aa37bda431",
      "message": "Add ASAN build option (#100)",
      "date": "2025-04-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/100",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/aa37bda4318c65176abb3c1edeed964a2b2d2a62"
    },
    {
      "sha": "15e26b65e1",
      "message": "Don't suppress error when running python integration tests. (#89)",
      "date": "2025-04-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/89",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/15e26b65e16f59304c1f14aed0324b77e2f98496"
    },
    {
      "sha": "eec38de7fb",
      "message": "allow building with external libs (#85)",
      "date": "2025-04-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/85",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/eec38de7fb0423fb659b451b79a8e3420299e936"
    },
    {
      "sha": "ffa9e8c136",
      "message": "Create placeholder release notes and development versions (#82)",
      "date": "2025-03-31",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/82",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ffa9e8c136ef8c98d15e721130b28ea2415ef04d"
    },
    {
      "sha": "6de50580c8",
      "message": "Update printed binary file path (#84)",
      "date": "2025-03-31",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/84",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6de50580c8e7340b2a09b7d4650c205491844b10"
    },
    {
      "sha": "e0765255a1",
      "message": "Fixed build warning - wrong inculde path (cmake) (#75)",
      "date": "2025-03-31",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/75",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e0765255a1230c9dfcc87dc194f3a3654e73611f"
    },
    {
      "sha": "b01476f453",
      "message": "Implement new RDB format (#68)",
      "date": "2025-03-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/68",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b01476f4531644935b6c3b257fd2afb6e0c9e9fa"
    },
    {
      "sha": "bf3685a48e",
      "message": "Automatically configure threadpool size based on physical cpu core count. (#60)",
      "date": "2025-03-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/60",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/bf3685a48e61c357824d1bc08de90973c32df926"
    },
    {
      "sha": "bf3685a48e",
      "message": "Automatically configure threadpool size based on physical cpu core count. (#60)",
      "date": "2025-03-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/60",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/bf3685a48e61c357824d1bc08de90973c32df926"
    },
    {
      "sha": "bf3685a48e",
      "message": "Automatically configure threadpool size based on physical cpu core count. (#60)",
      "date": "2025-03-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/60",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/bf3685a48e61c357824d1bc08de90973c32df926"
    },
    {
      "sha": "cb1e6a70c2",
      "message": "Fixed crash when loading RDB (#72)",
      "date": "2025-03-19",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/72",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cb1e6a70c2db4d52519b24f2a0a693f94b5c63c4"
    },
    {
      "sha": "5147a35c35",
      "message": "Small ACL fixes (#71)",
      "date": "2025-03-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/71",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5147a35c35b9c3f624a5472d7a967a4af0238e05"
    },
    {
      "sha": "cd8de7f4bb",
      "message": "More CMake / Build improvements (#70)",
      "date": "2025-03-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/70",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cd8de7f4bb165a31bb5f6bdb0da1632bf3327c9c"
    },
    {
      "sha": "ab244e1e2d",
      "message": "Add ACL support to Valkey Search. (#49)",
      "date": "2025-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/49",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ab244e1e2de03c257faa5ab3cdb2e99c6f40b5e1"
    },
    {
      "sha": "f51fd6a62f",
      "message": "Small aarch64 fixes (#65)",
      "date": "2025-03-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/65",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f51fd6a62f0488b2c331c36147cd3805fb785fec"
    },
    {
      "sha": "af1e11c711",
      "message": "doc: Fix error command in the developer document (#51)",
      "date": "2025-03-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/51",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/af1e11c711ba4c27e8ae53327c0ff0707efb4b91"
    },
    {
      "sha": "964a49832f",
      "message": "Ensure that Index names and Prefixes do not have a slot tag (#57)",
      "date": "2025-03-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/57",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/964a49832f77e735e830101c17621e54b662c280"
    },
    {
      "sha": "0805ebcae5",
      "message": "CMake support (#33)",
      "date": "2025-03-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/33",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0805ebcae58cb80ca9806707671cbe5b9890ff43"
    },
    {
      "sha": "2c0062d471",
      "message": "Redesign FT.SEARCH command line parsing in anticipation of merging with future FT.AGGREGATE code. (#29)",
      "date": "2025-02-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/29",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2c0062d471b9071e9e8cafa6d538c45d02f9b54b"
    }
  ]
}

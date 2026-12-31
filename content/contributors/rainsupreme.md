{
  "title": "rainsupreme",
  "login": "rainsupreme",
  "avatar_url": "https://avatars.githubusercontent.com/u/20649182?v=4",
  "score": 251,
  "commit_count": 56,
  "review_count": 195,
  "repos": [
    "valkey",
    "valkey-container",
    "valkey-doc",
    "valkey-io.github.io",
    "valkey-perf-benchmark",
    "valkey-skills"
  ],
  "commit_list": [
    {
      "sha": "6b810b7c93",
      "message": "Fix LeakSanitizer exit hang in tests caused by unconditional SIGCONT (#5136)",
      "date": "2026-12-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5136",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6b810b7c93c2a38c2c70654787792ec8cad93723"
    },
    {
      "sha": "2f51335a6a",
      "message": "Reset per-node slot info before generating slot ranges (#5268)",
      "date": "2026-12-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5268",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2f51335a6a695df3b57a2691eacfe87945e38941"
    },
    {
      "sha": "6def7acd03",
      "message": "Keep key and pattern lengths in size_t for hashing and glob matching (#5267)",
      "date": "2026-12-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5267",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6def7acd03c0fee825a4e331d8824f41b6dbd290"
    },
    {
      "sha": "6abc88aad8",
      "message": "Add a flaky-test checklist to tests/README.md (#4895)",
      "date": "2026-12-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4895",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6abc88aad8dd50735874806a55459c6cf0076dd1"
    },
    {
      "sha": "46737733f0",
      "message": "Fix 9.2 release blog and download page accuracy (#792)",
      "date": "2026-11-19",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/792",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/46737733f0b0891a719ba2a5775b7c5cda516b1c"
    },
    {
      "sha": "180283c3f2",
      "message": "[deflake] Wait for valkey-server to accept connections in external server tests (#5055)",
      "date": "2026-11-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5055",
      "commit_url": "https://github.com/valkey-io/valkey/commit/180283c3f21795794d25682dbb4e22ff2b3bd096"
    },
    {
      "sha": "ae7060ae93",
      "message": "Allow null in SENTINEL GET-PRIMARY-ADDR-BY-NAME reply schema (#5246)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5246",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ae7060ae939a7a960e675cc0492ae36270ed9845"
    },
    {
      "sha": "6dad976b85",
      "message": "Use leaf counts in the zset leaf compaction pause test (#5351)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5351",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6dad976b853ec8fb60ef607df1628a5a819c00a4"
    },
    {
      "sha": "35373fa80b",
      "message": "Compact sparse B+tree leaves inline on the sorted set delete path (#4526)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4526",
      "commit_url": "https://github.com/valkey-io/valkey/commit/35373fa80b3f3429f5fe311123a7758632747dca"
    },
    {
      "sha": "2d84f93bbf",
      "message": "fbtree: count leaves exactly and validate the leaf chain (#5045)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5045",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2d84f93bbf1dcb3fdc656e671c191867cb318e14"
    },
    {
      "sha": "5b7984e900",
      "message": "Revert \"Make unit tests independent of the order they run in\" (#5320)",
      "date": "2026-11-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5320",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5b7984e9005b4deea3467b0b5cfe7a4adc2fa7ff"
    },
    {
      "sha": "67e84ec778",
      "message": "Mark mutually exclusive ZADD and LCS options (#5244)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5244",
      "commit_url": "https://github.com/valkey-io/valkey/commit/67e84ec77854836cb11a9f8b5dd07da4ebfedcfd"
    },
    {
      "sha": "e6c24adda7",
      "message": "Mark HEXPIREAT and HPEXPIREAT timestamps as unix-time (#5245)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5245",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e6c24adda762597eb70bff3241dc1c7817e2ac0e"
    },
    {
      "sha": "425e9f2fb1",
      "message": "Cover HEXPIRE in the hash field count introspection test (#5243)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5243",
      "commit_url": "https://github.com/valkey-io/valkey/commit/425e9f2fb1aef6060e9bfa4c9d74395aa3bee75c"
    },
    {
      "sha": "ce5120736c",
      "message": "deflake ccov: Use _exit() when a child is killed by SIGUSR1 (#4251)",
      "date": "2026-10-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4251",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ce5120736c02c7e8e820aea5d3b2b16c5cad40bc"
    },
    {
      "sha": "d6415e766b",
      "message": "Fix return types of three module API declarations to match definitions (#4676)",
      "date": "2026-09-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4676",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d6415e766b8d0273d7f353eacf4791ed0d4ef1a5"
    },
    {
      "sha": "cd79e02c1c",
      "message": "zset bugfix - Fix btree score range resolution and prefix staleness (#4554)",
      "date": "2026-09-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4554",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cd79e02c1cae0a22b59e3fd1a2c7c8efe79fe5b1"
    },
    {
      "sha": "754d9f15bc",
      "message": "zset bugfix - Fix lex range sentinel handling in the ordered index (#4497)",
      "date": "2026-09-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4497",
      "commit_url": "https://github.com/valkey-io/valkey/commit/754d9f15bcb32fb05c070a2f2389c81d001da9a9"
    },
    {
      "sha": "05df39db5a",
      "message": "Move build-debian-old CI job to Debian Bookworm (#4613)",
      "date": "2026-09-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4613",
      "commit_url": "https://github.com/valkey-io/valkey/commit/05df39db5afc82f37b983d17710ac577d4ef9746"
    },
    {
      "sha": "e1126ce523",
      "message": "valkey-benchmark: remove cross-thread contention from the hot path (#4332)",
      "date": "2026-09-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4332",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e1126ce52381de5f5a54286f7a6f36babac55b3c"
    },
    {
      "sha": "b3b2743bfb",
      "message": "Update sorted set docs: skiplist replaced by B+ tree (#471)",
      "date": "2026-08-20",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/471",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/b3b2743bfb80ec72438f90e97bdbfd3ee7fad003"
    },
    {
      "sha": "9e04ee0ecc",
      "message": "Record environment metadata in benchmark metrics (#55)",
      "date": "2026-08-14",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/55",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/9e04ee0eccbbb559f02e125681f59680e6a840ce"
    },
    {
      "sha": "f439060b6f",
      "message": "Fix test-s390x unit test invocation for release branches (#4177)",
      "date": "2026-07-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4177",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f439060b6fb0f3f2a04617d6843c50cc3b9e3c80"
    },
    {
      "sha": "5074e5ca22",
      "message": "Deflake aofrw child-kill wait and failover completion wait (#4181)",
      "date": "2026-07-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4181",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5074e5ca22125caf62bdaeee5f78df8880d8c1fc"
    },
    {
      "sha": "5c1fc15f3c",
      "message": "Deflake slot-migration replica redirects, dual-channel COB overrun, and HGETEX EXAT notifications (#4157)",
      "date": "2026-07-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4157",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5c1fc15f3c81c93780c52d12aaa39ee29d526bb1"
    },
    {
      "sha": "050b0655a4",
      "message": "Deflake gossip-count and blocking-module-auth assertions (#4156)",
      "date": "2026-07-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4156",
      "commit_url": "https://github.com/valkey-io/valkey/commit/050b0655a4aa82d52c49dc577b26f7602d75d28f"
    },
    {
      "sha": "168c22afd5",
      "message": "Deflake: Harden copy-avoidance obuf tests and replica output-bytes metric test (#4158)",
      "date": "2026-07-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4158",
      "commit_url": "https://github.com/valkey-io/valkey/commit/168c22afd55df6c85ef0db6e0fd7eac462f5f8d1"
    },
    {
      "sha": "ac61c11d0c",
      "message": "Add C-readable test guidelines to unit test README (#4051)",
      "date": "2026-07-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4051",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ac61c11d0cd0b772c204c56ecf170119aababf99"
    },
    {
      "sha": "5ae43a4038",
      "message": "hashtable: scan no-duplicate guarantee and add HasPassedKey API (#3803)",
      "date": "2026-06-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3803",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5ae43a4038465e881332c486a07859b1cb391528"
    },
    {
      "sha": "604dcdb00d",
      "message": "hashtable: disallow insert during safe iteration (fixes #2302) (#3796)",
      "date": "2026-05-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3796",
      "commit_url": "https://github.com/valkey-io/valkey/commit/604dcdb00df81dacf2520ac85fe1c53897fe2baf"
    },
    {
      "sha": "cea9354b56",
      "message": "Big Endian: add daily workflow UT job and fix UTs (#3330)",
      "date": "2026-05-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3330",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cea9354b56128f4353ef4865e9005c78f5cf8fed"
    },
    {
      "sha": "a7d495352a",
      "message": "extra UT",
      "date": "2026-04-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3551",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a7d495352ac0ba724eeec51fd57b615e8e805f52"
    },
    {
      "sha": "8636b0c66d",
      "message": "use 95% interval, fix change% interval to match (#51)",
      "date": "2026-04-04",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/51",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/8636b0c66de175afb8660ce0a891046ce8f8eef8"
    },
    {
      "sha": "d30b9baac6",
      "message": "Robust git ref resolution + integration tests (#50)",
      "date": "2026-03-20",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/50",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/d30b9baac656547bd91ae96d5293286576729b7e"
    },
    {
      "sha": "c9ce3e0919",
      "message": "Fix OOM aborts in large-memory ASAN tests on GitHub runners (#3263)",
      "date": "2026-03-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3263",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c9ce3e09191305a455139f70b7807ebb0549b951"
    },
    {
      "sha": "5133023b98",
      "message": "[DEFLAKE] Deflake replica selection test by relaxing cluster configurations (#3261)",
      "date": "2026-03-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3261",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5133023b9815ec5aef7fac949e3dc9d8d6017c70"
    },
    {
      "sha": "c21689ab4d",
      "message": "[DEFLAKE] Fix flaky block_keyspace_notification pipelining test (#3294)",
      "date": "2026-03-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3294",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c21689ab4d2d80802b8c78a2338dfed3444a0f35"
    },
    {
      "sha": "323ed03540",
      "message": "rename functions - prefix should be zset not zsl (#3278)",
      "date": "2026-03-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3278",
      "commit_url": "https://github.com/valkey-io/valkey/commit/323ed0354070bf456ee83e973154243444c90c4b"
    },
    {
      "sha": "1ee434e63e",
      "message": "Bugfix for GIL deadlock while unloading script engine, reenable memory test in crash report (#3029)",
      "date": "2026-02-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3029",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1ee434e63e46aeb337ede4b5e91e6336f2067d77"
    },
    {
      "sha": "83e07389e0",
      "message": "Workflows use actions/checkout for libbacktrace instead of git clone (#3204)",
      "date": "2026-02-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3204",
      "commit_url": "https://github.com/valkey-io/valkey/commit/83e07389e002d6b4cc0f8fb900bf0537b19331a0"
    },
    {
      "sha": "fd57c2171e",
      "message": "add option to use libbacktrace for backtraces in crash reports (#3034)",
      "date": "2026-02-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3034",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fd57c2171e1fea68ab2d444a556358a448abadec"
    },
    {
      "sha": "9cbe1045d5",
      "message": "Update and pin github actions to full SHAs for supply chain security (#3185)",
      "date": "2026-02-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3185",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9cbe1045d56e150d3d9745217634c37cbfb6ab2b"
    },
    {
      "sha": "278607b746",
      "message": "makefile formatting: split lists onto multiple lines for better readability and easier merging (#3015)",
      "date": "2026-01-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3015",
      "commit_url": "https://github.com/valkey-io/valkey/commit/278607b746235913c8187671ce4ee9412c77148e"
    },
    {
      "sha": "0ee4234506",
      "message": "Remove internal server object pointer overhead in small strings (#2516)",
      "date": "2026-01-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2516",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0ee4234506ba5b37095160047daf75b857171c12"
    },
    {
      "sha": "70196ee20f",
      "message": "Add safe iterator tracking in hashtable to prevents invalid access on hashtable delete (#2807)",
      "date": "2025-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2807",
      "commit_url": "https://github.com/valkey-io/valkey/commit/70196ee20f1b84d5420acfdfe06c354b01c224dd"
    },
    {
      "sha": "01a7657b83",
      "message": "Add --warmup and --duration parameters to valkey-benchmark (#2581)",
      "date": "2025-11-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2581",
      "commit_url": "https://github.com/valkey-io/valkey/commit/01a7657b83a8a08a1c87a8677a4d72c6b35ffc08"
    },
    {
      "sha": "d9382bd9f3",
      "message": "ARM Neon SIMD optimization for hashtable findBucket() (#2573)",
      "date": "2025-09-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2573",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d9382bd9f3cec97a57815e1ad9216aac08b47fbb"
    },
    {
      "sha": "40fe422899",
      "message": "deflake test: relax time requirement in hash ttl test (#2537)",
      "date": "2025-08-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2537",
      "commit_url": "https://github.com/valkey-io/valkey/commit/40fe4228992f39e31f1481f052ed6bc5c090353d"
    },
    {
      "sha": "61b63ab989",
      "message": "[valkey-benchmark] Allow multiple random (or sequential) placeholders and fix zadd --sequential to create expected data (#2102)",
      "date": "2025-07-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2102",
      "commit_url": "https://github.com/valkey-io/valkey/commit/61b63ab989973412c9173a42c91651b079a18f72"
    },
    {
      "sha": "5699c8c05a",
      "message": "Combine range element ranks calculation with range elements search to improve zcount performance (#2129)",
      "date": "2025-06-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2129",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5699c8c05a207dd2590aa37843a60b2131f3a2da"
    },
    {
      "sha": "0af8a120d6",
      "message": "Add --sequential to valkey-benchmark (for populating entire keyspace) (#1839)",
      "date": "2025-04-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1839",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0af8a120d6eeed4836b6f0dc1ad970fa078412d1"
    },
    {
      "sha": "7d2a69d128",
      "message": "Fix defrag when type/encoding changes during scan (#1801)",
      "date": "2025-03-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1801",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7d2a69d128926bafe9600ea41f2d54cd10600063"
    },
    {
      "sha": "aced268c26",
      "message": "Fix ACL regression with renamed commands (#1651)",
      "date": "2025-02-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1651",
      "commit_url": "https://github.com/valkey-io/valkey/commit/aced268c265044b6cbd2a05e1623d6a96b9fd5d6"
    },
    {
      "sha": "d13aad45f4",
      "message": "Replace dict with new hashtable: hash datatype (#1502)",
      "date": "2025-01-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1502",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d13aad45f4701e81fcda44976171bdeaadcb1060"
    },
    {
      "sha": "ab627d6721",
      "message": "Replace dict with new hashtable: sorted set datatype (#1427)",
      "date": "2025-01-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1427",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ab627d6721af65f999ae6a3fac55f6f458b9ee5e"
    },
    {
      "sha": "88942c8e61",
      "message": "Replace dict with new hashtable for sets datatype (#1176)",
      "date": "2024-12-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1176",
      "commit_url": "https://github.com/valkey-io/valkey/commit/88942c8e61b8180c6093010f9260c379e9762790"
    }
  ],
  "review_list": [
    {
      "sha": "a3b46ec5c3",
      "message": "Replace flaky replication flow-control test with unit test (#5323)",
      "date": "2026-12-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5323",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a3b46ec5c37171cc4ca0f0254d52894e0c6bcc0a"
    },
    {
      "sha": "9bf65d1a6a",
      "message": "Prefetch entries in hashtable scan (SCAN, HSCAN, SSCAN, ZSCAN) (#4776)",
      "date": "2026-12-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4776",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9bf65d1a6a14bcbf0ff0c40514725f1f49a0700e"
    },
    {
      "sha": "f21336a1d6",
      "message": "Sanitize CR/LF in shebang and FUNCTION LOAD/RESTORE errors (#4122)",
      "date": "2026-12-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4122",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f21336a1d6a467800fc1dd9a7b31afa6e5c38e47"
    },
    {
      "sha": "de6bb3d901",
      "message": "Fix lpNextRandom() picking an element when none remain (#5725)",
      "date": "2026-12-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5725",
      "commit_url": "https://github.com/valkey-io/valkey/commit/de6bb3d901f9529d2fc5f4cafa3ff372bce67bd2"
    },
    {
      "sha": "3c9aec18b5",
      "message": "Avoid DNS lookups on musl in the Sentinel quoting tests (#5873)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5873",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3c9aec18b5462c815c2b14064c5fd218f51fe5c0"
    },
    {
      "sha": "8522802fe3",
      "message": "Handle aeWait errors in connSocketBlockingConnect (#3603)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3603",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8522802fe32a9b92231c3a1dbf1592aa5722c753"
    },
    {
      "sha": "fb39a9b1a3",
      "message": "Parse the server INFO buffer in place in VM_GetServerInfo (#3991)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3991",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fb39a9b1a3fefb058983ac811e39fcadb42b1875"
    },
    {
      "sha": "38d95997e5",
      "message": "Fix 32-bit atomic linking on powerpc (#663)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/663",
      "commit_url": "https://github.com/valkey-io/valkey/commit/38d95997e514982f757723bfb948d017e5fe844a"
    },
    {
      "sha": "011661c4cb",
      "message": "Fix valkey-benchmark crash with --precision 0 (#5011)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5011",
      "commit_url": "https://github.com/valkey-io/valkey/commit/011661c4cb827f8aefa044b53f27c0f6fd0b7f35"
    },
    {
      "sha": "1738801b1f",
      "message": "Deflake Backlog cursor stays pinned repl-compression test (#5009)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5009",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1738801b1f4599e30f6fb610e3af82c280addcf6"
    },
    {
      "sha": "a808a77aa1",
      "message": "Use batched hashtable lookup for hash TTL queries, GEOPOS and GEOHASH (#4638)",
      "date": "2026-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4638",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a808a77aa16305a17a50cce3dcdfa952abb7d8c9"
    },
    {
      "sha": "a808a77aa1",
      "message": "Use batched hashtable lookup for hash TTL queries, GEOPOS and GEOHASH (#4638)",
      "date": "2026-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4638",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a808a77aa16305a17a50cce3dcdfa952abb7d8c9"
    },
    {
      "sha": "b32e91ebac",
      "message": "Don't finalize a full sync that was cancelled while loading from disk (#5144)",
      "date": "2026-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5144",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b32e91ebac6da6f2ba87f1388afab840a33bde9c"
    },
    {
      "sha": "dbabefa108",
      "message": "Wait synchronously when a write inside EXEC hits an unforeseen key (#5113)",
      "date": "2026-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5113",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dbabefa1083e4683c0bfb8b26ed10905c20026ad"
    },
    {
      "sha": "65b56fb71e",
      "message": "Pin forkless save paths to the dir the save started in (#5106)",
      "date": "2026-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5106",
      "commit_url": "https://github.com/valkey-io/valkey/commit/65b56fb71ec36e5426d477ac33dd8d1f9b7d0f23"
    },
    {
      "sha": "02c3eebc73",
      "message": "Make killAppendOnlyChild wait only for the AOF rewrite child (#5529)",
      "date": "2026-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5529",
      "commit_url": "https://github.com/valkey-io/valkey/commit/02c3eebc73642e6a4b1705d8a4d9933a31cae9e1"
    },
    {
      "sha": "ac4130d401",
      "message": "Keep an IFEQ/IFNE value spelled GET when propagating SET GET (#5090)",
      "date": "2026-11-25",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5090",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ac4130d401a2bf4a2a876910dd59b4206a7ad000"
    },
    {
      "sha": "c28334e47b",
      "message": "Zero module key handle so CloseKey is safe after Call changes key type (#5358)",
      "date": "2026-11-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5358",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c28334e47b7d83b845593750d05bd5f046fa68e1"
    },
    {
      "sha": "d683f33e0a",
      "message": "Use shortest score format in ZSCAN replies (#5097)",
      "date": "2026-11-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5097",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d683f33e0afbcf828e6d799d8a1b6e27875a9c4f"
    },
    {
      "sha": "6357e3dc43",
      "message": "Fix double mutex unlock when shrinking IO threads (#5366)",
      "date": "2026-11-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5366",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6357e3dc4397b966341cc01a5cfbdff95a0932e9"
    },
    {
      "sha": "0bc71f0ea5",
      "message": "Fix build of select and evport ae backends: undeclared UNUSED() (#5299)",
      "date": "2026-11-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5299",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0bc71f0ea535ab2d96bc1bb76b50612e3bb789e7"
    },
    {
      "sha": "9e58c3bea2",
      "message": "Fix flaky FLUSHDB forkless sync test with a to-disk primary save (#5314)",
      "date": "2026-11-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5314",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9e58c3bea205875758b15fe3b712a0bcd4f97f17"
    },
    {
      "sha": "0608ff7472",
      "message": "Fix flaky temp file check in cluster-config-save-behavior test (#5254)",
      "date": "2026-11-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5254",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0608ff74721228fb5ab585acac6a4e827dd990a1"
    },
    {
      "sha": "ac90e4d346",
      "message": "Deflake qbuf fill waits in client-eviction tests (#4377)",
      "date": "2026-11-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4377",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ac90e4d346cead3dcfc3a3c0e35a332bcb189aae"
    },
    {
      "sha": "b4a6e7d698",
      "message": "Join server.log() arguments in linear time (#5104)",
      "date": "2026-11-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5104",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b4a6e7d6980f2f44655aa153649a760f72761031"
    },
    {
      "sha": "bcc6a3ff5a",
      "message": "Fix race and codec hex bug in corrupt dual-channel stream test (#5295)",
      "date": "2026-11-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5295",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bcc6a3ff5ac235270e1f8d3d36fd075ab815e358"
    },
    {
      "sha": "6f6ec61c23",
      "message": "Hold replica load open in dual-channel compression tests (#5076)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5076",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6f6ec61c235a25d07f89d47cf452456f1f069bcf"
    },
    {
      "sha": "81e194d12d",
      "message": "Deflake EXEC keyless redirect test: wait for roles to converge (#4726)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4726",
      "commit_url": "https://github.com/valkey-io/valkey/commit/81e194d12d349e1152b21fe3d2970a2db3f2750a"
    },
    {
      "sha": "1b03cf5e3c",
      "message": "Deflake diskless timeout replica count assertion (#4313)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4313",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1b03cf5e3c77ff1891ec759fef75947daa1db9fd"
    },
    {
      "sha": "5a4ed2e084",
      "message": "Allow null in GEOHASH and OBJECT reply schemas (#5209)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5209",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5a4ed2e08464c2b9d7f8fcd0e17918a0597154de"
    },
    {
      "sha": "838999bd52",
      "message": "Document the design doc process and restructure patch submission (#5062)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5062",
      "commit_url": "https://github.com/valkey-io/valkey/commit/838999bd5258c84a8c4ec4f290afa66a9013cff1"
    },
    {
      "sha": "116e7f9534",
      "message": "Do not adopt the MYSELF flag from a gossip entry (#5134)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5134",
      "commit_url": "https://github.com/valkey-io/valkey/commit/116e7f9534440b7b8d4370a6d3038eb760acbcee"
    },
    {
      "sha": "d5b4fda740",
      "message": "Allow the Lua debugger to start on an empty script (#5117)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5117",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d5b4fda740a4d71eb138ff3722442a9f5f546056"
    },
    {
      "sha": "caf5f2bfc2",
      "message": "Deflake COPY Preserves TTLs test under libc malloc (#4785)",
      "date": "2026-11-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4785",
      "commit_url": "https://github.com/valkey-io/valkey/commit/caf5f2bfc20dd5371d87202ee338b348593e2a1b"
    },
    {
      "sha": "11555f1221",
      "message": "[TEST] Speed up \"client evicted due to client tracking prefixes\" test (#4854)",
      "date": "2026-11-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4854",
      "commit_url": "https://github.com/valkey-io/valkey/commit/11555f12218fcac53a385edb2c4282357d580b34"
    },
    {
      "sha": "f1505f867a",
      "message": "[Coverage] geo - adding coverage for error branches (#4793)",
      "date": "2026-11-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4793",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f1505f867a9276d8654b12182d8a84fd6f220fbf"
    },
    {
      "sha": "aa8d09d6ef",
      "message": "Make unit tests independent of the order they run in (#5258)",
      "date": "2026-11-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5258",
      "commit_url": "https://github.com/valkey-io/valkey/commit/aa8d09d6efb6ae2a78b293c9e95b086fbd631249"
    },
    {
      "sha": "1a9a793c43",
      "message": "Fix flaky \"Failover is not possible without majority agreement\" sentinel test (#5235)",
      "date": "2026-11-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5235",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1a9a793c4336e6b11cc70820dab9f165329a9dd1"
    },
    {
      "sha": "6fc33cfa8b",
      "message": "Isolate \"GEOSEARCH BYPOLYGON standard operations\" test (#5293)",
      "date": "2026-11-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5293",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6fc33cfa8b5c773997171a72b85dd52a0dafe73f"
    },
    {
      "sha": "c86f6ee511",
      "message": "Free valkey-cli test hint before exiting (#5274)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5274",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c86f6ee511e1a36488feb3b8e62093e69195d332"
    },
    {
      "sha": "4d60ee06fa",
      "message": "Make Sentinel down-conditions quorum self-contained (#5275)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5275",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4d60ee06fa8d185326b679e0812ba2ca558e1da6"
    },
    {
      "sha": "450c3fffd6",
      "message": "Make path hash tests compatible with Tcl 8.5 (#5276)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5276",
      "commit_url": "https://github.com/valkey-io/valkey/commit/450c3fffd6201086c96c7132f666b9d35ac64381"
    },
    {
      "sha": "71a43e9dd1",
      "message": "Return an empty string from lm_asprintf() when vsnprintf() fails (#5122)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5122",
      "commit_url": "https://github.com/valkey-io/valkey/commit/71a43e9dd13afe376eea748fb501058c48901265"
    },
    {
      "sha": "9f05a35a6b",
      "message": "Rehash in proportion to scan work when sampling a shrinking hashtable (#5170)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5170",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9f05a35a6b71aa765553cc64fcea689d5111d40e"
    },
    {
      "sha": "4500d5824f",
      "message": "Fix hllSparseSet aborting on SDS_TYPE_5 strings when deltalen is zero (#5138)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5138",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4500d5824f70955e729945a1cf8d29a11294b9e9"
    },
    {
      "sha": "99f5a75f49",
      "message": "Reject sparse HLLs that end in a truncated XZERO opcode (#5124)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5124",
      "commit_url": "https://github.com/valkey-io/valkey/commit/99f5a75f49d3742e05889057af2f352df052f2f0"
    },
    {
      "sha": "99f5a75f49",
      "message": "Reject sparse HLLs that end in a truncated XZERO opcode (#5124)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5124",
      "commit_url": "https://github.com/valkey-io/valkey/commit/99f5a75f49d3742e05889057af2f352df052f2f0"
    },
    {
      "sha": "d0f45c1104",
      "message": "Free functions ctx synchronously when its engine state is not handed over (#5105)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5105",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d0f45c1104f3e4ff368593397b72d9806e0ab98d"
    },
    {
      "sha": "d142467e92",
      "message": "Only resume a hash defrag scan from the hash scanner's own cursor (#5164)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5164",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d142467e9231b3148c308334c31e5d76869254f9"
    },
    {
      "sha": "e59ba66ec8",
      "message": "Treat a replica with no known primary as owning no slots (#5184)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5184",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e59ba66ec82e8edec1de3d143a3bf134a94b4a08"
    },
    {
      "sha": "3cdf86c0bb",
      "message": "functions: key per-engine stats by registered name, not shebang text (#5115)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5115",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3cdf86c0bbf2c6374b4ba2d80b4d319466df37d2"
    },
    {
      "sha": "ff117b00af",
      "message": "Dirty every client WATCHing a key that was expired at WATCH time (#5169)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5169",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ff117b00afd6d068f20e8d4e51f8b0624bda0533"
    },
    {
      "sha": "c921c0a3d0",
      "message": "Free the ACL log object when the ACL log is disabled (#5162)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5162",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c921c0a3d0c1dc5e11960dbebdbdedb1bd01a041"
    },
    {
      "sha": "94c716abb5",
      "message": "Fail CONFIG REWRITE when the old config file reads short (#5158)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5158",
      "commit_url": "https://github.com/valkey-io/valkey/commit/94c716abb583e472ac390b5056c266808dfa47f4"
    },
    {
      "sha": "439d297a67",
      "message": "Reject ValkeyModule_Calloc requests whose nmemb * size overflows (#5155)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5155",
      "commit_url": "https://github.com/valkey-io/valkey/commit/439d297a67f55e9d2929cac10239dd35b0643bbe"
    },
    {
      "sha": "88c77ea816",
      "message": "Check for an attribute reply in RM_CallReplyAttributeElement (#5157)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5157",
      "commit_url": "https://github.com/valkey-io/valkey/commit/88c77ea816af68d16917b6072580c246c7b38146"
    },
    {
      "sha": "2b1fc8c1f7",
      "message": "Skip throttled clients in processPendingCommandAndInputBuffer (#5160)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5160",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2b1fc8c1f7ad4b490d3259b87347791d379ee99e"
    },
    {
      "sha": "fb22585dc7",
      "message": "Fix integer overflow in SORT BY/GET pattern key substitution (#5146)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5146",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fb22585dc7f42102e7c9e8a9574b60faacd8e093"
    },
    {
      "sha": "7035f412c0",
      "message": "Drop repeated EX/PX/EXAT when propagating HSETEX and MSETEX (#5088)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5088",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7035f412c0242774113b8a66e66f653ea68d9399"
    },
    {
      "sha": "67bf7c3d86",
      "message": "Share the Lua hook between coroutines so SCRIPT KILL reaches them all (#5108)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5108",
      "commit_url": "https://github.com/valkey-io/valkey/commit/67bf7c3d86d908bda24a389e11e7317e0ba4cff8"
    },
    {
      "sha": "b47c9632ec",
      "message": "Treat key specs that start past the last argument as matching no keys (#5087)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5087",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b47c9632ecd01d605ec276a8e84979f1edac0c2a"
    },
    {
      "sha": "d800336542",
      "message": "Fix SENTINEL SIMULATE-FAILURE argument metadata (#5208)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5208",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d800336542f8fa9fc8f125efb1c50f94a3e03b3a"
    },
    {
      "sha": "0d089ef9b9",
      "message": "Mark RESTORE IDLETIME and FREQ as mutually exclusive (#5212)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5212",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0d089ef9b9c4c1b5e0bae751c595c714f79a6ac2"
    },
    {
      "sha": "8519d0c27f",
      "message": "Fill unmatched postponed reply lengths left by a module (#5159)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5159",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8519d0c27f7bb348809075205ce0d64a05f48574"
    },
    {
      "sha": "19c3a82f2f",
      "message": "Let FLUSHALL and SHUTDOWN cancel a forkless save that is closing its file (#5121)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5121",
      "commit_url": "https://github.com/valkey-io/valkey/commit/19c3a82f2fd7422e10f61626dd91468c9d46a517"
    },
    {
      "sha": "c30596075c",
      "message": "Notify forkless iteration of SWAPDB from the swap itself (#5116)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5116",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c30596075ce09532daf81161d62a1fc6fe9b678f"
    },
    {
      "sha": "0bfc99f586",
      "message": "Read Lua error table fields without invoking metamethods (#5118)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5118",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0bfc99f5869d95936ba2f56bfc8ed80717e34513"
    },
    {
      "sha": "40fb246f5a",
      "message": "Represent valid expiry condition combinations in command metadata (#5213)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5213",
      "commit_url": "https://github.com/valkey-io/valkey/commit/40fb246f5abbefae4e9fc1b15fe810176840ea4a"
    },
    {
      "sha": "7dfa61e043",
      "message": "Script debugger: reset *argc on partial-read exit to fix server crash in SYNC mode (#5127)",
      "date": "2026-11-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5127",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7dfa61e04390990da64b9e982c3b0fc0da8c7c82"
    },
    {
      "sha": "41fb27b2f4",
      "message": "Propagate PFADD elements applied before an INVALIDOBJ error (#5128)",
      "date": "2026-11-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5128",
      "commit_url": "https://github.com/valkey-io/valkey/commit/41fb27b2f47d09bf03f4cafbc4d706ef46f9fdd9"
    },
    {
      "sha": "1f88b16b20",
      "message": "Mark sorted-set increments and weights as doubles (#5210)",
      "date": "2026-11-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5210",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1f88b16b2063b98323512a5cd62b902ae5c96c86"
    },
    {
      "sha": "8e0b719252",
      "message": "Keep module global defrag resume state valid across MODULE UNLOAD (#5154)",
      "date": "2026-11-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5154",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8e0b7192523998b24f1d4f529a13a953967803cb"
    },
    {
      "sha": "e581052a60",
      "message": "Bound PHDELPREFIX temporary path copies in bytes (#5179)",
      "date": "2026-10-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5179",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e581052a6007a0e12cdd8808391b5c745c915037"
    },
    {
      "sha": "eaafdf0c7c",
      "message": "Don't queue a blocked primary when a timed-out script ends (#5150)",
      "date": "2026-10-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5150",
      "commit_url": "https://github.com/valkey-io/valkey/commit/eaafdf0c7cb03c2aafe0a03c35a002ccaaa39458"
    },
    {
      "sha": "eb29e25643",
      "message": "Keep sds lengths in size_t when comparing and caching keys (#5133)",
      "date": "2026-10-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5133",
      "commit_url": "https://github.com/valkey-io/valkey/commit/eb29e2564332734ce118241aa1180237755e065e"
    },
    {
      "sha": "3350565b36",
      "message": "Allow user to pass testing option via make file & use that to dump logs in coverage job (#5148)",
      "date": "2026-10-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5148",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3350565b366d0c38d8ce2054b045a0ec964a9474"
    },
    {
      "sha": "255018c000",
      "message": "Fix module blocking of RESP3 Pub/Sub clients (#4863)",
      "date": "2026-10-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4863",
      "commit_url": "https://github.com/valkey-io/valkey/commit/255018c000bebdfbaf033a6c7031977ae20e9e5b"
    },
    {
      "sha": "692e57e6f7",
      "message": "strengthen forkless PEXPIRE test (#5049)",
      "date": "2026-10-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5049",
      "commit_url": "https://github.com/valkey-io/valkey/commit/692e57e6f70989ab750a04bbc33520f62d96e667"
    },
    {
      "sha": "25d3b7d9e7",
      "message": "Match listpack for lex range commands on mixed-score btree zsets (#4954)",
      "date": "2026-10-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4954",
      "commit_url": "https://github.com/valkey-io/valkey/commit/25d3b7d9e79f17d291c8f9b4b26383404b4bdce6"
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
      "sha": "7c950b1ed7",
      "message": "Fix CI failures on clang-format due to OS changes on the runner Image (#5029)",
      "date": "2026-10-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5029",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7c950b1ed7d1ce7e9b5c47bf9921250b8cee71a6"
    },
    {
      "sha": "de4b2c198a",
      "message": "Add static specifier to the internal functions of HLL (#2496)",
      "date": "2026-10-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2496",
      "commit_url": "https://github.com/valkey-io/valkey/commit/de4b2c198a73b3bdeda3e1b1ac18cc09aaaee49c"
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
      "sha": "aaeee8d5b1",
      "message": "bgiteration: remove from early-iterate on key-delete",
      "date": "2026-10-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4996",
      "commit_url": "https://github.com/valkey-io/valkey/commit/aaeee8d5b17d490a9490a83407591d746d4d4051"
    },
    {
      "sha": "5c6a0cdcf3",
      "message": "Fix ZINTER/ZINTERSTORE score when a weighted term is 0*inf (#4997)",
      "date": "2026-10-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4997",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5c6a0cdcf3209e7a14c376fe01ac278675c43423"
    },
    {
      "sha": "a4e5b695ad",
      "message": "chore: update stale skiplist comments to the ordered index(#4911)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4911",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a4e5b695adaafbe65a61697bb23e9848e92f74c1"
    },
    {
      "sha": "e283addef5",
      "message": "Hold no descriptor on nodes.conf when rename() publishes it (#4489)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4489",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e283addef552ce5f2a80931c6aab588aeb7aa2bb"
    },
    {
      "sha": "5f38f9e897",
      "message": "Spelling 4 (#2241)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2241",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5f38f9e89716933a0e5997582bc90989c82a8f81"
    },
    {
      "sha": "5f38f9e897",
      "message": "Spelling 4 (#2241)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2241",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5f38f9e89716933a0e5997582bc90989c82a8f81"
    },
    {
      "sha": "9a029ba836",
      "message": "Fix typos in comments and rename TimedOut/Sparkline functions and tests (#2252)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2252",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9a029ba836353fd38ce337f83c4383f7fefaf367"
    },
    {
      "sha": "9a029ba836",
      "message": "Fix typos in comments and rename TimedOut/Sparkline functions and tests (#2252)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2252",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9a029ba836353fd38ce337f83c4383f7fefaf367"
    },
    {
      "sha": "6b8dfd83c6",
      "message": "spelling: cannot (#2242)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2242",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6b8dfd83c6917399b619f5ff5362414ed25ca45a"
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
      "sha": "8b73b97349",
      "message": "Fix false sharing in per-thread memory usage counters (#4107)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4107",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8b73b9734965c6c6622cbf8c69f4859831e22a8a"
    },
    {
      "sha": "9d21c19f69",
      "message": "[Test] Add automatic per-test cleanup to the Tcl test framework (#4871)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4871",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9d21c19f69ce72752391138d601887874509e5c7"
    },
    {
      "sha": "bc7ceb79a2",
      "message": "Fix grammatical typo \"This functions\" in code comments (#3728)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3728",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bc7ceb79a28c4a5188069115164b42c48074e9a9"
    },
    {
      "sha": "c1ed73bfc0",
      "message": "Fix typos in comments and rename VALKEY_SANITAIZER_* CMake variables (#2250)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2250",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c1ed73bfc03f0788cb7fb3b2e32993d183289691"
    },
    {
      "sha": "4a698691cf",
      "message": "spelling: ; otherwise, (#2238)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2238",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4a698691cf574f9875362fb520c6cc70b238d1e1"
    },
    {
      "sha": "45ec67c307",
      "message": "Fix HSETEX and HGETEX when the key is named \"fields\" (#4945)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4945",
      "commit_url": "https://github.com/valkey-io/valkey/commit/45ec67c3074562de0d6d0be56b44e6ef1a72f819"
    },
    {
      "sha": "7db2df1f79",
      "message": "CI: avoid installing LTTng kernel modules in UST job (#4967)",
      "date": "2026-10-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4967",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7db2df1f79f45e2fb0f0d4e16514f2010b8c15b9"
    },
    {
      "sha": "bce52d39fa",
      "message": "Return empty result for a negative LIMIT offset in zset range commands (#4637)",
      "date": "2026-10-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4637",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bce52d39fadb0c94da4513c4a1b194f317409851"
    },
    {
      "sha": "f2e5af9f17",
      "message": "Restore hex float parsing for sorted set scores (#4875)",
      "date": "2026-10-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4875",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f2e5af9f175f92e3715db9b35106804a1f5f98ec"
    },
    {
      "sha": "e8ddf8d0bc",
      "message": "Fix module zset range steps re-returning the current element on btree keys (#4645)",
      "date": "2026-10-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4645",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e8ddf8d0bcee510e4cbbf6a06b383e6527972b66"
    },
    {
      "sha": "e401d52d72",
      "message": "Reject bare \"(\" and empty string in zset score ranges (#4054)",
      "date": "2026-10-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4054",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e401d52d7261cbde9cb47a0836d64b27364e062b"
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
      "sha": "0704408262",
      "message": "aof: write directly to server.aof_buf in feedAppendOnlyFile (#3496)",
      "date": "2026-10-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3496",
      "commit_url": "https://github.com/valkey-io/valkey/commit/070440826261994f8133a2914010f16f821e2e09"
    },
    {
      "sha": "d87001320d",
      "message": "Allow `vset` to track size pre-emptively (#4829)",
      "date": "2026-10-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4829",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d87001320d7e53d633e823ebb614c091059d6167"
    },
    {
      "sha": "035b8d61d0",
      "message": "Fix btree zset lex seek, NaN score bounds and a root prefix leak (#4644)",
      "date": "2026-10-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4644",
      "commit_url": "https://github.com/valkey-io/valkey/commit/035b8d61d0e8fc3558e566ec76088c07562b080c"
    },
    {
      "sha": "035b8d61d0",
      "message": "Fix btree zset lex seek, NaN score bounds and a root prefix leak (#4644)",
      "date": "2026-10-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4644",
      "commit_url": "https://github.com/valkey-io/valkey/commit/035b8d61d0e8fc3558e566ec76088c07562b080c"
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
      "sha": "ff9481cfbe",
      "message": "Restore replica flow control with I/O threads enabled (#4765)",
      "date": "2026-10-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4765",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ff9481cfbee0ebb3237404705e3e8fc6cf122f8c"
    },
    {
      "sha": "3293091659",
      "message": "Fix valkey-benchmark spin on would-block writes (#4567)",
      "date": "2026-09-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4567",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3293091659be29ae2df8ee110409370d4563ef74"
    },
    {
      "sha": "936a6cd187",
      "message": "Let custom-server-configs override non-protected server defaults (#93)",
      "date": "2026-09-30",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/93",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/936a6cd1874b52641e65f72b09a86165855b5293"
    },
    {
      "sha": "094a6445e9",
      "message": "Add benchmark_args scenario key for valkey-benchmark flag passthrough (#90)",
      "date": "2026-09-28",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/90",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/094a6445e9b52f9bb6beb65a613c99239e8d71da"
    },
    {
      "sha": "03f0c4b99a",
      "message": "Fix sorted-set backlink test isolation (#4756)",
      "date": "2026-09-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4756",
      "commit_url": "https://github.com/valkey-io/valkey/commit/03f0c4b99ae30eef64ce3ca06ddd798a50ba1a70"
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
      "sha": "06d4c3b79d",
      "message": "Fix wait for slot migration completion before checking DBSIZE (#4366)",
      "date": "2026-09-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4366",
      "commit_url": "https://github.com/valkey-io/valkey/commit/06d4c3b79db4cc3a277d16a4a781189e7d8cf6f5"
    },
    {
      "sha": "089321adf5",
      "message": "perf: combined post-command pending-work gate in afterCommand() (#4257)",
      "date": "2026-09-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4257",
      "commit_url": "https://github.com/valkey-io/valkey/commit/089321adf5a72591c8508e3f6dca957d463e1691"
    },
    {
      "sha": "2d44c74996",
      "message": "Nested prefetching for hash and zset inner hashtables (#3940)",
      "date": "2026-09-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3940",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2d44c749967d1a18138d56e6137a93da2d698976"
    },
    {
      "sha": "f1addd8f39",
      "message": "Use BIO thread for cluster config saving in cluster-config-save-behavior best-effort mode (#2555)",
      "date": "2026-09-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2555",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f1addd8f393b14b7968644a1ee9174a69c9e4a49"
    },
    {
      "sha": "b8bc42c71d",
      "message": "Unify basic and test_groups configs into a single execution path (#83)",
      "date": "2026-08-27",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/83",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/b8bc42c71dc82c6a42c2c7a3d14b50f06dc2f9ca"
    },
    {
      "sha": "94f61e4491",
      "message": "Fix writeable typo in an expire test name (#4499)",
      "date": "2026-08-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4499",
      "commit_url": "https://github.com/valkey-io/valkey/commit/94f61e4491e6c4422cb85d1a78d0437213b36fc0"
    },
    {
      "sha": "8df9c328fa",
      "message": "Add blog post: Valkey 9.1 Memory Efficiency (#594)",
      "date": "2026-08-13",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/594",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/8df9c328fa3ce880552b0080a1dc2e607c211054"
    },
    {
      "sha": "cc45d0637a",
      "message": "Fix various typos around otherwise with a comma",
      "date": "2026-08-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2248",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cc45d0637a00d59d41cd1e1315de1ced19e78982"
    },
    {
      "sha": "2c38467d3b",
      "message": "Fixes grammatical and spelling errors (#2249)",
      "date": "2026-08-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2249",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2c38467d3bed09c9e3b8aa7476cde83b3e5c15f3"
    },
    {
      "sha": "975cfc1020",
      "message": "Correct spelling in module cleanup, command docs, source comments, and Tcl tests (#2243)",
      "date": "2026-08-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2243",
      "commit_url": "https://github.com/valkey-io/valkey/commit/975cfc1020fc9adaa6681c551e6a7362b74a4b85"
    },
    {
      "sha": "975cfc1020",
      "message": "Correct spelling in module cleanup, command docs, source comments, and Tcl tests (#2243)",
      "date": "2026-08-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2243",
      "commit_url": "https://github.com/valkey-io/valkey/commit/975cfc1020fc9adaa6681c551e6a7362b74a4b85"
    },
    {
      "sha": "875696ffec",
      "message": "Clear the redaction bitmap between commands in a transaction (#4323)",
      "date": "2026-08-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4323",
      "commit_url": "https://github.com/valkey-io/valkey/commit/875696ffec88b34493fb931251c1711d779dcad4"
    },
    {
      "sha": "94d221cdde",
      "message": "Spelling 7 (#2244)",
      "date": "2026-08-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2244",
      "commit_url": "https://github.com/valkey-io/valkey/commit/94d221cdde3890cf30baf285184a8e863641a67d"
    },
    {
      "sha": "28aa048e25",
      "message": "Fix garbage earliest-expiry read in vsetEstimatedEarliestExpiry RAX path (#3956)",
      "date": "2026-08-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3956",
      "commit_url": "https://github.com/valkey-io/valkey/commit/28aa048e250b73cc868b8ae44dbd2682e14fef9d"
    },
    {
      "sha": "0adff5c1a5",
      "message": "fix: update maxmemory test to account for SDS pre-allocation memory (#3465)",
      "date": "2026-08-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3465",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0adff5c1a5809c80dcbe13b4a49ecc8aec33f97d"
    },
    {
      "sha": "0adff5c1a5",
      "message": "fix: update maxmemory test to account for SDS pre-allocation memory (#3465)",
      "date": "2026-08-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3465",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0adff5c1a5809c80dcbe13b4a49ecc8aec33f97d"
    },
    {
      "sha": "69cd2ef98e",
      "message": "Deflake \"Replica output bytes metric\" with atomic stats capture (#4102)",
      "date": "2026-07-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4102",
      "commit_url": "https://github.com/valkey-io/valkey/commit/69cd2ef98ed88f72ae2b74433e348531ed78bfd7"
    },
    {
      "sha": "99afc7f6f4",
      "message": "Added libbacktrace support for alpine (#139)",
      "date": "2026-07-14",
      "repo": "valkey-container",
      "pr_url": "https://github.com/valkey-io/valkey-container/pull/139",
      "commit_url": "https://github.com/valkey-io/valkey-container/commit/99afc7f6f40d16c058852a0ac27ca3ef1c478886"
    },
    {
      "sha": "7b30bcbd7c",
      "message": "Deflake io-threads test by anchoring active-time bound to a per-reactivation baseline (#3764)",
      "date": "2026-07-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3764",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7b30bcbd7ce2c2acc1a1db7964aa58af225898a2"
    },
    {
      "sha": "8d7e713d31",
      "message": "Add libbacktrace fallback for stack traces on musl/Alpine (#3581)",
      "date": "2026-07-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3581",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8d7e713d31a7973f17c95307df0727ecd2efe3c6"
    },
    {
      "sha": "8d7e713d31",
      "message": "Add libbacktrace fallback for stack traces on musl/Alpine (#3581)",
      "date": "2026-07-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3581",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8d7e713d31a7973f17c95307df0727ecd2efe3c6"
    },
    {
      "sha": "8eca03b005",
      "message": "Preparations to make serverObject (robj) opaque (#3149)",
      "date": "2026-07-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3149",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8eca03b005c3b9298366b9ccffe72c1e68c58e59"
    },
    {
      "sha": "0b90c3055a",
      "message": "docs: add COPYING, CONTRIBUTING.md, CODEOWNERS (#13)",
      "date": "2026-07-01",
      "repo": "valkey-skills",
      "pr_url": "https://github.com/valkey-io/valkey-skills/pull/13",
      "commit_url": "https://github.com/valkey-io/valkey-skills/commit/0b90c3055a6c97316c506c984aae30d5130864b0"
    },
    {
      "sha": "89acf99bf5",
      "message": "docs: README - why skills, what's in it, install (#12)",
      "date": "2026-07-01",
      "repo": "valkey-skills",
      "pr_url": "https://github.com/valkey-io/valkey-skills/pull/12",
      "commit_url": "https://github.com/valkey-io/valkey-skills/commit/89acf99bf5e5646c91559c3fa854db0b3008ef45"
    },
    {
      "sha": "5b690cefd6",
      "message": "Deflake diskless timeout rdb pipe test by tolerating either timeout-disconnect branch (#3772)",
      "date": "2026-06-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3772",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5b690cefd6cad707a748879c2bab6b72e18efcb7"
    },
    {
      "sha": "03b8a64581",
      "message": "Add Grafana dashboard GitOps sync via gcx + enable kubernetesDashboards (#59)",
      "date": "2026-06-29",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/59",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/03b8a645814d88ef73340e6911216adca64c3c30"
    },
    {
      "sha": "6ac85d0820",
      "message": "Remove unused dict callback parameter from functionReset and related functions (#3357)",
      "date": "2026-06-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3357",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6ac85d08208246f3b75c37f943cc81ed5b978859"
    },
    {
      "sha": "bee30d47de",
      "message": "Extend zmalloc_purge to also trim the libc main arena (#3640)",
      "date": "2026-06-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3640",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bee30d47de7af7a167ffef862b8aef532f9b0a18"
    },
    {
      "sha": "436dcaeee9",
      "message": "Improve maintainability for kvstoreScan (#3588)",
      "date": "2026-06-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3588",
      "commit_url": "https://github.com/valkey-io/valkey/commit/436dcaeee95a9f38e8326049a7175e5e2929c7f1"
    },
    {
      "sha": "12e12c6cb5",
      "message": "Add on-demand parameterized benchmark workflow for PRs (#3433)",
      "date": "2026-05-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3433",
      "commit_url": "https://github.com/valkey-io/valkey/commit/12e12c6cb56d77e5bb26d2adae8777ec183897f0"
    },
    {
      "sha": "ddadbdf5df",
      "message": "docs: Add clang-format setup and usage instructions to CONTRIBUTING.md (#3590)",
      "date": "2026-05-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3590",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ddadbdf5df2dc3c2f6af67e21091a77b548e9021"
    },
    {
      "sha": "89b7baa598",
      "message": "Speed up cluster startup by 10 seconds (#3606)",
      "date": "2026-05-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3606",
      "commit_url": "https://github.com/valkey-io/valkey/commit/89b7baa598b177286572e0784a4391810910f3d2"
    },
    {
      "sha": "9669b26706",
      "message": "Reduce latency spikes during rehashing via incremental page release (#3481)",
      "date": "2026-05-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3481",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9669b26706a0a3992e027460da2b544defdeb2ac"
    },
    {
      "sha": "8891441ab9",
      "message": "Fix checkPrefixCollisionsOrReply returning non-zero on self-overlap (#3583)",
      "date": "2026-05-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3583",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8891441ab9fd3a75c3023ab87383793d9c5704fe"
    },
    {
      "sha": "54bdf5737b",
      "message": "Handle NULL pointer in streamTrim listpack delta calculation (#3591)",
      "date": "2026-05-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3591",
      "commit_url": "https://github.com/valkey-io/valkey/commit/54bdf5737b3a4d9109d0b7ec6ad37e9adb52cb5a"
    },
    {
      "sha": "7e2a2f7c4a",
      "message": "fix(cluster): Remove per-call srand in clusterManagerNodePrimaryRandom (#3586)",
      "date": "2026-04-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3586",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7e2a2f7c4a394cf27ebaa3dc7106a8337a8ddf72"
    },
    {
      "sha": "39036c7c06",
      "message": "Add structured datasets loading capability in valkey benchmark (#2823)",
      "date": "2026-04-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2823",
      "commit_url": "https://github.com/valkey-io/valkey/commit/39036c7c06f4ac1942aa7a36058cc79e555c9fde"
    },
    {
      "sha": "39036c7c06",
      "message": "Add structured datasets loading capability in valkey benchmark (#2823)",
      "date": "2026-04-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2823",
      "commit_url": "https://github.com/valkey-io/valkey/commit/39036c7c06f4ac1942aa7a36058cc79e555c9fde"
    },
    {
      "sha": "bf4cd04e24",
      "message": "Pass --cluster to valkey-benchmark in cluster mode (#53)",
      "date": "2026-04-13",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/53",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/bf4cd04e241bd32ac2b8aec50ebc46dd8932dc42"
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
      "sha": "034d16ac44",
      "message": "Increase embedded string threshold from 64 to 128 bytes (#3397)",
      "date": "2026-04-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3397",
      "commit_url": "https://github.com/valkey-io/valkey/commit/034d16ac44e8f722b26d30ea7be9422427092d05"
    },
    {
      "sha": "1db8bab508",
      "message": "Big endian bitmap byte order mismatch fix (#3401)",
      "date": "2026-04-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3401",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1db8bab50851cc22aa97d91aeccb4b8385be1672"
    },
    {
      "sha": "fb655dbf5c",
      "message": "Replace dict with thin wrapper around hashtable (#3366)",
      "date": "2026-04-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3366",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fb655dbf5cfaf254e0b8bb6617f1f734dbebc07d"
    },
    {
      "sha": "2e12d27b97",
      "message": "Increase timeout in flaky \"failover immediately\" test case (#3424)",
      "date": "2026-04-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3424",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2e12d27b97f5bda8400275f66ae7838516912544"
    },
    {
      "sha": "60c1b0b86b",
      "message": "ARM NEON SIMD optimization for pvFind() in vset.c (#3033)",
      "date": "2026-03-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3033",
      "commit_url": "https://github.com/valkey-io/valkey/commit/60c1b0b86bdbab4e80af38db6dd98928aa3909bf"
    },
    {
      "sha": "07554d34d1",
      "message": "Upload all benchmark artifacts including server logs  (#3388)",
      "date": "2026-03-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3388",
      "commit_url": "https://github.com/valkey-io/valkey/commit/07554d34d16e7ffa16552dbdb33cb3ba610c73e9"
    },
    {
      "sha": "b358c3af51",
      "message": "Change read commands for SET and ZSET (#7)",
      "date": "2026-03-17",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/7",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/b358c3af5132f72cfedd1ea2b00f884c4db786f9"
    },
    {
      "sha": "6c329dfe2c",
      "message": "Weekly tests branches are not honored on scheduled workflow (#3340)",
      "date": "2026-03-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3340",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6c329dfe2c02d09b276fd5617acdb31e6169ebc1"
    },
    {
      "sha": "b58083d9e9",
      "message": "Optimize streams range hot path (#3002)",
      "date": "2026-03-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3002",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b58083d9e906f9fdd0d694d77d1ebf9a8a677eda"
    },
    {
      "sha": "a8922c9f8b",
      "message": "Add unit test suite for pure logic functions (#42)",
      "date": "2026-03-10",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/42",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/a8922c9f8ba2c0969e22b37be523344e4cda8742"
    },
    {
      "sha": "661c62f7a9",
      "message": "Fix weekly release runs checking out unstable in daily workflow (#3295)",
      "date": "2026-03-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3295",
      "commit_url": "https://github.com/valkey-io/valkey/commit/661c62f7a972c0080a3667262471d00e026ce2dd"
    },
    {
      "sha": "52a94f710a",
      "message": "Add gtest dependencies to unit test workflows (#3270)",
      "date": "2026-02-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3270",
      "commit_url": "https://github.com/valkey-io/valkey/commit/52a94f710afbf8744914e89178ee369cf4871e6a"
    },
    {
      "sha": "75fb0e6cbb",
      "message": "Deflake Restart target replica during migration (without save) causes success test (#3226)",
      "date": "2026-02-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3226",
      "commit_url": "https://github.com/valkey-io/valkey/commit/75fb0e6cbb7ce7e6762951b6b97083c433e5b4c1"
    },
    {
      "sha": "4dee322ede",
      "message": "Fix flake dual-channel-replication primary gets cob overrun before established psync test (#3242)",
      "date": "2026-02-25",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3242",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4dee322edeb9c96029d89cfaf1600abad2afead0"
    },
    {
      "sha": "b00c9367ff",
      "message": "Always untrack initialized safe iterator (#3223)",
      "date": "2026-02-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3223",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b00c9367fff999188361aebba32c8732729e1178"
    },
    {
      "sha": "48419e46ea",
      "message": "Enable USE_LIBBACKTRACE Across CI and Fix Alpine Builds (#3213)",
      "date": "2026-02-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3213",
      "commit_url": "https://github.com/valkey-io/valkey/commit/48419e46ea245cce1c21933c3637c22b0476e842"
    },
    {
      "sha": "920bf128b6",
      "message": "Optimize skiplist query efficiency by embedding the skiplist header (#2867)",
      "date": "2026-01-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2867",
      "commit_url": "https://github.com/valkey-io/valkey/commit/920bf128b6c41caa1a2badeaccf9e5c58a3e86e8"
    },
    {
      "sha": "920bf128b6",
      "message": "Optimize skiplist query efficiency by embedding the skiplist header (#2867)",
      "date": "2026-01-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2867",
      "commit_url": "https://github.com/valkey-io/valkey/commit/920bf128b6c41caa1a2badeaccf9e5c58a3e86e8"
    },
    {
      "sha": "8fdc9e6573",
      "message": "Fix valkey-benchmark hanging in single-thread duration mode (#3079)",
      "date": "2026-01-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3079",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8fdc9e65733322282df042016f95e769d513a41d"
    },
    {
      "sha": "e843c18f1e",
      "message": "Valkey Fuzzer (#2340)",
      "date": "2026-01-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2340",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e843c18f1e42dbb96860eed171d13eddad93a0ab"
    },
    {
      "sha": "c90e634f11",
      "message": "Add PR and Release benchmark with new changes in framework (#2871)",
      "date": "2025-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2871",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c90e634f114a0ddecf92eacea4f35e269f89e997"
    },
    {
      "sha": "c90e634f11",
      "message": "Add PR and Release benchmark with new changes in framework (#2871)",
      "date": "2025-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2871",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c90e634f114a0ddecf92eacea4f35e269f89e997"
    },
    {
      "sha": "60c6995b09",
      "message": "adds manual commit array benchmarking (#20)",
      "date": "2025-12-01",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/20",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/60c6995b09014a0ccdec437054f0a23681dfcb90"
    },
    {
      "sha": "f1afa0ab78",
      "message": "Enhanced Benchmarks, Add Grafana Dashboard with Performance Analysis and Graph Generation (#10)",
      "date": "2025-11-18",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/10",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/f1afa0ab78dbd0de993011efbf0995b39da38f2a"
    },
    {
      "sha": "33bfac37ba",
      "message": "Optimize zset memory usage by embedding element in skiplist (#2508)",
      "date": "2025-11-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2508",
      "commit_url": "https://github.com/valkey-io/valkey/commit/33bfac37bab7b754604c3fd8a5563aa1398c651d"
    },
    {
      "sha": "616fccb4c5",
      "message": "Fix the failing warmup and duration are cumulative (#2854)",
      "date": "2025-11-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2854",
      "commit_url": "https://github.com/valkey-io/valkey/commit/616fccb4c5cdb0d7f2085051dc277e262a65fd38"
    },
    {
      "sha": "73d5b0ed9b",
      "message": "Adds io-threads configs to PR-perf tests (#2598)",
      "date": "2025-09-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2598",
      "commit_url": "https://github.com/valkey-io/valkey/commit/73d5b0ed9b2d860a895ab7c6d64b3063fd17fc86"
    },
    {
      "sha": "f47c4761b0",
      "message": "Adds custom valkey-benchmark option  (#9)",
      "date": "2025-09-15",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/9",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/f47c4761b0498cbebb389cec390b0c6f480e81cc"
    },
    {
      "sha": "0a3ec2369b",
      "message": "Adds io-thread support (#8)",
      "date": "2025-09-09",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/8",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/0a3ec2369b01d4ac763235c8fd9b837a64ba479a"
    },
    {
      "sha": "f36543bc63",
      "message": "Initial implementation (#2)",
      "date": "2025-08-05",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/2",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/f36543bc63c985d2b8a7a1953a41701e7fd441bb"
    },
    {
      "sha": "f36543bc63",
      "message": "Initial implementation (#2)",
      "date": "2025-08-05",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/2",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/f36543bc63c985d2b8a7a1953a41701e7fd441bb"
    },
    {
      "sha": "89b1f8fb11",
      "message": "Update valkey-benchmark parseURI function name and comment (#1845)",
      "date": "2025-03-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1845",
      "commit_url": "https://github.com/valkey-io/valkey/commit/89b1f8fb11267572d7a3a97a6c21c9d58c96435d"
    },
    {
      "sha": "3f6581b625",
      "message": "Update and stabilize defrag tests (#1762)",
      "date": "2025-02-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1762",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3f6581b6253fc9df665251004813c6bf13a693f7"
    },
    {
      "sha": "6156590fa7",
      "message": "Fix hashTypeEntryDefrag returning bad pointer (#1799)",
      "date": "2025-02-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1799",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6156590fa7272140dcf798a450f8c5f6003abe91"
    },
    {
      "sha": "a3c9f67665",
      "message": "Fix kvstore overhead_hashtable_lut (#1676)",
      "date": "2025-02-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1676",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a3c9f6766547ea8664b32a7b2e7a6f27dc8fbbf8"
    },
    {
      "sha": "a18fcdb371",
      "message": "Deflake hashtable random fairness test (#1618)",
      "date": "2025-01-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1618",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a18fcdb371db351b25332ddc0269589e4c5d56c1"
    },
    {
      "sha": "2a1a65b4c7",
      "message": "Introduce const_sds for const-content sds (#1553)",
      "date": "2025-01-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1553",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2a1a65b4c73cd238f37283759a292ac6477f169e"
    },
    {
      "sha": "fbbabe3543",
      "message": "Revert format updates on config.c file for config block (#552)",
      "date": "2024-05-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/552",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fbbabe3543a6f9bca670a0875dc5eeb5ba6733a3"
    }
  ]
}

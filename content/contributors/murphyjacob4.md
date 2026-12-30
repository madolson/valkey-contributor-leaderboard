{
  "title": "murphyjacob4",
  "login": "murphyjacob4",
  "avatar_url": "https://avatars.githubusercontent.com/u/22739141?v=4",
  "score": 180,
  "commit_count": 58,
  "review_count": 122,
  "repos": [
    "valkey",
    "valkey-doc",
    "valkey-io.github.io",
    "valkey-search"
  ],
  "commit_list": [
    {
      "sha": "06ac516cb8",
      "message": "Prevent startup INCR AOF reuse/collision after AOF-off rewrite (#5811)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5811",
      "commit_url": "https://github.com/valkey-io/valkey/commit/06ac516cb878b657bc866554b7391608e83fc25a"
    },
    {
      "sha": "ee77717253",
      "message": "Defer IO-thread write offload in processClientIOWriteDone when appendfsync is always (#5803)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5803",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ee7771725357d8889c6639fa3c6c58c33773e071"
    },
    {
      "sha": "1aa3ecb804",
      "message": "Fix recursive SIGSEGV when logging OBJ_ENCODING_INT client argv (#5802)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5802",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1aa3ecb804c3a1ae9b5593aec41286210246f311"
    },
    {
      "sha": "4f651a88f5",
      "message": "Fsync truncated AOF on load and never mutate non-final files (#5812)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5812",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4f651a88f5b47de0ef19ada89426c1af1dfd3525"
    },
    {
      "sha": "20dc8206d5",
      "message": "Fix event loop busy-spin when slot migration target disconnects (#5808)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5808",
      "commit_url": "https://github.com/valkey-io/valkey/commit/20dc8206d5c42ee96684f0efb0cf98bc2b3dd0cb"
    },
    {
      "sha": "c027d14f4e",
      "message": "Fail closed on non-ENOENT stat/fstat errors during AOF startup (#5810)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5810",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c027d14f4e81e4b0389fea7f3b18e5d5b882b3a4"
    },
    {
      "sha": "2e072a8130",
      "message": "Preserve expired hash fields during replica RESP AOF rewrite (#5809)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5809",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2e072a8130fbab69609ee2d822f8dcbf6c88d832"
    },
    {
      "sha": "d2066cb1b9",
      "message": "Preserve importing slots and keys during RESP AOF rewrite (#5804)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5804",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d2066cb1b910bb7a934adf30c217002d2f033c2a"
    },
    {
      "sha": "702a107516",
      "message": "Fix full sync loop after PSYNC to SYNC fallback (#5280)",
      "date": "2026-11-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5280",
      "commit_url": "https://github.com/valkey-io/valkey/commit/702a107516d78354a9473dd1b43a12835d8a2c61"
    },
    {
      "sha": "6902fdc965",
      "message": "Make quicklist read-only iteration non-mutating on compressed nodes (#4782)",
      "date": "2026-10-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4782",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6902fdc9655abe0f519bcf700c8e469dc6cc38d8"
    },
    {
      "sha": "f870ab590c",
      "message": "Skip INCREX long double edge-case tests under valgrind (#4955)",
      "date": "2026-10-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4955",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f870ab590c3d403d145687e5bb9425e7137ef724"
    },
    {
      "sha": "741b0159f5",
      "message": "Support LBOUND, UBOUND, SATURATE, ENX, and PERSIST options for INCREX (#4679)",
      "date": "2026-10-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4679",
      "commit_url": "https://github.com/valkey-io/valkey/commit/741b0159f5f1169bbb87b847463aaa52e86cfd60"
    },
    {
      "sha": "2c7811632c",
      "message": "Add CI guard and Makefile targets for module API reference docs (#479)",
      "date": "2026-09-02",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/479",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/2c7811632ce580e301440385a1782721fd7bace2"
    },
    {
      "sha": "1fea706f06",
      "message": "Add cluster bus security warning to cluster tutorial (#468)",
      "date": "2026-08-17",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/468",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/1fea706f06b375107694d8c227d40c2d3f1829c3"
    },
    {
      "sha": "8ee7b372fa",
      "message": "Fix VLA stack overflow in TLS writev after write failure (#4307)",
      "date": "2026-08-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4307",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8ee7b372fad7acb757a3b62f22e35a1a903a72f9"
    },
    {
      "sha": "a9d54c5901",
      "message": "Fix ZRANGE XX option schema and test failures under force-resp3 (#4275)",
      "date": "2026-07-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4275",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a9d54c590190c2aaa5de4c14c8de8f03dc3bacf5"
    },
    {
      "sha": "81639e3975",
      "message": "fix: validate key count before allocating result in keyspec (#3598)",
      "date": "2026-04-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3598",
      "commit_url": "https://github.com/valkey-io/valkey/commit/81639e3975af905159d1b6b77b9257ef354df0cf"
    },
    {
      "sha": "28ecbd204f",
      "message": "Ensure client slot migration pointer is cleared during reset (#3554)",
      "date": "2026-04-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3554",
      "commit_url": "https://github.com/valkey-io/valkey/commit/28ecbd204fceec9f0bf1aa1b2d791b0f7e9fc7e5"
    },
    {
      "sha": "059a77c429",
      "message": "Add design-docs folder and README. (#3300)",
      "date": "2026-03-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3300",
      "commit_url": "https://github.com/valkey-io/valkey/commit/059a77c4290794c4a729be611208eec5aa080735"
    },
    {
      "sha": "62686985e5",
      "message": "Fix bug causing no response flush sometimes when IO threads are busy (#3205)",
      "date": "2026-02-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3205",
      "commit_url": "https://github.com/valkey-io/valkey/commit/62686985e5d99996c9f9427524daed52e14cbec3"
    },
    {
      "sha": "945d29388c",
      "message": "Ensure content is always retrieved on correct DB during search (#712)",
      "date": "2026-02-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/712",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/945d29388c0bf15dff0716f1488fc0d66df2886f"
    },
    {
      "sha": "2fc6219c25",
      "message": "Revert \"Update Vector HNSW output field format (#312)\" (#641)",
      "date": "2026-01-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/641",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2fc6219c25b7c5bcb9a80d989d16ca37a2f1b067"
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
      "sha": "8e462d4ae2",
      "message": "Fix typo in HSETEX command documentation (#400)",
      "date": "2026-01-20",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/400",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/8e462d4ae2fbc61e3222e21b93a32a1a15691fb9"
    },
    {
      "sha": "328b3ce3c8",
      "message": "Add support for Atomic Slot Migration to CLI (#2755)",
      "date": "2025-12-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2755",
      "commit_url": "https://github.com/valkey-io/valkey/commit/328b3ce3c8fd7f48eac6fd301612157bd00bfa90"
    },
    {
      "sha": "43ee46da33",
      "message": "Authenticate slot migration client on source node to internal user (#2785)",
      "date": "2025-10-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2785",
      "commit_url": "https://github.com/valkey-io/valkey/commit/43ee46da339d598a588b621a7ccfa7907a8cde86"
    },
    {
      "sha": "2508b750a3",
      "message": "Blog post: Introducing Atomic Slot Migration (#404)",
      "date": "2025-10-29",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/404",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/2508b750a3b4114ce75165bf0841b1eff9584ab3"
    },
    {
      "sha": "2c7c143f0a",
      "message": "Add Valkey 9.0 valkey.conf (#376)",
      "date": "2025-10-24",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/376",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/2c7c143f0ab58d476991fd9afa1568b7d242656b"
    },
    {
      "sha": "0e5477fb9b",
      "message": "Fix atomic slot migration module notification comment (#2758)",
      "date": "2025-10-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2758",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0e5477fb9bdfdb4b615a097387907f92345474b8"
    },
    {
      "sha": "4c904d4860",
      "message": "Add documentation for atomic slot migration (#372)",
      "date": "2025-10-22",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/372",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/4c904d48605e6789c0f5f6cec8330f8d00f94c9e"
    },
    {
      "sha": "1cf0df9fc3",
      "message": "Fix invalid memory address caused by hashtable shrinking during safe iteration (#2753)",
      "date": "2025-10-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2753",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1cf0df9fc3a2d6ceb02c7e69ebfacc7ee5b06186"
    },
    {
      "sha": "2a914aa521",
      "message": "Fix incorrect kvstore size and BIT accounting after completed migration (#2749)",
      "date": "2025-10-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2749",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2a914aa5214d166572e82689d33277a6fe2f1cdf"
    },
    {
      "sha": "28e5dcce2c",
      "message": "Fix crash that occurs sometimes when aborting a slot migration while child snapshot is active (#2721)",
      "date": "2025-10-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2721",
      "commit_url": "https://github.com/valkey-io/valkey/commit/28e5dcce2caafc7680460810a3daca4df77ca10e"
    },
    {
      "sha": "19474c867a",
      "message": "Deflake atomic slot migration client flag test (#2720)",
      "date": "2025-10-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2720",
      "commit_url": "https://github.com/valkey-io/valkey/commit/19474c867a67bde06e20335872ad9d6e0b2eb83f"
    },
    {
      "sha": "dbcf022480",
      "message": "Stop using DEBUG LOADAOF on replica in ASM tests (#2719)",
      "date": "2025-10-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2719",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dbcf0224806ed36acceb01332fbaa371bd6b185a"
    },
    {
      "sha": "22247f6119",
      "message": "Reduce flakiness of atomic slot migration AOF test (#2705)",
      "date": "2025-10-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2705",
      "commit_url": "https://github.com/valkey-io/valkey/commit/22247f6119526c41cb59890abff3f07e9b4df366"
    },
    {
      "sha": "b3da88e94d",
      "message": "Use correct arguments in LOLWUT test (#2708)",
      "date": "2025-10-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2708",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b3da88e94dbc88080cca808a831841f58e421ad2"
    },
    {
      "sha": "a4317e9115",
      "message": "Introduce SYNCSLOTS CAPA for forwards compatibility (#2688)",
      "date": "2025-10-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2688",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a4317e91159cde7ce0aea06402fc783087bdf5ca"
    },
    {
      "sha": "383ffe4874",
      "message": "Prevent exposure of importing keys on replicas during atomic slot migration (#2635)",
      "date": "2025-10-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2635",
      "commit_url": "https://github.com/valkey-io/valkey/commit/383ffe4874d5062602a68d40cbe8a08359c1879a"
    },
    {
      "sha": "d5bb986fd5",
      "message": "Add slot migration client flags and module context flags (#2639)",
      "date": "2025-10-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2639",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d5bb986fd592733330ff4042c011f7c64da543ec"
    },
    {
      "sha": "e99380f75c",
      "message": "Fix atomic slot migration snapshot never proceeding with hz 1 (#2636)",
      "date": "2025-09-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2636",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e99380f75c3f61f7a4762873202d52e24382f1c7"
    },
    {
      "sha": "6c1bb73a57",
      "message": "Add atomic slot migration test for unblock on migration complete (#2637)",
      "date": "2025-09-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2637",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6c1bb73a57a04bd40ef6091ecaf19473601c57f4"
    },
    {
      "sha": "2b7d5f7760",
      "message": "Make modules opt-in to atomic slot migration and add server events (#2593)",
      "date": "2025-09-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2593",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2b7d5f77607d74f0c52212457bb84ab5f7fb5686"
    },
    {
      "sha": "d7993b78d8",
      "message": "Introduce atomic slot migration (#1949)",
      "date": "2025-08-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1949",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d7993b78d82d9c9d2f9298159acd8f5a2fc997d4"
    },
    {
      "sha": "e606fcbaff",
      "message": "Fix AOF rewrite behavior for hashes with expirations (#2454)",
      "date": "2025-08-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2454",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e606fcbaffd16760a758de631867ae6b92737bd2"
    },
    {
      "sha": "92c859de68",
      "message": "Update tests to catch module context leaks if using aux save/load  (#2150)",
      "date": "2025-05-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2150",
      "commit_url": "https://github.com/valkey-io/valkey/commit/92c859de6813d71aa4cb99f6731faefd88c458b8"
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
      "sha": "258213ff7e",
      "message": "Free module context even if there was no content written in auxsave2 (#2132)",
      "date": "2025-05-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2132",
      "commit_url": "https://github.com/valkey-io/valkey/commit/258213ff7e305b7bd77549577712084cd2d9e512"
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
      "sha": "89d45775c4",
      "message": "Fix flaky shutdown tests caused by timing issue (#1960)",
      "date": "2025-04-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1960",
      "commit_url": "https://github.com/valkey-io/valkey/commit/89d45775c42241c537d366d6fb61d334386f887c"
    },
    {
      "sha": "ee9a305b5b",
      "message": "Fix panic in primary when blocking shutdown after previous block with timeout (#1948)",
      "date": "2025-04-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1948",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ee9a305b5bc7b0cc4495d3ee8d212269e91675a0"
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
      "sha": "21b93d5d50",
      "message": "Add integration test framework (#20)",
      "date": "2025-02-23",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/20",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/21b93d5d50eb2a499a1229301893dc9f1178cfe1"
    },
    {
      "sha": "e972d56460",
      "message": "Make sure to copy null terminator byte in dual channel code (#1272)",
      "date": "2024-11-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1272",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e972d564609d50e97e19672b19f7590c09b4c086"
    },
    {
      "sha": "df5db0627f",
      "message": "Remove trademarked language in code comments (#223)",
      "date": "2024-04-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/223",
      "commit_url": "https://github.com/valkey-io/valkey/commit/df5db0627f3976d2c5fb71358cb6655b4581b614"
    }
  ],
  "review_list": [
    {
      "sha": "dda9128cfd",
      "message": "Make aof-disable-auto-gc a public config (#5739)",
      "date": "2026-12-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5739",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dda9128cfd7cc3be733dd3a9178cc0ddf925c4bd"
    },
    {
      "sha": "23212cc2b1",
      "message": "Support aof-integrity-check with bio-aof-offload-enabled (#6095)",
      "date": "2026-12-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/6095",
      "commit_url": "https://github.com/valkey-io/valkey/commit/23212cc2b1d79de9a9ddf832ae823bd75b3c5448"
    },
    {
      "sha": "35efcb4882",
      "message": "Make aof-multi-part tests compatible with Tcl 8.5 (#5926)",
      "date": "2026-12-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5926",
      "commit_url": "https://github.com/valkey-io/valkey/commit/35efcb488253b368ceaf429950f23895ad3f8a37"
    },
    {
      "sha": "4e62a7a4dd",
      "message": "Restore the replication offset from the AOF after a restart (#5425)",
      "date": "2026-12-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5425",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4e62a7a4dd4b9e6afe9fb03faebe1f9d9e7d2204"
    },
    {
      "sha": "e0f56bca20",
      "message": "Fix cluster replica erroneously applying writes to DB 0 after restart (#5424)",
      "date": "2026-12-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5424",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e0f56bca209b86899bb434ba7bdc18821fd050eb"
    },
    {
      "sha": "418d7c82e0",
      "message": "Set up replication state and restart AOF before dual-channel sync applies its buffered stream (#5423)",
      "date": "2026-12-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5423",
      "commit_url": "https://github.com/valkey-io/valkey/commit/418d7c82e0bff14eeda54db08eaee1f6c69a6ca5"
    },
    {
      "sha": "5e7b7f02de",
      "message": "Check a clean slot migration index once per event loop iteration (#5872)",
      "date": "2026-12-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5872",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5e7b7f02de251093321e43179ada9f47f032cdc9"
    },
    {
      "sha": "82fdc03670",
      "message": "Index live slot migrations to avoid scanning finished history on writes (#5190)",
      "date": "2026-12-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5190",
      "commit_url": "https://github.com/valkey-io/valkey/commit/82fdc03670bdf29421265036415c147fe0c39f81"
    },
    {
      "sha": "4b41ec7fd6",
      "message": "Fix stale config name in forkless BGSAVE snapshot test (#5705)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5705",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4b41ec7fd6e6c4b6c4ab19bf111f5de3526899a0"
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
      "sha": "c2ed7cb9f2",
      "message": "Accept RDB_OPCODE_UPDATE in valkey-check-rdb (#5617)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5617",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c2ed7cb9f2d7d18261496d7e12c5d9d48613942b"
    },
    {
      "sha": "0110a68368",
      "message": "Skip post-snapshot keys when expediting for MOVE and COPY in forkless BGSAVE (#4941)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4941",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0110a68368c06507581d1d3262c597270de98b94"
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
      "sha": "41f873f020",
      "message": "Send tracking invalidation on SWAPDB (#5690)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5690",
      "commit_url": "https://github.com/valkey-io/valkey/commit/41f873f020e99d3990e8319b44f3a7dad8458de5"
    },
    {
      "sha": "12b3635f4e",
      "message": "Implement AOF data integrity check support. (#3565)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3565",
      "commit_url": "https://github.com/valkey-io/valkey/commit/12b3635f4e2122cfc7705ace6523e817f504dd9b"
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
      "sha": "6454bcc628",
      "message": "Forkless Full-Sync (#4797)",
      "date": "2026-11-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4797",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6454bcc6285555d2994957ebb5a57f67f55e9025"
    },
    {
      "sha": "6e3eddf497",
      "message": "Don't block CLUSTER SETSLOT on replica acks when the client cannot block (#5141)",
      "date": "2026-10-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5141",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6e3eddf4976d0d02c1ecf6dbf19fdd3eb0f2e84b"
    },
    {
      "sha": "989889a9b2",
      "message": "Send SELECT at the end of the slot migration snapshot (#4952)",
      "date": "2026-10-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4952",
      "commit_url": "https://github.com/valkey-io/valkey/commit/989889a9b2e68ea974fb47046e120c858dfa429c"
    },
    {
      "sha": "b9e22c2715",
      "message": "Fix eviction replication and replica DB selection during atomic slot migration (#4920)",
      "date": "2026-10-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4920",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b9e22c27152dcb9e97ed6adc7aabb95434be4686"
    },
    {
      "sha": "8a56026234",
      "message": "Add AI tooling policy to CONTRIBUTING.md (#4844)",
      "date": "2026-10-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4844",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8a5602623486b3e648d00847272ee43a840e17a4"
    },
    {
      "sha": "a84b2f5b9a",
      "message": "Feature valkey path hash (#4506)",
      "date": "2026-09-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4506",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a84b2f5b9ae27f3799690cd3a778cc9907303c84"
    },
    {
      "sha": "6ae7eb4889",
      "message": "Introduce INCREX command (#3253)",
      "date": "2026-09-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3253",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6ae7eb4889b32d4763d25ce8f7aeb3091d225665"
    },
    {
      "sha": "0adf657af9",
      "message": "Add `IFEQ`, `IFNE`, `XX`, and `NX` options to `EXEC` command (#4019)",
      "date": "2026-09-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4019",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0adf657af9327f906430ab526e5cbe326ba5410a"
    },
    {
      "sha": "18277411d6",
      "message": "Reject repeated CLUSTER SYNCSLOTS ESTABLISH on the same connection (#4670)",
      "date": "2026-09-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4670",
      "commit_url": "https://github.com/valkey-io/valkey/commit/18277411d6ef7955240f915711e536b859cca4a5"
    },
    {
      "sha": "95e0e9ac7f",
      "message": "Add AUTH options to CLUSTER MIGRATESLOTS (#3538)",
      "date": "2026-09-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3538",
      "commit_url": "https://github.com/valkey-io/valkey/commit/95e0e9ac7f3a3e7f5963756cad8fb0f9f86ae77b"
    },
    {
      "sha": "bb741667dd",
      "message": "Reject non-migration clients for CLUSTER SYNCSLOTS FINISH (#4330)",
      "date": "2026-09-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4330",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bb741667dd94ed98725883c00841ad98379f37cb"
    },
    {
      "sha": "1dbf1938b4",
      "message": "Only scan this test's own AOF writes for the LIMIT token (#4601)",
      "date": "2026-09-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4601",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1dbf1938b4d42a0dd6e613dc1863ed952ac80dc2"
    },
    {
      "sha": "acba5ddd06",
      "message": "Forkless Save (#4460)",
      "date": "2026-09-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4460",
      "commit_url": "https://github.com/valkey-io/valkey/commit/acba5ddd06912cd83edd4e9c6c341fe275365c32"
    },
    {
      "sha": "ef1f4dbf39",
      "message": "Update blog post: Analyzing Atomic Slot Migration ACL requirements (#657)",
      "date": "2026-09-02",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/657",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/ef1f4dbf39aaec04f9605a37149c13d00454515b"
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
      "sha": "8d34678c8f",
      "message": "Add per-direction cluster link established counter info fields (#4169)",
      "date": "2026-09-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4169",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8d34678c8fb797d5e9f017420ce7ee0ac64b08bb"
    },
    {
      "sha": "279b07f9e6",
      "message": "Compare the certificate CN over its whole length (#4577)",
      "date": "2026-08-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4577",
      "commit_url": "https://github.com/valkey-io/valkey/commit/279b07f9e664a2fb25d6fdded6a82d7c98014dc3"
    },
    {
      "sha": "597114d0b1",
      "message": "Avoid offloading ACK's reads to IO threads for the slot migration export job while snapshotting (#4559)",
      "date": "2026-08-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4559",
      "commit_url": "https://github.com/valkey-io/valkey/commit/597114d0b1f6731df93c42c3d530b4f94354b5d9"
    },
    {
      "sha": "7bf7daa530",
      "message": "Deflake CLUSTER SYNCSLOTS ESTABLISH command interface test (#4409)",
      "date": "2026-08-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4409",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7bf7daa53046cd3853574786c896da70c8b23296"
    },
    {
      "sha": "5d4f9d6709",
      "message": "Incr the dirty counter when deleting expired keys/fields from active expire (#3118)",
      "date": "2026-08-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3118",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5d4f9d67095799efb04827366f439b4bc68b443d"
    },
    {
      "sha": "a3c5f440e8",
      "message": "Track full sync completion time (#4197)",
      "date": "2026-08-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4197",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a3c5f440e8b056dc1a699363abaec13bce5695d1"
    },
    {
      "sha": "e048da0809",
      "message": "Document the metric \"last_successful_sync_duration_ms\" (#465)",
      "date": "2026-08-14",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/465",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/e048da0809b6d1b74f0f7db4d92b1a1f2f83470f"
    },
    {
      "sha": "967c7cc8e8",
      "message": "Harden stream validation on RDB load against crafted metadata (#3922)",
      "date": "2026-08-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3922",
      "commit_url": "https://github.com/valkey-io/valkey/commit/967c7cc8e8d116c65474250258f1f8a0db77a003"
    },
    {
      "sha": "fd3d2f9296",
      "message": "Add cluster-replica-priority to allow better ranking in auto failover (#2204)",
      "date": "2026-08-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2204",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fd3d2f929664306ae56e8cfa3b135e8afebc6015"
    },
    {
      "sha": "2d69e5e9b7",
      "message": "Reset prefetch and ACL stats via CONFIG RESETSTAT (#2891)",
      "date": "2026-08-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2891",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2d69e5e9b7c27d3a49cef67aa61ad306d107bfd1"
    },
    {
      "sha": "573b77f33a",
      "message": "Add CMD_STALE flag to SYNC/PSYNC commands (#4148)",
      "date": "2026-08-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4148",
      "commit_url": "https://github.com/valkey-io/valkey/commit/573b77f33aff882c47d5d60aa99230f37291cbad"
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
      "sha": "4733aed658",
      "message": "Add XX option to ZRANGE commands for null/empty distinction (#2978)",
      "date": "2026-07-25",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2978",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4733aed65893c3227925e17f4423c44c0a892d15"
    },
    {
      "sha": "dd30872fd8",
      "message": "Preserve module load order in CONFIG REWRITE (#3769)",
      "date": "2026-07-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3769",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dd30872fd8d7302fd257dc1f1e4e56ed269ee63f"
    },
    {
      "sha": "f4dc3ca09e",
      "message": "Check and reject invalid slot import job names during RDB load (#4210)",
      "date": "2026-07-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4210",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f4dc3ca09eb650c2fe14060090a41c524eca803f"
    },
    {
      "sha": "4691888e7f",
      "message": "Validate slot import ranges when loading from RDB (#4229)",
      "date": "2026-07-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4229",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4691888e7fab3df128f0bde5750c9fde2ae552fa"
    },
    {
      "sha": "50a0397f4f",
      "message": "Avoid offloading writes to IO threads for the slot migration export job while snapshotting. (#4104)",
      "date": "2026-07-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4104",
      "commit_url": "https://github.com/valkey-io/valkey/commit/50a0397f4f225603c6c7b68e5c172aa3d3102dad"
    },
    {
      "sha": "50a0397f4f",
      "message": "Avoid offloading writes to IO threads for the slot migration export job while snapshotting. (#4104)",
      "date": "2026-07-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4104",
      "commit_url": "https://github.com/valkey-io/valkey/commit/50a0397f4f225603c6c7b68e5c172aa3d3102dad"
    },
    {
      "sha": "3a27559aba",
      "message": "Prevent module loading during async replication and slot migration (#3039)",
      "date": "2026-07-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3039",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3a27559aba5e36b4add32a8e81cb04c2b3353e72"
    },
    {
      "sha": "091d5ca622",
      "message": "Restore client's selected DB after module keyspace notification (#4024)",
      "date": "2026-06-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4024",
      "commit_url": "https://github.com/valkey-io/valkey/commit/091d5ca6221c9c79ec1471d1ec7e94759d27a9dc"
    },
    {
      "sha": "eefa8927dc",
      "message": "fix: Reject corrupt stream RDB with shared NACK across consumers (#4073)",
      "date": "2026-06-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4073",
      "commit_url": "https://github.com/valkey-io/valkey/commit/eefa8927dc2ba7bb9edf62f9288d155e74df59ff"
    },
    {
      "sha": "13bd25eafa",
      "message": "Add cluster|syncslots to topics/acl.md (#449)",
      "date": "2026-06-18",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/449",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/13bd25eafae60b83ad241d01b5ea3b1b7e9fb80f"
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
      "sha": "98005d1c8c",
      "message": "Reject NAN scores in listpack/ziplist-encoded sorted sets on RDB load (#3921)",
      "date": "2026-06-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3921",
      "commit_url": "https://github.com/valkey-io/valkey/commit/98005d1c8ca56d5887d81ed4256dfc10ebc09912"
    },
    {
      "sha": "63dc7484bb",
      "message": "Reject integer overflow of length fields in zipmapValidateIntegrity (#3920)",
      "date": "2026-06-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3920",
      "commit_url": "https://github.com/valkey-io/valkey/commit/63dc7484bbd326806090acef4369b644e65a51a2"
    },
    {
      "sha": "2013e029c3",
      "message": "Fix server crash on FUNCTION DELETE after case-only function name collision (#3925)",
      "date": "2026-06-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3925",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2013e029c3c644bbb059384e1136b6f237a6279f"
    },
    {
      "sha": "d778b37715",
      "message": "Fix double-finish and RESP reply violation in cluster slot migration (#3723)",
      "date": "2026-05-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3723",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d778b377150c6323fd52dab3da5562cf9b77cfa2"
    },
    {
      "sha": "62f9b303ff",
      "message": "Update website for version 9.1.0 (#555)",
      "date": "2026-05-19",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/555",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/62f9b303ffb72b1e465942002bbc51e2cc1c7ffa"
    },
    {
      "sha": "2f16107712",
      "message": "Add null check in updateSSLPendingFlag (#3641)",
      "date": "2026-05-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3641",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2f161077123e8c2aa6e1b9301eb3d3e62be45711"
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
      "sha": "0f6d44d870",
      "message": "Fix Tag Search's EntriesFetcherIterator logic to not rely on RootIterator (full tree walk) on standard cases (#994)",
      "date": "2026-05-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/994",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0f6d44d870d664cc89f9cf5741e024f3e48f6911"
    },
    {
      "sha": "5b7ac66918",
      "message": "Fix verify-provenance action pin (#3594)",
      "date": "2026-04-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3594",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5b7ac669182b5ea6b7ce0110e4fa541d93cd84ca"
    },
    {
      "sha": "98724dda08",
      "message": "Update provenance action to refine layer2 exemption policies (#3593)",
      "date": "2026-04-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3593",
      "commit_url": "https://github.com/valkey-io/valkey/commit/98724dda089a279cc503974658a96d5a24ad4df0"
    },
    {
      "sha": "cba05103de",
      "message": "Fix: prevent NULL dereference crash in connectSlotExportJob when target node disappears (#3596)",
      "date": "2026-04-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3596",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cba05103de24cd5d49f2f4d80e337646c2c941b4"
    },
    {
      "sha": "72fc5b14b1",
      "message": "Fix compilation error: replace deprecated je_calloc with zcalloc_num (#3592)",
      "date": "2026-04-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3592",
      "commit_url": "https://github.com/valkey-io/valkey/commit/72fc5b14b1f7bf7bd0ca2546bd6e636af151454f"
    },
    {
      "sha": "7817ca8a73",
      "message": "Fix GEOSEARCH BYPOLYGON leak on invalid COUNT (#3568)",
      "date": "2026-04-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3568",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7817ca8a736e70ed1205839d3a701342d348eac9"
    },
    {
      "sha": "3ab9d9797e",
      "message": "Fix race condition during async client freeing with IO threading enabled (#3458)",
      "date": "2026-04-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3458",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3ab9d9797ebaaf1e6ec582dcab6f56284bc74dd2"
    },
    {
      "sha": "6444717517",
      "message": "Module command result callback addition (#2936)",
      "date": "2026-04-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2936",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6444717517316ecd16712e5f50794f99f600cdfe"
    },
    {
      "sha": "2871efd436",
      "message": "Add cluster-config-save-behavior option to control nodes.conf save behavior (#3372)",
      "date": "2026-04-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3372",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2871efd43644f9bf222dca882a184e36f3e28d4a"
    },
    {
      "sha": "dba128f13b",
      "message": "Fix slot-migration-max-failover-repl-bytes unable to accept -1 (#3443)",
      "date": "2026-04-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3443",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dba128f13b7486322fe3b52a8358bd9188ec613a"
    },
    {
      "sha": "0027b7d453",
      "message": "Add AGENTS.md file for agentic coding assistant steering (#3371)",
      "date": "2026-03-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3371",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0027b7d4533a90944d6175a83257f874d8ffd2a3"
    },
    {
      "sha": "2937911003",
      "message": "Show replica dual-channel replication buffer memory in INFO MEMORY and MEMORY STATS (#2924)",
      "date": "2026-03-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2924",
      "commit_url": "https://github.com/valkey-io/valkey/commit/293791100325d4d472d65ab005726771c238ad21"
    },
    {
      "sha": "153f495019",
      "message": "Deflake ttl persistence in aof test (#3285)",
      "date": "2026-03-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3285",
      "commit_url": "https://github.com/valkey-io/valkey/commit/153f4950196f905a2d86e91cad511ed8914b6551"
    },
    {
      "sha": "f23f093b78",
      "message": "Add the new remaining_repl_size field in CLUSTER GETSLOTMIGRATIONS (#406)",
      "date": "2026-03-01",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/406",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/f23f093b78175b89fb7ebee21817fe9554a7292c"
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
      "sha": "06ccdf9904",
      "message": "Fix remaining_repl_size should be in CLUSTER GETSLOTMIGRATIONS in conf (#3180)",
      "date": "2026-02-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3180",
      "commit_url": "https://github.com/valkey-io/valkey/commit/06ccdf99049d938b6a6cabc0d69bf4ecc4fa506f"
    },
    {
      "sha": "751a099643",
      "message": "Add remaining_repl_size field in CLUSTER MIGRATESLOTS output (#3135)",
      "date": "2026-02-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3135",
      "commit_url": "https://github.com/valkey-io/valkey/commit/751a099643f9a4397a91cef2316468e7eed5bfeb"
    },
    {
      "sha": "9f374e1584",
      "message": "Skips the internal clients from logresreq checks (#3154)",
      "date": "2026-02-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3154",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9f374e15848d7b070cdd58a071a741c0a59a6c75"
    },
    {
      "sha": "851eaafe61",
      "message": "Free replica local buffer in async way in dual channel replication (#2948)",
      "date": "2026-01-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2948",
      "commit_url": "https://github.com/valkey-io/valkey/commit/851eaafe61dada5ba075def06d5a839f8980d4bb"
    },
    {
      "sha": "fd14380639",
      "message": "HSETEX - Always issue keyspace notifications after validation (#3001)",
      "date": "2026-01-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3001",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fd1438063927d0d3d2d8c9018011d8f7bcda47c3"
    },
    {
      "sha": "97a513224e",
      "message": "Use new command \"FT.Internal_update\" to replicate index create/drop (#521)",
      "date": "2026-01-28",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/521",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/97a513224e6a7a5fafbb5e092e8181e25a9865b4"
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
      "sha": "016e983bea",
      "message": "Avoid deadlock while processing  MULTI/EXEC mutations (#629)",
      "date": "2026-01-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/629",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/016e983bea949d62113c82a66286c94c60d8dc10"
    },
    {
      "sha": "94edae4b8d",
      "message": "Fix how hash is handling overriding of expired fields overwrite (#3060)",
      "date": "2026-01-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3060",
      "commit_url": "https://github.com/valkey-io/valkey/commit/94edae4b8d81ad683ab225c93a381eae444a0f14"
    },
    {
      "sha": "4b5a48a36e",
      "message": "Fix HRANDFIELD to return null response when no field could be found (#3022)",
      "date": "2026-01-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3022",
      "commit_url": "https://github.com/valkey-io/valkey/commit/4b5a48a36e22a885dad2140cf72fda7b64c5eb03"
    },
    {
      "sha": "de00054326",
      "message": "Skip slot cache optimization for AOF client to prevent key duplication and data corruption (#3004)",
      "date": "2026-01-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3004",
      "commit_url": "https://github.com/valkey-io/valkey/commit/de00054326db991c35529dcbe5342470404c3bba"
    },
    {
      "sha": "26162effd4",
      "message": "Restrict ttl from being negative and avoid crash in import-mode (#2944)",
      "date": "2025-12-26",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2944",
      "commit_url": "https://github.com/valkey-io/valkey/commit/26162effd4be179497843049566f3fa9c40b625d"
    },
    {
      "sha": "5940dbfb0b",
      "message": "Revert \"Allow partial sync after loading AOF with preamble (#2366)\" (#2925)",
      "date": "2025-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2925",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5940dbfb0b601dfc565ca7f349a3a62f67d7e5ed"
    },
    {
      "sha": "fd9d5ea4b7",
      "message": "Full support for DB numbers other than zero in cluster mode. (#410)",
      "date": "2025-12-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/410",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fd9d5ea4b75c2f0f94f0ce7a22e6c6f1b6231aec"
    },
    {
      "sha": "e4acbe7b84",
      "message": "Update cluster-migrateslots doc to mention cluster-cancelslotmigrations (#388)",
      "date": "2025-12-03",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/388",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/e4acbe7b84b1a8a2435cb0baed3983f4e0093b91"
    },
    {
      "sha": "5872579cb0",
      "message": "Update releases page (#375)",
      "date": "2025-10-22",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/375",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/5872579cb069a46e47591b7cdcec06c4301feff7"
    },
    {
      "sha": "804f6426ba",
      "message": "Update module API reference for 9.0 changes (#374)",
      "date": "2025-10-22",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/374",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/804f6426ba06fff8d57ceaf0b6addbecaf184f30"
    },
    {
      "sha": "af45feea12",
      "message": "Remove the outupdated unknown key/value pairs comment in CLUSTER SYNCSLOTS ESTABLISH (#2498)",
      "date": "2025-10-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2498",
      "commit_url": "https://github.com/valkey-io/valkey/commit/af45feea12bb7ec852f2265582dd4e9250724ec1"
    },
    {
      "sha": "ccf6fca5f4",
      "message": "Add `Slot migration is ok when the replicas are down test` back (#2727)",
      "date": "2025-10-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2727",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ccf6fca5f426d3deebbcd45b3c48b11c09a66a72"
    },
    {
      "sha": "67d8bfc243",
      "message": "Update tags in the docker description for version 9.0.0-rc3",
      "date": "2025-10-08",
      "repo": "valkey-container",
      "pr_url": "https://github.com/valkey-io/valkey-container/pull/104",
      "commit_url": "https://github.com/valkey-io/valkey-container/commit/67d8bfc24349dd14b7df0fae63eb06f79add623c"
    },
    {
      "sha": "9cb7a9c38f",
      "message": "Update website for version 9.0.0-rc3 (#387)",
      "date": "2025-10-08",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/387",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/9cb7a9c38fe5da911118a4d303fcf7c825f31b97"
    },
    {
      "sha": "0cd447cfc7",
      "message": "Implement server version checking on load (#408)",
      "date": "2025-10-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/408",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0cd447cfc7f015b5ce35e096fff50a7d6251ef6b"
    },
    {
      "sha": "a9a65abc85",
      "message": "Implement a lolwut for version 9 (#2646)",
      "date": "2025-09-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2646",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a9a65abc85b396e6b1b2ebf68564dabc251bc06e"
    },
    {
      "sha": "f6a0f8cfc0",
      "message": "Separate RDB snapshotting from atomic slot migration (#2533)",
      "date": "2025-09-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2533",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f6a0f8cfc0079407d9df05ec50cedac8f9c684b6"
    },
    {
      "sha": "93d7ccab03",
      "message": "Fix accounting for dual channel RDB bytes in replication stats (#2602)",
      "date": "2025-09-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2602",
      "commit_url": "https://github.com/valkey-io/valkey/commit/93d7ccab03779afe70762740129bd34b840e663f"
    },
    {
      "sha": "88cd2086ae",
      "message": "Split SLOT_EXPORT_AUTHENTICATING into SEND and READ to avoid synchronous reading of auth response (#2494)",
      "date": "2025-08-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2494",
      "commit_url": "https://github.com/valkey-io/valkey/commit/88cd2086aef25183ae0c5fb8bc154d8206dd07f1"
    },
    {
      "sha": "39fade42d1",
      "message": "Do not migrate function in new atomic slot migration (#2547)",
      "date": "2025-08-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2547",
      "commit_url": "https://github.com/valkey-io/valkey/commit/39fade42d11a22d4a13beb98d6e36adaa12ecba3"
    },
    {
      "sha": "39fade42d1",
      "message": "Do not migrate function in new atomic slot migration (#2547)",
      "date": "2025-08-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2547",
      "commit_url": "https://github.com/valkey-io/valkey/commit/39fade42d11a22d4a13beb98d6e36adaa12ecba3"
    },
    {
      "sha": "1d20026b93",
      "message": "Dictionary Implementation for Migrating and Importing slots (#2409)",
      "date": "2025-08-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2409",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1d20026b938afd96c770f893d63cd314755ff59a"
    },
    {
      "sha": "1be979bbbd",
      "message": "Add config to skip loading index from rdb (#209)",
      "date": "2025-08-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/209",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1be979bbbddb74685430779caea20b40c3ab69ee"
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
      "sha": "a835a46398",
      "message": "Fixed drop index bug (#166)",
      "date": "2025-06-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/166",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a835a46398d6a284eb1ef67d3e44cf8f15feaf6b"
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
      "sha": "508b0cf54a",
      "message": "Adding json and flat integration tests (#88)",
      "date": "2025-04-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/88",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/508b0cf54a1d4199651f3b71fc7c137a9e015c4e"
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
      "sha": "2b055c9bb4",
      "message": "fixing integration tests to work with cmake (#73)",
      "date": "2025-03-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/73",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2b055c9bb404ef25b63bea774c443bacb0c548a8"
    },
    {
      "sha": "5b1fd222ed",
      "message": "An initial simple unit test framework (#344)",
      "date": "2024-05-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/344",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5b1fd222ed97430dfeef27a95aeb7e1fb8fd1352"
    }
  ]
}

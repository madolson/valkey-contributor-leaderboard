{
  "title": "Baraa-Hasheesh",
  "login": "Baraa-Hasheesh",
  "avatar_url": "https://avatars.githubusercontent.com/u/202973079?v=4",
  "score": 146,
  "commit_count": 57,
  "review_count": 89,
  "repos": [
    "valkey",
    "valkey-container",
    "valkey-perf-benchmark"
  ],
  "commit_list": [
    {
      "sha": "7d8e6832a8",
      "message": "Don't exit a disk-loading replica when a dual-channel sync is cancelled during the RDB load (#5433)",
      "date": "2026-12-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5433",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7d8e6832a8d625bcd8f0a557e04212d4cf19b309"
    },
    {
      "sha": "0da2be59b1",
      "message": "Update `CLUSTER HELP` command (#5347)",
      "date": "2026-12-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5347",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0da2be59b1f080fae7b2858dd27656af27dddc78"
    },
    {
      "sha": "15de98769d",
      "message": "Remove freed rdb-channel client from replicas_waiting_psync (#4962)",
      "date": "2026-12-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4962",
      "commit_url": "https://github.com/valkey-io/valkey/commit/15de98769d64830f5559fb747434581085424f53"
    },
    {
      "sha": "f6203db355",
      "message": "Fix flaky forkless sync fallback test: reset delay before replica retry (#5670)",
      "date": "2026-12-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5670",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f6203db3556d06771c53aff61b9d6275d7f71de5"
    },
    {
      "sha": "73dd977086",
      "message": "Fix slot-stats.tcl aborting when a test is skipped, and close leaked clients (#5371)",
      "date": "2026-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5371",
      "commit_url": "https://github.com/valkey-io/valkey/commit/73dd97708689dcf1c6f200998ff73c10a275ea22"
    },
    {
      "sha": "9beb2ff343",
      "message": "Fix the valkey-cli JSON escape test so it checks backslash and quote escaping (#5362)",
      "date": "2026-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5362",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9beb2ff3436cd0f35a3a809ad6768a7400602dd4"
    },
    {
      "sha": "152c53f53a",
      "message": "Raise cluster-node-timeout in many-slot-migration test to survive CI stalls (#5528)",
      "date": "2026-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5528",
      "commit_url": "https://github.com/valkey-io/valkey/commit/152c53f53a9115ffb37c3501629545f743b6b832"
    },
    {
      "sha": "c7553eaa8b",
      "message": "Fix flaky \"SHUTDOWN will abort if rdb save failed on signal\" test (#5505)",
      "date": "2026-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5505",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c7553eaa8bf8430c088dc8807c3812292b0ba10a"
    },
    {
      "sha": "d5c4b28033",
      "message": "Parse numkeys strictly in genericGetKeys (#5360)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5360",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d5c4b28033e8d798bf67bd4032aa303f19f10315"
    },
    {
      "sha": "386650d045",
      "message": "Free a stream node when XTRIM leaves it with no live entries (#5398)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5398",
      "commit_url": "https://github.com/valkey-io/valkey/commit/386650d045f5bf516619f96000e365f3fabeef5b"
    },
    {
      "sha": "ea8f21a73e",
      "message": "Disable the flaky empty-shard failover tests in slot-migration.tcl (#5688)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5688",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ea8f21a73eb0d5aa905c5122e2e11cd64ceefda6"
    },
    {
      "sha": "1eaf118fdf",
      "message": "Fix RDB checker infinite loop on an RDB truncated inside a module value (#5476)",
      "date": "2026-11-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5476",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1eaf118fdfe2ff9f33a3c0b467f456a237756009"
    },
    {
      "sha": "3f81172dc1",
      "message": "Fix two flaky tests that fail when a CI runner stalls (scripting save points, slot-ownership) (#5455)",
      "date": "2026-11-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5455",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3f81172dc1afb00a171bf74421726ecefcceec21"
    },
    {
      "sha": "334dd6cc8c",
      "message": "Extend offset-sync wait after mid-stream abort in dual-channel test (#5558)",
      "date": "2026-11-25",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5558",
      "commit_url": "https://github.com/valkey-io/valkey/commit/334dd6cc8c759084e7faae25da5300ab1be9a780"
    },
    {
      "sha": "5b16df2e55",
      "message": "Refuse to load a replicaof cycle from nodes.conf (#5556)",
      "date": "2026-11-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5556",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5b16df2e55e3ab5e530085fd6fec312bf55f1b99"
    },
    {
      "sha": "38e5b3aefd",
      "message": "Fix double free of the key iterator on AOF rewrite write error (#5584)",
      "date": "2026-11-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5584",
      "commit_url": "https://github.com/valkey-io/valkey/commit/38e5b3aefdc0cea0bd2ff855360ff452a647997a"
    },
    {
      "sha": "28ef86b443",
      "message": "Ignore replica claims that would close a replicaof cycle (#5452)",
      "date": "2026-11-23",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5452",
      "commit_url": "https://github.com/valkey-io/valkey/commit/28ef86b44342797ba1512b623b279287eaf979ba"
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
      "sha": "80bb13e2a8",
      "message": "Fix flaky dual-channel mid-stream abort test under valgrind (#5526)",
      "date": "2026-11-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5526",
      "commit_url": "https://github.com/valkey-io/valkey/commit/80bb13e2a82b331512af2175a7f1117c313e4db2"
    },
    {
      "sha": "c4ca1dcc01",
      "message": "Close clients leaked by tracking, list and valkey-cli tests (#5501)",
      "date": "2026-11-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5501",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c4ca1dcc01a862909c5daf0df9e8d45bc2231e06"
    },
    {
      "sha": "3fc96b1f5f",
      "message": "Fix flaky \"Yielding EVAL caller is not evicted mid-script\" test on slow runners (#5456)",
      "date": "2026-11-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5456",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3fc96b1f5f361901607a3d65d851b61fd4f5754f"
    },
    {
      "sha": "448950e83f",
      "message": "Fix flaky \"BLMPOP + maxmemory-clients\" eviction test on slow runners (#5467)",
      "date": "2026-11-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5467",
      "commit_url": "https://github.com/valkey-io/valkey/commit/448950e83f8fad14b2551c186fa0a968efd5dcd7"
    },
    {
      "sha": "9d8f3c003c",
      "message": "Reset slot migration snapshot pipes when the snapshot fork fails (#5359)",
      "date": "2026-11-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5359",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9d8f3c003ca8f741c74a4688048a08b4ac9dfaa2"
    },
    {
      "sha": "eb47ae3132",
      "message": "Fix flaky CLIENT KILL during forkless bgsave test: wait budget shorter than the key delay (#5428)",
      "date": "2026-11-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5428",
      "commit_url": "https://github.com/valkey-io/valkey/commit/eb47ae3132cdb110a20b120373082c15f104c9d7"
    },
    {
      "sha": "f0464f05e1",
      "message": "Allow a module thread holding the GIL to replicate during a forkless save (#5432)",
      "date": "2026-11-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5432",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f0464f05e1e55f7795a6313d40d8e6084821af69"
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
      "sha": "5c3ec8d347",
      "message": "Make the forkless write-window replication tests deterministic (#5333)",
      "date": "2026-11-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5333",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5c3ec8d347d2caa8e85fe054567ab45240e170d5"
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
      "sha": "d2466b90a2",
      "message": "Fix UAF in streams when XADD creates a new node (#4711)",
      "date": "2026-11-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4711",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d2466b90a281344b61256221616d5963a0b3ff52"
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
      "sha": "b55889b376",
      "message": "Deflake the slot-migration failover tests (#4795)",
      "date": "2026-10-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4795",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b55889b376a3433f223a3e919e5272776fb2fc35"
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
      "sha": "f86d57e162",
      "message": "Deflake diskless slow replicas drop during rdb pipe test (#4855)",
      "date": "2026-10-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4855",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f86d57e162419b1b7bbc7305820acde3427aae0d"
    },
    {
      "sha": "f8c537c49c",
      "message": "Deflake replica-priority tests (#4870)",
      "date": "2026-10-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4870",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f8c537c49c471247d364f94a1b1291dc8f3cc8c1"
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
      "sha": "1074b3cada",
      "message": "PERF: remove redundant checks in HINCRBYFLOAT command (#4690)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4690",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1074b3cada6d5509daeaaa9db27a43308207250a"
    },
    {
      "sha": "7c7436bfc9",
      "message": "Deflake Dual-channel load converges after primary repl-compression test (#4966)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4966",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7c7436bfc909bd5cf2b3f52c8b4fb3e028265171"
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
      "sha": "2a23bcda07",
      "message": "Derive the ZRANGEBYLEX LIMIT offset test value from arch_bits (#4948)",
      "date": "2026-10-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4948",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2a23bcda07f141235f0310d9b20c42f17db90b46"
    },
    {
      "sha": "b5028fa72f",
      "message": "Skipping INCREX overflow tests on valgrind (#4914)",
      "date": "2026-10-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4914",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b5028fa72f858eec4f2ab6b7df60e6d10a11cee4"
    },
    {
      "sha": "236f943723",
      "message": "Use `--fair-sched=try` when running valgrind tests (#4849)",
      "date": "2026-10-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4849",
      "commit_url": "https://github.com/valkey-io/valkey/commit/236f94372302dfaf864de9138d64a504dedbb6ba"
    },
    {
      "sha": "1db8edcbe1",
      "message": "geohash code cleanup (#4787)",
      "date": "2026-10-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4787",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1db8edcbe1a641618c7836d18967d3b6f4678c3b"
    },
    {
      "sha": "fb105b1291",
      "message": "Support post-commands for capturing server state after benchmark runs (#94)",
      "date": "2026-10-07",
      "repo": "valkey-perf-benchmark",
      "pr_url": "https://github.com/valkey-io/valkey-perf-benchmark/pull/94",
      "commit_url": "https://github.com/valkey-io/valkey-perf-benchmark/commit/fb105b12913f568f6a4a4ecceb7a65aba33a8db5"
    },
    {
      "sha": "ea4d4e7d56",
      "message": "Deflake modify new keys during forkless bgsave (#4789)",
      "date": "2026-10-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4789",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ea4d4e7d561895f64a86238bc587063c79c23da7"
    },
    {
      "sha": "ae819a9419",
      "message": "Deflake corrupt-dump-fuzzer (#4746)",
      "date": "2026-09-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4746",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ae819a9419bb519f1cfbab04f2213899adf78e84"
    },
    {
      "sha": "06050cb1fc",
      "message": "Fix geohashGetLatDistance() when latitudes are equal (#4777)",
      "date": "2026-09-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4777",
      "commit_url": "https://github.com/valkey-io/valkey/commit/06050cb1fc93a96cd457d509aa403cd4f17ea5d2"
    },
    {
      "sha": "15aa872383",
      "message": "Skip INCREX BYFLOAT overflow test under valgrind (#4729)",
      "date": "2026-09-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4729",
      "commit_url": "https://github.com/valkey-io/valkey/commit/15aa872383dc34a20cc99a9fa4aca0525a747a03"
    },
    {
      "sha": "eae50c20c9",
      "message": "Regenerate commands.def for DELEX (#4747)",
      "date": "2026-09-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4747",
      "commit_url": "https://github.com/valkey-io/valkey/commit/eae50c20c9d9d0d0fdc8f9db7ee177c51d2e645c"
    },
    {
      "sha": "1c847e8868",
      "message": "Deflake throttle-repl tests (#4730)",
      "date": "2026-09-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4730",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1c847e8868f2210eddb0a0b0438750a7f3283628"
    },
    {
      "sha": "47c9839b22",
      "message": "Deflake replica migration tests (#4684)",
      "date": "2026-09-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4684",
      "commit_url": "https://github.com/valkey-io/valkey/commit/47c9839b22638e04e93a689fa304ee2985eb5771"
    },
    {
      "sha": "23c73ab6f2",
      "message": "Bump minimum cmake version to 3.24 (#4232)",
      "date": "2026-09-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4232",
      "commit_url": "https://github.com/valkey-io/valkey/commit/23c73ab6f20662a7d60ac71636930daf5ce4992b"
    },
    {
      "sha": "5810f5be96",
      "message": "Remove duplicate c->flag.blocked check (#4617)",
      "date": "2026-09-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4617",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5810f5be96d94198fb3b4c6c03f41914b4561ba3"
    },
    {
      "sha": "da91ccd12f",
      "message": "Fix double-promotion compilation error in test_util.cpp (#4624)",
      "date": "2026-09-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4624",
      "commit_url": "https://github.com/valkey-io/valkey/commit/da91ccd12f2961575102aea1f1020985debefb9f"
    },
    {
      "sha": "205fde3d3d",
      "message": "Fix test_reclaimFilePageCache to avoid tmpfs (#4362)",
      "date": "2026-09-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4362",
      "commit_url": "https://github.com/valkey-io/valkey/commit/205fde3d3dab11eda18acdd42f3219af2ecb759c"
    }
  ],
  "review_list": [
    {
      "sha": "e8741abf9d",
      "message": "Restore script-mode error priority before cluster checks (#5731)",
      "date": "2027-01-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5731",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e8741abf9d0e225fd24a7c2a54980e70f608b82e"
    },
    {
      "sha": "cd9f4b3eae",
      "message": "Skip the redundant delete in GETDEL when the key does not exist (#5089)",
      "date": "2027-01-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5089",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cd9f4b3eaea82038df1914373461ef10e7d15afd"
    },
    {
      "sha": "030c62c919",
      "message": "Rename client flag replica to replica_or_monitor (#4399)",
      "date": "2026-12-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4399",
      "commit_url": "https://github.com/valkey-io/valkey/commit/030c62c9195164227543d99d7b6bc02311f184a6"
    },
    {
      "sha": "a3b46ec5c3",
      "message": "Replace flaky replication flow-control test with unit test (#5323)",
      "date": "2026-12-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5323",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a3b46ec5c37171cc4ca0f0254d52894e0c6bcc0a"
    },
    {
      "sha": "c9ff6de1c6",
      "message": "src/socket.c: fix compiling on macOS < 10.11 (#5552)",
      "date": "2026-12-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5552",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c9ff6de1c617a0d5f903afd16bf516f94b7a4476"
    },
    {
      "sha": "fabd20c02d",
      "message": "Count every consumer group in the stream lazyfree effort (#5579)",
      "date": "2026-12-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5579",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fabd20c02d333031f161bc408d4586286d93a1f7"
    },
    {
      "sha": "def22ead2a",
      "message": "Load RDB sets without O(N^2) listpack duplicate checks (#5698)",
      "date": "2026-12-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5698",
      "commit_url": "https://github.com/valkey-io/valkey/commit/def22ead2afe53f5884f3d22027b4377a49384e9"
    },
    {
      "sha": "dfaa189e69",
      "message": "Fix flaky IO threads active-time test (#5602)",
      "date": "2026-12-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5602",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dfaa189e69152271479b4fa78bc24e41279fd78c"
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
      "sha": "3125f51156",
      "message": "Fix breakpoint list corruption when deleting a Lua debugger breakpoint (#5058)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5058",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3125f5115634db45c745c9e7730651d079f351f2"
    },
    {
      "sha": "a66eb90c01",
      "message": "Avoid copying the whole set in SPOP with count >= set size (#5502)",
      "date": "2026-12-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5502",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a66eb90c01d9d8f7a7aa570356684ea78b803f95"
    },
    {
      "sha": "efb7de7e97",
      "message": "Don't busy-wait in kvstoreIncrementallyRehash on a paused hash table (#5547)",
      "date": "2026-12-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5547",
      "commit_url": "https://github.com/valkey-io/valkey/commit/efb7de7e97707a41517604de5948583dbc0ffc9e"
    },
    {
      "sha": "14cc4fe50f",
      "message": "Fix crash when disabling prefetching with I/O threads enabled (#4803)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4803",
      "commit_url": "https://github.com/valkey-io/valkey/commit/14cc4fe50f980710f43caef1bfd050e41add06f8"
    },
    {
      "sha": "74d76a2cbb",
      "message": "Reject bulk lengths that would overflow the bulk-size arithmetic (#4636)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4636",
      "commit_url": "https://github.com/valkey-io/valkey/commit/74d76a2cbb04289d282dde237f882e811fcf971e"
    },
    {
      "sha": "f249154ced",
      "message": "Find kill and env through PATH in the test suite (#5634)",
      "date": "2026-12-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5634",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f249154ced8b587bc0d49691d683e5ab0147621f"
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
      "sha": "cbade29600",
      "message": "Fix missing and incorrect options in valkey-cli help (#4857)",
      "date": "2026-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4857",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cbade296000da534e3dc80fc509437bc3d190b70"
    },
    {
      "sha": "b325fa75ad",
      "message": "Keep accepting legacy negative stream IDs from AOF and primaries (#5059)",
      "date": "2026-12-04",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5059",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b325fa75adb3c80dd4c70ce585ba6d3ed59943e1"
    },
    {
      "sha": "73ef32179a",
      "message": "Skip the pending channel reply defrag test in log-req-res mode (#5655)",
      "date": "2026-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5655",
      "commit_url": "https://github.com/valkey-io/valkey/commit/73ef32179a06c1b76fc5c9fa6c8834376e9055e6"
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
      "sha": "c2ed7cb9f2",
      "message": "Accept RDB_OPCODE_UPDATE in valkey-check-rdb (#5617)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5617",
      "commit_url": "https://github.com/valkey-io/valkey/commit/c2ed7cb9f2d7d18261496d7e12c5d9d48613942b"
    },
    {
      "sha": "50110639f6",
      "message": "Fix crash in VM_GetClientInfoById for a client without a connection (#5713)",
      "date": "2026-12-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5713",
      "commit_url": "https://github.com/valkey-io/valkey/commit/50110639f615043d8b91f90d82b338441d300830"
    },
    {
      "sha": "8eeb4b3866",
      "message": "Abort dual channel sync cleanly when main link write fails after $ENDOFF (#5682)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5682",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8eeb4b38666266cf26c306916b79c9fae721d7c7"
    },
    {
      "sha": "25c212e053",
      "message": "Fuse bulk string replies into a single append (#5580)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5580",
      "commit_url": "https://github.com/valkey-io/valkey/commit/25c212e05319cbb459449a6507543e542ee43ccc"
    },
    {
      "sha": "16533f723c",
      "message": "Fix wrong maxlen value in the script debugger on 32-bit builds (#5684)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5684",
      "commit_url": "https://github.com/valkey-io/valkey/commit/16533f723c621392988db1037df6ccfb9e0a55a1"
    },
    {
      "sha": "fc5ff1fc89",
      "message": "Skip the expires-table lookup in setKey for keys without a TTL (#5388)",
      "date": "2026-12-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5388",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fc5ff1fc89b8a5d277cae8646db556e2832b3031"
    },
    {
      "sha": "ebfdf0af25",
      "message": "Keep slot imports loaded during a swapdb full sync (#5143)",
      "date": "2026-11-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5143",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ebfdf0af258047c6ac022a60e548b6c4fbd952a4"
    },
    {
      "sha": "42985b7b1f",
      "message": "Limit the Lua debugger to the client that runs the session (#5596)",
      "date": "2026-11-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5596",
      "commit_url": "https://github.com/valkey-io/valkey/commit/42985b7b1ffb1713b0cfb23ce844c154e530595b"
    },
    {
      "sha": "7905f4443b",
      "message": "Fix valkey-check-rdb --stats crash on keys before SELECTDB and huge DB IDs (#5471)",
      "date": "2026-11-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5471",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7905f4443be9bb15100ed213f9fb8f79d67d55ea"
    },
    {
      "sha": "5b4a77b88f",
      "message": "Avoid an O(N) re-scan per element in ZPOPMAX on listpack sorted sets (#5474)",
      "date": "2026-11-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5474",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5b4a77b88fa51f959b09f37af014e451e86bda12"
    },
    {
      "sha": "40cb4a8a4f",
      "message": "Assert defrag ran during AOF loading instead of an absolute hit count (#5427)",
      "date": "2026-11-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5427",
      "commit_url": "https://github.com/valkey-io/valkey/commit/40cb4a8a4ff6b9332b7252184e3166c396a5a999"
    },
    {
      "sha": "bb94c2ebd4",
      "message": "Count delete misses and expired-key deletes in hotkey tracking (#5079)",
      "date": "2026-11-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5079",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bb94c2ebd4ec7514414702b53f2dd76be0f24dac"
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
      "sha": "1c9b6a3815",
      "message": "Optimize bulk integer replies by building them in a single buffer (#4828)",
      "date": "2026-11-25",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4828",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1c9b6a3815de07c78d3c7d315f756138073ab526"
    },
    {
      "sha": "bd169bc177",
      "message": "Iterate only created databases instead of all configured databases (#5334)",
      "date": "2026-11-24",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5334",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bd169bc17797d73a7141ddbd112e0c8a77e5f529"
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
      "sha": "8c9c4ac355",
      "message": "Don't resend data to a close_asap client after an IO-thread write (#5468)",
      "date": "2026-11-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5468",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8c9c4ac355a122773447e833e08c78f89a56d51f"
    },
    {
      "sha": "16debeacec",
      "message": "Abort dual-channel sync if the primary link breaks while streaming (#5417)",
      "date": "2026-11-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5417",
      "commit_url": "https://github.com/valkey-io/valkey/commit/16debeacecfda1c8e468f560209cb76db0d89224"
    },
    {
      "sha": "bc803a45e0",
      "message": "Close the deferring client leaked by a pause test (#5264)",
      "date": "2026-11-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5264",
      "commit_url": "https://github.com/valkey-io/valkey/commit/bc803a45e0c73e1c651312427a75623d8e40dacf"
    },
    {
      "sha": "40e00fcaf1",
      "message": "Fix cluster CLI exit status on slot migration failure (#4853)",
      "date": "2026-11-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4853",
      "commit_url": "https://github.com/valkey-io/valkey/commit/40e00fcaf1b9a99a03b6f476239751b32c87866d"
    },
    {
      "sha": "ec905ca512",
      "message": "Ignore SYNCSLOTS FINISH for an already finished import job (#5367)",
      "date": "2026-11-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5367",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ec905ca5128f77e4d2827482ab0a8fb00ed35419"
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
      "sha": "e575e686dd",
      "message": "Add p99.9 latency in valkey-benchmark result (#5377)",
      "date": "2026-11-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5377",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e575e686dde4b64ef0b89c0c48b7c33259b3943b"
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
      "sha": "ae7060ae93",
      "message": "Allow null in SENTINEL GET-PRIMARY-ADDR-BY-NAME reply schema (#5246)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5246",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ae7060ae939a7a960e675cc0492ae36270ed9845"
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
      "sha": "7c053b3030",
      "message": "Strip every repeated LIMIT when rewriting XADD/XTRIM for propagation (#4893)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4893",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7c053b3030299312ebaa90ff66ac2ac0b8f33d37"
    },
    {
      "sha": "7ec927fd1f",
      "message": "Disconnect default user subscribers to revoked channels on ACL LOAD (#5085)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5085",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7ec927fd1fa9a22b7d90b9c46123716103783bad"
    },
    {
      "sha": "734bca3977",
      "message": "Retry creating the nodes.conf folder in cluster misc tests (#5026)",
      "date": "2026-11-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5026",
      "commit_url": "https://github.com/valkey-io/valkey/commit/734bca3977ef191bc5a4117aa999a7e528edf9ee"
    },
    {
      "sha": "b8d08dfe29",
      "message": "Fix uninitialized variable use in clusterManagerMigrateKeysInSlot (#5311)",
      "date": "2026-11-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5311",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b8d08dfe29f938a66ced908567fdb54b0031301e"
    },
    {
      "sha": "58a6ddc9dd",
      "message": "CI: use supported macOS 15 runner (#5315)",
      "date": "2026-11-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5315",
      "commit_url": "https://github.com/valkey-io/valkey/commit/58a6ddc9dd45a3309ae2e8ab15c97475569b90cc"
    },
    {
      "sha": "a77ca2249f",
      "message": "Correct the `since` version on SISMEMBER XX to 9.2.0 (#5310)",
      "date": "2026-11-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5310",
      "commit_url": "https://github.com/valkey-io/valkey/commit/a77ca2249f2cbf56737dec2aca7a223b1ded2a83"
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
      "sha": "b3b5ab983f",
      "message": "Feature pathhash prefixes (#5070)",
      "date": "2026-11-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5070",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b3b5ab983fec5511b1248fed39c566ae65b3ef0d"
    },
    {
      "sha": "14f16537d4",
      "message": "Feature pathhash scan (#5066)",
      "date": "2026-11-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5066",
      "commit_url": "https://github.com/valkey-io/valkey/commit/14f16537d4f87a763a9b024d10d2254a21cac020"
    },
    {
      "sha": "9ff39f353c",
      "message": "Rebuild the Lua module when its sources change (#5242)",
      "date": "2026-11-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5242",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9ff39f353cac273a3df8e10070ac9b9dc9ed310b"
    },
    {
      "sha": "7220c38f90",
      "message": "Feature pathhash pathdel (#5067)",
      "date": "2026-11-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5067",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7220c38f908dd63c87dffdcb1f75f8f2c23af2fc"
    },
    {
      "sha": "15b45dd9f3",
      "message": "Delete empty Path Hash keys using the Hash lifecycle (#5068)",
      "date": "2026-11-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5068",
      "commit_url": "https://github.com/valkey-io/valkey/commit/15b45dd9f3cf4d8e5b2a7d02e126d0444c83441e"
    },
    {
      "sha": "1b84c13657",
      "message": "Replace PHCARD with prefix-aware PHPATHCOUNT (#5071)",
      "date": "2026-11-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5071",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1b84c13657d2cdc89dbca4e54111c265b8eeaa9b"
    },
    {
      "sha": "f986f56b51",
      "message": "Rename PHEXISTS to PHPATHEXISTS (#5069)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5069",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f986f56b51d231a5b1252601f8c9690b247a3e9a"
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
      "sha": "40fb246f5a",
      "message": "Represent valid expiry condition combinations in command metadata (#5213)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5213",
      "commit_url": "https://github.com/valkey-io/valkey/commit/40fb246f5abbefae4e9fc1b15fe810176840ea4a"
    },
    {
      "sha": "f8a102d57e",
      "message": "Remove key specs from hash NUMFIELDS arguments (#5211)",
      "date": "2026-11-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5211",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f8a102d57e13f8940bce73bf381ff2a27ed5727d"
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
      "sha": "45cd914592",
      "message": "Skip QoS event draining when AE_FILE_EVENTS is not set (#5098)",
      "date": "2026-10-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5098",
      "commit_url": "https://github.com/valkey-io/valkey/commit/45cd91459288fda89b37c9dc4c98db4717c846a9"
    },
    {
      "sha": "134e5bad81",
      "message": "Fix TLS tests with newer tcltls (#4943)",
      "date": "2026-10-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4943",
      "commit_url": "https://github.com/valkey-io/valkey/commit/134e5bad81ebfba2549b14601106654cedf36c6b"
    },
    {
      "sha": "2b051c7e76",
      "message": "Deflake deleting keys during forkless bgsave (#4960)",
      "date": "2026-10-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4960",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2b051c7e76977a42cf74840b1f81330c26fad4ab"
    },
    {
      "sha": "3192cf6945",
      "message": "Block DEBUG RELOAD and DEBUG LOADAOF in loading and async-loading (#4877)",
      "date": "2026-10-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4877",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3192cf694506d8996f81e62a7895f47592dab321"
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
      "sha": "f2ca837edc",
      "message": "Fix memory leak in GetCommandKeysWithFlags (#5046)",
      "date": "2026-10-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5046",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f2ca837edc75e2238f880d89ade60babb6e6ed9e"
    },
    {
      "sha": "b7ae45c741",
      "message": "CI: run reclaim-cache test on disk-backed runner storage (#5037)",
      "date": "2026-10-28",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5037",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b7ae45c74150f1d10135e779d911e7dfe03ee212"
    },
    {
      "sha": "938007fd98",
      "message": "Only warn about a command line password when -a or -u set it (#4886)",
      "date": "2026-10-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4886",
      "commit_url": "https://github.com/valkey-io/valkey/commit/938007fd98056a362f02fa4597b13b65ee5026e2"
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
      "sha": "45ec67c307",
      "message": "Fix HSETEX and HGETEX when the key is named \"fields\" (#4945)",
      "date": "2026-10-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4945",
      "commit_url": "https://github.com/valkey-io/valkey/commit/45ec67c3074562de0d6d0be56b44e6ef1a72f819"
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
      "sha": "16d3c5d24f",
      "message": "Fix Valgrind fork-child IO thread buffer report (#4915)",
      "date": "2026-10-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4915",
      "commit_url": "https://github.com/valkey-io/valkey/commit/16d3c5d24f9cc0782225d02610c067486defb926"
    },
    {
      "sha": "3268ffe1f1",
      "message": "Publish release candidates under X.Y-rc instead of X.Y (#169)",
      "date": "2026-10-20",
      "repo": "valkey-container",
      "pr_url": "https://github.com/valkey-io/valkey-container/pull/169",
      "commit_url": "https://github.com/valkey-io/valkey-container/commit/3268ffe1f18916257c174d9b95dca00b5e81dcac"
    },
    {
      "sha": "8b362e17c5",
      "message": "Redacting when hide_user_data_from_log is set for after error reply (#4815)",
      "date": "2026-10-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4815",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8b362e17c508493efe6be7fa254160abf53c4a0f"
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
    }
  ]
}

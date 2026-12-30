{
  "title": "eifrah-aws",
  "login": "eifrah-aws",
  "avatar_url": "https://avatars.githubusercontent.com/u/170855270?v=4",
  "score": 235,
  "commit_count": 105,
  "review_count": 130,
  "repos": [
    "valkey",
    "valkey-doc",
    "valkey-glide",
    "valkey-io.github.io",
    "valkey-json",
    "valkey-search",
    "valkey-test-framework"
  ],
  "commit_list": [
    {
      "sha": "5237f75981",
      "message": "Fix flaky cluster setup: send CLUSTER MEET again after a dropped handshake (#5924)",
      "date": "2026-12-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5924",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5237f75981d663c4be04ac89bcf6d3a9d607f663"
    },
    {
      "sha": "9ffca7c031",
      "message": "Fix rdb dir-change bgsave test under --log-req-res (#5783)",
      "date": "2026-12-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5783",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9ffca7c03145e839b79f3593b9109d649365e90a"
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
      "sha": "5e7b7f02de",
      "message": "Check a clean slot migration index once per event loop iteration (#5872)",
      "date": "2026-12-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5872",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5e7b7f02de251093321e43179ada9f47f032cdc9"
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
      "sha": "9eba2f6a3b",
      "message": "Fix flaky sentinel test \"Primary reboot in very short time\" (#5624)",
      "date": "2026-12-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5624",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9eba2f6a3b8188f2e9fe39cc2b4d2bd8bbaf4862"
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
      "sha": "5b4a77b88f",
      "message": "Avoid an O(N) re-scan per element in ZPOPMAX on listpack sorted sets (#5474)",
      "date": "2026-11-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5474",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5b4a77b88fa51f959b09f37af014e451e86bda12"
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
      "sha": "f213a6750d",
      "message": "Build: make the Make / CMake gtest build link on macOS (#4657)",
      "date": "2026-10-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4657",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f213a6750d117bcf457cf56475fc3d381c810a42"
    },
    {
      "sha": "d84a2e8598",
      "message": "Deflake HRANDFIELD CASE 4 test with expired hash fields (#4331)",
      "date": "2026-08-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4331",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d84a2e85989d1ea7cfbe225c2b4f6d280153a37b"
    },
    {
      "sha": "d7384b9192",
      "message": "Fix cluster AUX-field control-character and delimiter injection (#3848)",
      "date": "2026-06-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3848",
      "commit_url": "https://github.com/valkey-io/valkey/commit/d7384b9192363f463c6e7204e2f15ed5f55c0a36"
    },
    {
      "sha": "e71299d596",
      "message": "Harden SENTINEL commands and config rewrite against control-character injection (#3847)",
      "date": "2026-06-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3847",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e71299d5962eda173828d99378464d9df892e01f"
    },
    {
      "sha": "0ff817e8cc",
      "message": "CMake: Plain and keyword can not be mixed (#3658)",
      "date": "2026-05-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3658",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0ff817e8cc7f3c1980ee3c7b9245d13241e388fc"
    },
    {
      "sha": "f25ec5e40a",
      "message": "Fix use-after-free in VM_RegisterClusterMessageReceiver (#3846)",
      "date": "2026-05-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3846",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f25ec5e40aaabc5c9bffe59b9fb9449304ffa8da"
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
      "sha": "6dbb7f81a9",
      "message": "Fix remove cached eval scripts on engine unregister (#3503)",
      "date": "2026-04-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3503",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6dbb7f81a97f7d687cf7fcc88bdcbe78bf6cf170"
    },
    {
      "sha": "0327c27131",
      "message": "Add Static Module Support (#3392)",
      "date": "2026-04-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3392",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0327c271316daa952e6c9a41cc922ea8a9548827"
    },
    {
      "sha": "9f0106755b",
      "message": "Changed LUA module dependency (#3325)",
      "date": "2026-03-09",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3325",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9f0106755b177f8eea3d62eed6f28f20fb54d459"
    },
    {
      "sha": "037b4b7251",
      "message": "Remove Unused Variables And Add `UnusedVar` Helper Template (#803)",
      "date": "2026-02-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/803",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/037b4b7251f5a56156443ca1c2ad0d0a9bf3d8ee"
    },
    {
      "sha": "e73481fd9c",
      "message": "Add Memory Tracking for Index Schema Attributes (#668)",
      "date": "2026-02-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/668",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e73481fd9cb521b90f51e00ae2b78bd83c7e7a3a"
    },
    {
      "sha": "24d9b083e2",
      "message": "Refactor Dockerfile to Reduce Image Layers and Size (#679)",
      "date": "2026-02-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/679",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/24d9b083e2393583b652dab4f0e982f020e403f0"
    },
    {
      "sha": "b8650a5a31",
      "message": "Fix Lua Module Build For MacOS Compatibility (#3123)",
      "date": "2026-01-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3123",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b8650a5a31ad80b65f42fd37652a304c8020caef"
    },
    {
      "sha": "130e9274e8",
      "message": "Add CMAKE_POLICY_VERSION_MINIMUM to build scripts and submodules (#626)",
      "date": "2026-01-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/626",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/130e9274e823a3be79d46dbd9081c13c06b93984"
    },
    {
      "sha": "de6457112d",
      "message": "Fix Override Specifier and Suppress MacOS Compiler Warning (#496)",
      "date": "2025-11-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/496",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/de6457112d6aa3b796f4b6cce379f7ffa5f80e13"
    },
    {
      "sha": "cdfe0c4b76",
      "message": "Fixed regression which broke Ninja builds OO (#494)",
      "date": "2025-11-23",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/494",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cdfe0c4b76afc5015359238f6097ca83e2a10706"
    },
    {
      "sha": "e9f277cfd8",
      "message": "Add support for checking ACL key prefix permissions using the new Valkey module API. (#479)",
      "date": "2025-11-22",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/479",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e9f277cfd8c66d9ea982a7bdf01b6ae0e0e9be96"
    },
    {
      "sha": "b77384b552",
      "message": "Replace multiple utility libraries with unified vmsdklib dependency (#477)",
      "date": "2025-11-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/477",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b77384b55202f48330ceca8710c6c1db424de7f8"
    },
    {
      "sha": "1b0b5c0cfd",
      "message": "New module API to perform prefix\u2011aware ACL permission check (#2796)",
      "date": "2025-11-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2796",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1b0b5c0cfd7fb31d7c957cbe533d95ad693499c0"
    },
    {
      "sha": "f998b7959e",
      "message": "Add inline keyword to ostream operator overloads for better linking on macOS and build compatibility. (#419)",
      "date": "2025-10-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/419",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f998b7959ed946c513479462acfdf09c163403af"
    },
    {
      "sha": "0e185efac0",
      "message": "Captured errors should be formatted as such. (#390)",
      "date": "2025-09-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/390",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0e185efac0fb814d720992f92b91e82eb7d12b78"
    },
    {
      "sha": "688cb371db",
      "message": "Fixed: clients are blocked after MULTI operation (#381)",
      "date": "2025-09-14",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/381",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/688cb371db5edb56f09811b9f63189dc55934fbf"
    },
    {
      "sha": "a5d63ae10f",
      "message": "Introduced new \"debug-mode\" configuration entry. (#339)",
      "date": "2025-08-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/339",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a5d63ae10f8d23953b6e5540880fd8d264096452"
    },
    {
      "sha": "446d9f8550",
      "message": "Enable ASan runs for OSS integ tests (#330)",
      "date": "2025-08-19",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/330",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/446d9f85501773fd730b62a7d6a9b72faa5ddba0"
    },
    {
      "sha": "858564a52f",
      "message": "Properly wait for replication group to reach stabilization status (#315)",
      "date": "2025-08-14",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/315",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/858564a52f12fb61b2538c2abdc9649139ba4d81"
    },
    {
      "sha": "1b71811d4d",
      "message": "Added support for cluster with replicas (#313)",
      "date": "2025-08-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/313",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1b71811d4d795fb20d82aefc12b6573a7a4a9b15"
    },
    {
      "sha": "3b82b53e66",
      "message": "Build script fixes (#307)",
      "date": "2025-08-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/307",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/3b82b53e66390f6698dd11c6422de81db6464fb9"
    },
    {
      "sha": "a16926323e",
      "message": "Allow running single integration test (#303)",
      "date": "2025-08-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/303",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a16926323ef94fdb23849688730aa6125402fa8f"
    },
    {
      "sha": "ca45eeb0a1",
      "message": "build.sh now runs both integration test suits (#298)",
      "date": "2025-08-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/298",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ca45eeb0a11c6731eed45f1a1dd8d70eb13c2403"
    },
    {
      "sha": "b84b016514",
      "message": "Do not hard coded \"localhost\" (#8)",
      "date": "2025-08-08",
      "repo": "valkey-test-framework",
      "pr_url": "https://github.com/valkey-io/valkey-test-framework/pull/8",
      "commit_url": "https://github.com/valkey-io/valkey-test-framework/commit/b84b0165147d45877cd0494274b2e05f6e72865f"
    },
    {
      "sha": "c6196332d2",
      "message": "valkey-test-framework: support creating cluster (#235)",
      "date": "2025-07-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/235",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c6196332d200a69e0c26af5df302e0e65584a5e0"
    },
    {
      "sha": "ed84b0494a",
      "message": "Allow user to provide a configuration file",
      "date": "2025-07-15",
      "repo": "valkey-test-framework",
      "pr_url": "https://github.com/valkey-io/valkey-test-framework/pull/6",
      "commit_url": "https://github.com/valkey-io/valkey-test-framework/commit/ed84b0494ad759b1575c31fe486cbdc8226560d5"
    },
    {
      "sha": "5c4b578a15",
      "message": "Added missing \"String\" configuration entry (#228)",
      "date": "2025-07-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/228",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5c4b578a151db59afb98c13cf3345d34b06c66a9"
    },
    {
      "sha": "08b14a76ff",
      "message": "Load JSON module into the test framework (#198)",
      "date": "2025-06-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/198",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/08b14a76ffdf5529d491e190aee2cf0e713eac54"
    },
    {
      "sha": "6c8e7777cf",
      "message": "Force clang on macOS",
      "date": "2025-06-25",
      "repo": "valkey-json",
      "pr_url": "https://github.com/valkey-io/valkey-json/pull/69",
      "commit_url": "https://github.com/valkey-io/valkey-json/commit/6c8e7777cfe27556fd309e1a72eed21d9a3455f6"
    },
    {
      "sha": "03b5b06a37",
      "message": "Integrate valkey-test-framework (#188)",
      "date": "2025-06-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/188",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/03b5b06a37f536a0ffb8df05da3997de74f17e5c"
    },
    {
      "sha": "cc56d79795",
      "message": "Fix broken CI (#192)",
      "date": "2025-06-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/192",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cc56d7979575f24e094a071b142c394941f781c9"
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
      "sha": "45222a225b",
      "message": "More resilient builds on different distros (#152)",
      "date": "2025-05-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/152",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/45222a225b593bc39ed6edc4561a0686926934e0"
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
      "sha": "9d8abed68d",
      "message": "Added valkey-search support (#259)",
      "date": "2025-05-27",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/259",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/9d8abed68d0e9a596eeb3d87babe477a76262f11"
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
      "sha": "3fc34f17d7",
      "message": "Fixed dumpring corrupted dump.rdb file (#131)",
      "date": "2025-05-19",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/131",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/3fc34f17d71fa58a3e29a5ab742293a3967e7935"
    },
    {
      "sha": "95ac614876",
      "message": "Dynamic thread pool (#126)",
      "date": "2025-05-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/126",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/95ac6148764558dda5a471c62332ffc9c6f79958"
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
      "sha": "0a803337b9",
      "message": "Support counting cores on aarch64 (#107)",
      "date": "2025-05-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/107",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0a803337b9c390d4142b66f0d56134b6322f04f5"
    },
    {
      "sha": "356ece8c69",
      "message": "Fixed crash in UT (#106)",
      "date": "2025-05-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/106",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/356ece8c6962b8b1cc659ea8b7222369d2437b05"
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
      "sha": "eec38de7fb",
      "message": "allow building with external libs (#85)",
      "date": "2025-04-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/85",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/eec38de7fb0423fb659b451b79a8e3420299e936"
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
      "sha": "f51fd6a62f",
      "message": "Small aarch64 fixes (#65)",
      "date": "2025-03-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/65",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f51fd6a62f0488b2c331c36147cd3805fb785fec"
    },
    {
      "sha": "f8bc378dec",
      "message": "[CMake] Check both arm64 and aarch64 for ARM based system architecture (#1829)",
      "date": "2025-03-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1829",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f8bc378dec04bf086fb097eccaa00396c72e24d0"
    },
    {
      "sha": "f31cf189c2",
      "message": "Fixed build error with CMake (#1806)",
      "date": "2025-03-02",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1806",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f31cf189c21a20f428a0b4714a8495885b04a370"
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
      "sha": "578e6ec83a",
      "message": "Initial work on OpenTelemetry (#2892)",
      "date": "2025-01-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2892",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/578e6ec83a144d2000a595d3398abb5097b48fa2"
    },
    {
      "sha": "b3b4bdcda4",
      "message": "CMake: fail on warnings (#1503)",
      "date": "2025-01-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1503",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b3b4bdcda40380048b302c6dd957396340b88d6c"
    },
    {
      "sha": "33f42d7fb5",
      "message": "CMake fixes + README update (#1276)",
      "date": "2024-11-22",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1276",
      "commit_url": "https://github.com/valkey-io/valkey/commit/33f42d7fb597ce28040f184ee57ed86d6f6ffbd8"
    },
    {
      "sha": "475dba768c",
      "message": "Allow user to set different logging directory by passing environment \u2026 (#2705)",
      "date": "2024-11-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2705",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/475dba768c82c4b1d84100c13740263442a5efe7"
    },
    {
      "sha": "5aaa5f376d",
      "message": "When no keys are provided, route to a random node to achieve the same\u2026 (#2715)",
      "date": "2024-11-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2715",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5aaa5f376d261bbc1bd44a1288352a97b7d76a84"
    },
    {
      "sha": "0d4b94baee",
      "message": "Java: added Client API for retrieving internal statistics (#2672)",
      "date": "2024-11-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2672",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0d4b94baee15891542a52b887f12520d84e4c73b"
    },
    {
      "sha": "ee14c3a615",
      "message": "Test framekwork fixes (#2628)",
      "date": "2024-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2628",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ee14c3a6153376442d9ec93dcf71a820d630a023"
    },
    {
      "sha": "07b3e7ae7a",
      "message": "Add CMake build system for valkey (#1196)",
      "date": "2024-11-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1196",
      "commit_url": "https://github.com/valkey-io/valkey/commit/07b3e7ae7a9e08101fa4dd50aebb8fa5fbdd4f1e"
    },
    {
      "sha": "84d09a636a",
      "message": "Added `Telemetry` support for GLIDE client (core only) (#2545)",
      "date": "2024-11-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2545",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/84d09a636a54b0134afbb3100c98d1151b679ed1"
    },
    {
      "sha": "15d57b23c6",
      "message": "`redis-rs` code cleanup: keep a single async runtime: `tokio` (#2459)",
      "date": "2024-10-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2459",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/15d57b23c667cc5b4076630617a649fc709f1742"
    },
    {
      "sha": "9d953d370e",
      "message": "Make redis-rs part of this repo (#2456)",
      "date": "2024-10-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2456",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9d953d370e59f1666818b9b335d0850e1d757541"
    },
    {
      "sha": "2239c59a22",
      "message": "Wrong routing by GLIDE (#2394)",
      "date": "2024-10-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2394",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2239c59a2232236868f2b00090aa580f96755667"
    },
    {
      "sha": "22a2cee01f",
      "message": "Reduce glide_rs.so size (for Java) (#2367)",
      "date": "2024-09-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2367",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/22a2cee01fc05cd51c357389047d403f121eacb9"
    },
    {
      "sha": "70b0ae8453",
      "message": "GO: performance improvement (#2196)",
      "date": "2024-08-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2196",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/70b0ae845303ced1daf230068ba051c422a4b018"
    },
    {
      "sha": "aa4fbae9a9",
      "message": "Java: re-enabled `xclaim` binary tests (#1867)",
      "date": "2024-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1867",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aa4fbae9a94238eec12a25b5a2f06fa78831ca46"
    },
    {
      "sha": "58780e75e6",
      "message": "Java transaction: fixed: `zunionstore` & `zinterstore` for binary version (#1846)",
      "date": "2024-07-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1846",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/58780e75e649c16ce214654e449a37318704dc64"
    },
    {
      "sha": "402c25853d",
      "message": "Java txn: completed the remaining commands to support binary version (#1777)",
      "date": "2024-07-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1777",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/402c25853dac60bf8dce13d58a1527e5191f0617"
    },
    {
      "sha": "1d4268cdcd",
      "message": "Java: continued work on making txn binary safe (#1750)",
      "date": "2024-07-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1750",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1d4268cdcd62db61cf03b91d00718db912a24888"
    },
    {
      "sha": "29a68ca61a",
      "message": "- Java transaction: Hash + List commands (#1744)",
      "date": "2024-07-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1744",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/29a68ca61ae17f7798d2cb07c0b60ddf8fdbc2b6"
    },
    {
      "sha": "111de9f6f7",
      "message": "Changed the API to support binary transaction (#1731)",
      "date": "2024-07-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1731",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/111de9f6f7b7bf4945b16a58ca5fa60cf3f65a84"
    },
    {
      "sha": "93b0f02f90",
      "message": "Added support for `append` + `smembers` (`GlideString` version) (#1629)",
      "date": "2024-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1629",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/93b0f02f90b6081c68ab0c5781fcaddaaf86a4c0"
    },
    {
      "sha": "99d395917f",
      "message": "Add overload methods using`GlideString` (#1606)",
      "date": "2024-06-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1606",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/99d395917fccf545a51d650ace2c770ceea0b063"
    },
    {
      "sha": "a9566a3691",
      "message": "Java: reverted byte[] overloading (#1598)",
      "date": "2024-06-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1598",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a9566a3691b89aff34ecae1efa70aa78806480b3"
    },
    {
      "sha": "0369b9c978",
      "message": "Node: convert `VerbatimString` into `Uint8Array` (#1588)",
      "date": "2024-06-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1588",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0369b9c9782770f912cc3cb29369fde9e9dfed6a"
    },
    {
      "sha": "7df249889b",
      "message": "Node binding: keep strings as binary data (#1563)",
      "date": "2024-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1563",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7df249889b7915399a23e07353d25854b348e0bb"
    },
    {
      "sha": "00e6319c13",
      "message": "- Java: extended the Rust API to allow returning non utf-8 encoded st\u2026 (#1526)",
      "date": "2024-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1526",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/00e6319c132264f017f1e25950d85d21e334f898"
    },
    {
      "sha": "f33f913468",
      "message": "Use bytes instead of str (#1488)",
      "date": "2024-06-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1488",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f33f913468faa7da8fe3110b293eb33e8bfe23fc"
    }
  ],
  "review_list": [
    {
      "sha": "9987e2bd6e",
      "message": "Generate release.h in the CMake build folder (#5860)",
      "date": "2026-12-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5860",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9987e2bd6ee2ffa4283f68f968e117a78406ce93"
    },
    {
      "sha": "9987e2bd6e",
      "message": "Generate release.h in the CMake build folder (#5860)",
      "date": "2026-12-30",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5860",
      "commit_url": "https://github.com/valkey-io/valkey/commit/9987e2bd6ee2ffa4283f68f968e117a78406ce93"
    },
    {
      "sha": "2083c425a9",
      "message": "Only rewrite commands.def and fmtargs.h when their content changes (#5861)",
      "date": "2026-12-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5861",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2083c425a9cee551430b3944fd73a7fd44cac428"
    },
    {
      "sha": "577523092d",
      "message": "Configure jemalloc in the CMake build folder and not in the source tree (#5839)",
      "date": "2026-12-16",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5839",
      "commit_url": "https://github.com/valkey-io/valkey/commit/577523092d4c52d8acb769e3537a16533d0d2055"
    },
    {
      "sha": "c33d8c3edb",
      "message": "Harden FT.INTERNAL_UPDATE and validate externally supplied metadata (#1770)",
      "date": "2026-11-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1770",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c33d8c3edbca8a1594cd30871a07383ee0898476"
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
      "sha": "cf5efa7019",
      "message": "make getMonotonicUs static in libvalkeylua (#4270)",
      "date": "2026-10-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4270",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cf5efa70192faedacb6741ee2a8f800d0482862f"
    },
    {
      "sha": "e4e2c3dcf0",
      "message": "Fix crash and wrong return values in the hash stringRef module API (#4504)",
      "date": "2026-10-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4504",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e4e2c3dcf02f28efbe3db2081ff8a3d4fa529f32"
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
      "sha": "754d9f15bc",
      "message": "zset bugfix - Fix lex range sentinel handling in the ordered index (#4497)",
      "date": "2026-09-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4497",
      "commit_url": "https://github.com/valkey-io/valkey/commit/754d9f15bcb32fb05c070a2f2389c81d001da9a9"
    },
    {
      "sha": "ad3b33e3ba",
      "message": "cmake: Fix missing release_header dependency for cli, benchmark, and gtest (#3683)",
      "date": "2026-05-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3683",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ad3b33e3ba95bcfee71830fe8f4aefbb26eb1ec8"
    },
    {
      "sha": "0c81b53d6a",
      "message": "Avoid having server.h being included by cli and benchmark (#3420)",
      "date": "2026-04-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3420",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0c81b53d6af3bcffecbcbadf50639e5969178333"
    },
    {
      "sha": "5fe1676e8a",
      "message": "fix: add null check for thread_monitor_ in GetAvgCPUPercentage (#760)",
      "date": "2026-02-22",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/760",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5fe1676e8ad03345e6d9818744097fbef4a10005"
    },
    {
      "sha": "a2c814f7de",
      "message": "Add grpc coordinator threads CPU time metric to INFO command (#674)",
      "date": "2026-02-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/674",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a2c814f7de8a98eadfe29e884692859b5e58e5ed"
    },
    {
      "sha": "9ea236a2a3",
      "message": "Minor code quality improvements (#621)",
      "date": "2026-02-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/621",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9ea236a2a33775f346502e28beb4989be7e2c9aa"
    },
    {
      "sha": "7e28676e33",
      "message": "Fix concurrency groups for integration asan and unit mac os tests (#676)",
      "date": "2026-02-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/676",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7e28676e33687884b7cef828dcdeead09eb5614a"
    },
    {
      "sha": "567f32e546",
      "message": "Better handling of nullptr in FromString String config (#550)",
      "date": "2025-12-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/550",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/567f32e546ce50e21c3de1444e43b652c2e0af4c"
    },
    {
      "sha": "a25fcad6cf",
      "message": "Add getter in config for the default value (#547)",
      "date": "2025-12-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/547",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a25fcad6cf68da1b4e8601c82b400eb192ca4f72"
    },
    {
      "sha": "be8b2368f6",
      "message": "Fix flaky save/restore test (#495)",
      "date": "2025-11-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/495",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/be8b2368f6a40cc783307bde28899e391803f90a"
    },
    {
      "sha": "db0089e991",
      "message": "Enable upload of integration test outputs (#426)",
      "date": "2025-10-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/426",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/db0089e99125394481687c159e20b4a192e0c2be"
    },
    {
      "sha": "7cbef1e01b",
      "message": "fix memory leak at config get (#388)",
      "date": "2025-09-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/388",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7cbef1e01b7214fdbf5d3cf26197e3d757618f68"
    },
    {
      "sha": "329da60728",
      "message": "Fix valkey and json module versions in build and integration test. (#363)",
      "date": "2025-09-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/363",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/329da60728229821c4a592f543b36cc964d8bcdb"
    },
    {
      "sha": "90e550e137",
      "message": "- Remove unused variable from test (#379)",
      "date": "2025-09-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/379",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/90e550e1376234fd16003c4d2fe56d9472e37a1f"
    },
    {
      "sha": "0d8a6dc02a",
      "message": "Implement Controlled Variables and TEST_COUNTER macros (#358)",
      "date": "2025-09-02",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/358",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0d8a6dc02a6c0f1468076479d0525e1ef439d5e6"
    },
    {
      "sha": "1828dfe4d6",
      "message": "refactor: Replace is_local_search boolean with SearchMode enum + add eviction tests (#347)",
      "date": "2025-08-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/347",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1828dfe4d61257826224159d141d6095cf8aa0d9"
    },
    {
      "sha": "022beaa64d",
      "message": "End to end test for JSON backfill replication. Plus enhances to pytest environment. (#320)",
      "date": "2025-08-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/320",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/022beaa64d60b083dd129e69f4cd4611a040d3e4"
    },
    {
      "sha": "641bca69e0",
      "message": "Implement Pause point (#346)",
      "date": "2025-08-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/346",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/641bca69e07b0801f68f99d3e40cdb44924478dd"
    },
    {
      "sha": "cbcb8b519a",
      "message": "Fix ASAN test failure (#335)",
      "date": "2025-08-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/335",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cbcb8b519a8c2e59dd7e7c83bca872d9aec82a91"
    },
    {
      "sha": "459889b3d3",
      "message": "Add a `max-worker-suspension` configuration for resuming workers after fork (#301)",
      "date": "2025-08-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/301",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/459889b3d33aceaf7cab10aaf4dd8fb8d8ac758e"
    },
    {
      "sha": "67a985b5fe",
      "message": "test: Add integration test for COPY command with search indexes (#328)",
      "date": "2025-08-19",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/328",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/67a985b5fe387b07a35cc68010f8dd50e2016fcf"
    },
    {
      "sha": "b32447762f",
      "message": "feat: add integration tests for expired hashes and FT.INFO parser (#311)",
      "date": "2025-08-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/311",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b32447762f40aef76160ba9a73a64aaf5e69a25d"
    },
    {
      "sha": "607a7982d5",
      "message": "Fix crash due to Valkey Timeout before Cancellation timeout (#309)",
      "date": "2025-08-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/309",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/607a7982d5ef82630b94a23523a192e2ebbbc7be"
    },
    {
      "sha": "ad9281a803",
      "message": "Add ACL integration tests (#304)",
      "date": "2025-08-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/304",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ad9281a803572830f79944e69a855c62b9df736e"
    },
    {
      "sha": "fba1a3822d",
      "message": "Add coordinator metadata health monitoring info field (#284)",
      "date": "2025-08-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/284",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fba1a3822d8eabcc2c816d2e8e0c4bbc03969041"
    },
    {
      "sha": "0e8cc8c899",
      "message": "Handle OOM during search command fanout (#268)",
      "date": "2025-08-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/268",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0e8cc8c899ce5e03bc0a7b68fd4f09eb0f7bb0d5"
    },
    {
      "sha": "40355d3b82",
      "message": "Reimplement timeout handling. (#249)",
      "date": "2025-07-31",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/249",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/40355d3b825941c0b67d989b4693ee7eb87b25ab"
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
      "sha": "b7cdc9fc25",
      "message": "Enhanced Metrics for Valkey Search Ingestion (#230)",
      "date": "2025-07-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/230",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b7cdc9fc25039d209be7cedc18c5a847336b6653"
    },
    {
      "sha": "436e5b04ca",
      "message": "Fix duplicated code (#220)",
      "date": "2025-07-14",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/220",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/436e5b04ca0798407bf6a459de2af551e35264c7"
    },
    {
      "sha": "78e4f65bd3",
      "message": "Add CPU metrics for reader and writer threads (#217)",
      "date": "2025-07-14",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/217",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/78e4f65bd36ed890bbbf2afc95e73c028e3ea74f"
    },
    {
      "sha": "a932c9bbf8",
      "message": "Add operational limits to create command (#214)",
      "date": "2025-07-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/214",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a932c9bbf8f36365a5ab81d1d1985ec2a20de210"
    },
    {
      "sha": "a69edd54d3",
      "message": "Add network byte counting to coordinator client (#212)",
      "date": "2025-07-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/212",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a69edd54d387adb9a606b2119f245cfd782073d8"
    },
    {
      "sha": "b6f344a855",
      "message": "Add FT._DEBUG command (#207)",
      "date": "2025-07-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/207",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b6f344a855e6b7d79cddf22aee2451b51ee7915e"
    },
    {
      "sha": "71e80207c2",
      "message": "Revision of info framework. (#202)",
      "date": "2025-07-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/202",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/71e80207c2681d1f24796b3da8a7b57cb6a769e9"
    },
    {
      "sha": "221d4c6024",
      "message": "Add coordinator port info metric (#177)",
      "date": "2025-06-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/177",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/221d4c602438b76f157ba7c52717dd1e1ee2eb46"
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
      "sha": "54b62de78b",
      "message": "fix compilation failure for release option (#154)",
      "date": "2025-05-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/154",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/54b62de78b66ebf4c592b8fae99fa5e23d5e1980"
    },
    {
      "sha": "75bfe3df15",
      "message": "Docs: fixed mkdocs workflow trigger, fixed transaction/batch sections (#3913)",
      "date": "2025-05-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3913",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/75bfe3df15708dc17d2d073536669e7ac2215c4c"
    },
    {
      "sha": "3a554993b3",
      "message": "Fixes to mkdocs site (#3667)",
      "date": "2025-04-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3667",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3a554993b3d35d60200ac5fbc539883a9f55644a"
    },
    {
      "sha": "692a75568b",
      "message": "Docs website: Added CD, added node script,  some hirarchy changes (#3581)",
      "date": "2025-04-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3581",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/692a75568b41e6ef85a5a2dc95fb38aaee345d07"
    },
    {
      "sha": "7fcdc4f552",
      "message": "Python: Change urls in docstrings to use markdown syntax (#3580)",
      "date": "2025-04-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3580",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7fcdc4f5523158e0b985125adcb2325d9128102b"
    },
    {
      "sha": "48148da03c",
      "message": "Added docs folder and infrastructure for mkdocs website (#3572)",
      "date": "2025-04-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3572",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/48148da03c53a23d87f33566cc681fc0e5406ee6"
    },
    {
      "sha": "b5a337800d",
      "message": "Core/FFI/Go: Add Support for Async and Sync Client Types in FFI (#3451)",
      "date": "2025-03-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3451",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b5a337800d912ae89d53acc6288fa4450eb638fa"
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
      "sha": "bf3685a48e",
      "message": "Automatically configure threadpool size based on physical cpu core count. (#60)",
      "date": "2025-03-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/60",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/bf3685a48e61c357824d1bc08de90973c32df926"
    },
    {
      "sha": "4f194ac8d2",
      "message": "Go/Core Refactor: Move FFI to a Dedicated Folder for Reusability (#3372)",
      "date": "2025-03-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3372",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4f194ac8d21cd3eeabb8a080e7d37cedf2413776"
    },
    {
      "sha": "79e577ecff",
      "message": "Core: OTEL - add http and grpc exporters (#3191)",
      "date": "2025-03-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3191",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/79e577ecff01592375240f2a24ec8b5c915c1f87"
    },
    {
      "sha": "cd94f51c84",
      "message": "Core: Open telemetry client config (#3023)",
      "date": "2025-02-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3023",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cd94f51c844a57dc3becad340f11f2ba606b3e19"
    },
    {
      "sha": "0bcca10f20",
      "message": "Add connection timeout configuration (#2823)",
      "date": "2024-12-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2823",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0bcca10f207a5958f3b7e6c228596396f62fd01e"
    },
    {
      "sha": "210ba24b42",
      "message": "Node allow uncovered slots cscan (#2815)",
      "date": "2024-12-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2815",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/210ba24b425b56f259b06709a9b9f783aeafc1f2"
    },
    {
      "sha": "96d974d64c",
      "message": "Core + Py: add allow_non_covered_slots to ClusterScan and related commands (#2814)",
      "date": "2024-12-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2814",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/96d974d64c0f37022633325a2183f3c6aa6e7479"
    },
    {
      "sha": "a86378590e",
      "message": "Ensure cluster client creation fail when engine is < 7.0 and sharded subscriptions are configured (#2819)",
      "date": "2024-12-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2819",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a86378590eb6553470bfda65f4ba03e767871ac5"
    },
    {
      "sha": "34afc93722",
      "message": "Node - Client API for retrieving internal statistics (#2727)",
      "date": "2024-11-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2727",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/34afc937228340c25db2c5c5a562cad91d9ebd21"
    },
    {
      "sha": "157ef1670a",
      "message": "Revert \"Python: add AZ Affinity ReadFrom strategy Support\" (#2719)",
      "date": "2024-11-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2719",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/157ef1670a5900145c7fe501ec0ead1c2227f555"
    },
    {
      "sha": "86fa0d4648",
      "message": "Python : Client API for retrieving internal statistics (#2707)",
      "date": "2024-11-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2707",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/86fa0d464819219360d2372ba086c27772dec923"
    },
    {
      "sha": "ddd98cc7f5",
      "message": "Core: add az awareness to read strategy (#2539)",
      "date": "2024-11-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2539",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ddd98cc7f5ea3d93786cfdb9f3f94e31bc5c33fd"
    },
    {
      "sha": "7d72b87529",
      "message": "Core: SlotMap refactor - Added NodesMap, Update the slot map upon MOVED errors (#2682)",
      "date": "2024-11-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2682",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7d72b87529f7d2e2e7c43f8e21dbbc50457690c2"
    },
    {
      "sha": "137c02eb20",
      "message": "Core: Release the read lock while creating connections inrefresh_connections",
      "date": "2024-11-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2630",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/137c02eb20483a8c73ad967f2adde0f49aa64bf8"
    },
    {
      "sha": "0e52ac95d6",
      "message": "Improve retry logic and update unmaintained dependencies for Rust lint CI (#2673)",
      "date": "2024-11-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2673",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0e52ac95d6b17cd8e7d38a471ac7c20c75e5c5d8"
    },
    {
      "sha": "b059785a4d",
      "message": "Core: Refactored the connection container lock to use a sync RwLock (#2643)",
      "date": "2024-11-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2643",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b059785a4de2fb6df40e4780f2157db0130cd394"
    },
    {
      "sha": "daa52059da",
      "message": "Remove obsolete build, test, and documentation scripts from redis-rs (#2667)",
      "date": "2024-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2667",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/daa52059dafa41840abce79b5ef1bd01e85da2dd"
    },
    {
      "sha": "7c2c5e45f3",
      "message": "Core: Add support for sending multi-slot JSON.MSET and JSON.MGET commands (#2587)",
      "date": "2024-11-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2587",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7c2c5e45f3ea88fbf0b32ff32a97c5b1631d1fcf"
    },
    {
      "sha": "3e41c1a69f",
      "message": "Go:Implementing List commands (#2434)",
      "date": "2024-11-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2434",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3e41c1a69fe7280b1ae26be65516b731d248ff49"
    },
    {
      "sha": "1f363554db",
      "message": "Go: Fixing the version of staticcheck (#2463)",
      "date": "2024-10-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2463",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1f363554db771b0c8ef25fcfb898da6e49029fbf"
    },
    {
      "sha": "3642038d37",
      "message": "Glide-core UDS Socket Handling Rework:",
      "date": "2024-10-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2482",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3642038d37442cad2e7ebd248a6338372a8aba69"
    },
    {
      "sha": "914fd60fc7",
      "message": "Avoid retrying on IO errors when it\u2019s unclear if the server received the request (#2479)",
      "date": "2024-10-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2479",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/914fd60fc74a5ceb7d0c24ff8df55995d32f7042"
    },
    {
      "sha": "936b70aa32",
      "message": "Implementing list commands (#2386)",
      "date": "2024-10-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2386",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/936b70aa3285e1a191bc7d1afd1c8cb817709d06"
    },
    {
      "sha": "ff97ca5c88",
      "message": "Merge pull request #2264 from MikeMwita/implement-ping-command",
      "date": "2024-10-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2264",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ff97ca5c88ccacfd273ba278ef0c34478ad9d0d0"
    },
    {
      "sha": "e5c1bae19d",
      "message": "Fix Java CI to run on main repo only (#2404)",
      "date": "2024-10-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2404",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e5c1bae19dcf635ceb67e330410f4d9b45376556"
    },
    {
      "sha": "109b5bacf7",
      "message": "Fix logger initialization on readonly filesystems (#2391)",
      "date": "2024-10-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2391",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/109b5bacf724b6e62e057a25413646d043c499ac"
    },
    {
      "sha": "1496c84dc4",
      "message": "Go: Implementing List commands (#2370)",
      "date": "2024-10-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2370",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1496c84dc4b2b1f32a7648e20137efd537cae178"
    },
    {
      "sha": "4b53749696",
      "message": "Go:Implement GetEx command (#2329)",
      "date": "2024-10-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2329",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4b537496967cbd3b265fe6b3ba856a98a3dcc004"
    },
    {
      "sha": "2c7ec4de68",
      "message": "Go: Check the response type sent from rust in Go (#2310)",
      "date": "2024-09-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2310",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2c7ec4de68939702938e6caea84962d834351941"
    },
    {
      "sha": "634f1c8be2",
      "message": "Go: Implementing Hash commands (#2226)",
      "date": "2024-09-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2226",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/634f1c8be292bdb58f14e97cd997392fa8add537"
    },
    {
      "sha": "147fe8b902",
      "message": "Go: Handling generic arrays instead of only string arrays (#2289)",
      "date": "2024-09-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2289",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/147fe8b902f70e4507179be9ec37fd731730078d"
    },
    {
      "sha": "11da7d9681",
      "message": "Merge pull request #2278 from valkey-io/detect_disconnects",
      "date": "2024-09-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2278",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/11da7d9681c15803428ed2c61423ce93800e6f15"
    },
    {
      "sha": "284247bbea",
      "message": "Merge pull request #2218 from janhavigupta007/go/multi_string_commands",
      "date": "2024-09-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2218",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/284247bbea87148696cce01f5f2a3496e5405001"
    },
    {
      "sha": "7d0ddf5bba",
      "message": "Java: Update workflow to zip bundle files and use build-matrix.json (#2128)",
      "date": "2024-09-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2128",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7d0ddf5bbaee3ff83ec9ac836f4fff5937a63214"
    },
    {
      "sha": "63744e2aa5",
      "message": "Go: Implement incr and decr commands (#2213)",
      "date": "2024-09-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/2213",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/63744e2aa57f8897b2c2d0175eaa95cbd185696f"
    },
    {
      "sha": "322d8d79bc",
      "message": "Go client: Adding a skeleton to create client connection and invoke SET and GET commands. (#1937)",
      "date": "2024-08-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1937",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/322d8d79bc76723074b92f72bfc980d5f57db461"
    },
    {
      "sha": "322d8d79bc",
      "message": "Go client: Adding a skeleton to create client connection and invoke SET and GET commands. (#1937)",
      "date": "2024-08-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1937",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/322d8d79bc76723074b92f72bfc980d5f57db461"
    },
    {
      "sha": "7c5f75b4e4",
      "message": "Node: change simple string to return bytes (#1946)",
      "date": "2024-07-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1946",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7c5f75b4e4e43bdbc8fbfde4d1688521f090b251"
    },
    {
      "sha": "eda63833cf",
      "message": "Fix python example (#1866)",
      "date": "2024-07-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1866",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/eda63833cf02799b4b7dff0ae8f5326b5e6f3a1b"
    },
    {
      "sha": "eda63833cf",
      "message": "Fix python example (#1866)",
      "date": "2024-07-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1866",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/eda63833cf02799b4b7dff0ae8f5326b5e6f3a1b"
    },
    {
      "sha": "a580e0ae88",
      "message": "Merge pull request #1849 from asheryerm/asher-lifesaver2",
      "date": "2024-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1849",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a580e0ae88236cc73776c9a6cf89e920199583cb"
    },
    {
      "sha": "ea63d5bc38",
      "message": "changed cluster scan to bytes (#1850)",
      "date": "2024-07-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1850",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ea63d5bc387fe33a08b49e12aee67137130c730c"
    },
    {
      "sha": "5dc0dc7c50",
      "message": "Uncomment commented integration tests (#1851)",
      "date": "2024-07-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1851",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5dc0dc7c50d55cdcf404949ac9ec4190f3ab2f6d"
    },
    {
      "sha": "e318665f88",
      "message": "support xgroup, xread and xreadgroup  with GlideString (#1841)",
      "date": "2024-07-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1841",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e318665f88da26c36d18df9e16e381c5893fb0ff"
    },
    {
      "sha": "bf7cc691d3",
      "message": "Add function list binary output support (#1800)",
      "date": "2024-07-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1800",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bf7cc691d38a6dff3e18257ca21f61b1b2ab50d0"
    },
    {
      "sha": "b281ec850c",
      "message": "remove using toGlideStringArgs() and use ArgsBuilder instead (#1782)",
      "date": "2024-07-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1782",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b281ec850c7d39aa82cc3f40286c02d5b6dfb43d"
    },
    {
      "sha": "73ec4841e2",
      "message": "support functionStats with GlideString (#1779)",
      "date": "2024-07-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1779",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/73ec4841e2216b75564694eb271176a06f6cbe21"
    },
    {
      "sha": "dcea082646",
      "message": "support geosearch and geosearchstore with GlideString (#1745)",
      "date": "2024-07-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1745",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dcea08264676ff601e5292ab8efbee9da4fc0071"
    },
    {
      "sha": "3168f34bf4",
      "message": "added hrandfield binary functions (#1761)",
      "date": "2024-07-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1761",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3168f34bf46ffd9f159468a4aad43cabbbf4e235"
    },
    {
      "sha": "90e5c880d8",
      "message": "Lua binary support (#1729)",
      "date": "2024-07-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1729",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/90e5c880d8c8c0acaa93962a408c35367590617a"
    },
    {
      "sha": "dc8ee67daf",
      "message": "support functionLoad and functionDelete with GlideString (#1730)",
      "date": "2024-07-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1730",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dc8ee67daf4a230f6db714854145271921f32270"
    },
    {
      "sha": "2c9f5a1b3f",
      "message": "support hscan, sscan and zscan with GlideString (#1728)",
      "date": "2024-07-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1728",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2c9f5a1b3fbc005a74e26474c1271f82beca221d"
    },
    {
      "sha": "2acc4bbfbf",
      "message": " support hvals, hmget, hkeys, geohash, geoadd, srandmember, sort, sort_ro and sortStore with GlideString (#1691)",
      "date": "2024-07-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1691",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2acc4bbfbf034621ecac8e6c35caf8ae7dafe978"
    },
    {
      "sha": "7907ca88f1",
      "message": "support getex, lpos, xtrim, bitfield and bitfield_ro with GlideString (#1686)",
      "date": "2024-07-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1686",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7907ca88f1e36005876f550c736b8747fcf2985b"
    },
    {
      "sha": "69427e9927",
      "message": "Added support for decr decrby del hdel pfadd pfcount pfmerge (#1693)",
      "date": "2024-07-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1693",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/69427e99279316dd0ec97a283ed548760afea5aa"
    },
    {
      "sha": "fb9fe8602b",
      "message": "support hset, hget, lindex, linsert, blmove, incr, hlen and lmove wit\u2026 (#1667)",
      "date": "2024-06-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1667",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fb9fe8602b346a167e8efc9c3391cea9d06d8f84"
    },
    {
      "sha": "d6088cd73d",
      "message": "Support GlideString for sdiff commands (#1722)",
      "date": "2024-06-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1722",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d6088cd73d3c6311782b149495c5ead90c794b1d"
    },
    {
      "sha": "d5cb19dc65",
      "message": "Support of GlideString interface for echo command (#1668)",
      "date": "2024-06-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1668",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d5cb19dc651ec00c2ed09ce3d4f654ea8e390f12"
    },
    {
      "sha": "3e2d969b2d",
      "message": "Support of GlideString interface for sinter, sinterstore and sintercard commands (#1687)",
      "date": "2024-06-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1687",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3e2d969b2dafcccd7e5029700a19620568deae69"
    },
    {
      "sha": "e573c61405",
      "message": "support lset, hexists, sismember and copy with GlideString (#1651)",
      "date": "2024-06-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1651",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e573c614055036e57e55f5cb0363d87bf5be9ff3"
    },
    {
      "sha": "9312976c8a",
      "message": "support hsetnx, watch, type and unlink with GlideString (#1641)",
      "date": "2024-06-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1641",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9312976c8a87d6b8ec0ffda5b454ebee74c1ab43"
    },
    {
      "sha": "5a0b405707",
      "message": "support move, ltrim, sadd, srem, scard and smove with GlideString (#1638)",
      "date": "2024-06-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1638",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5a0b405707e02b781678548da2b603eeac472b86"
    },
    {
      "sha": "5b3f7cab2a",
      "message": "support geodist, getbit, setbit and xack with GlideString (#1635)",
      "date": "2024-06-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1635",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5b3f7cab2a4c0c5f50019650c213659eec05e98e"
    },
    {
      "sha": "5b3f7cab2a",
      "message": "support geodist, getbit, setbit and xack with GlideString (#1635)",
      "date": "2024-06-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1635",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5b3f7cab2a4c0c5f50019650c213659eec05e98e"
    },
    {
      "sha": "44e4c88c28",
      "message": "GS version of ttl, pttl, expire, pexpire, expireAt, pexpireAt, expireTime, pexpireTime, exists (#1637)",
      "date": "2024-06-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1637",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/44e4c88c286cd4da8fea7abc82b0fe561480fd41"
    },
    {
      "sha": "18b32fee9b",
      "message": "support objectEncoding, objectFreq, objectIdletime and objectRefcount\u2026 (#1642)",
      "date": "2024-06-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1642",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/18b32fee9b004c689f9efe8f7b65322c10d7121d"
    },
    {
      "sha": "8468f9d4d6",
      "message": "support geopos, zmscore, persist, rename and renamex with GlideString (#1636)",
      "date": "2024-06-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1636",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8468f9d4d6c3e91a653049815ebfb352397edf5c"
    },
    {
      "sha": "8468f9d4d6",
      "message": "support geopos, zmscore, persist, rename and renamex with GlideString (#1636)",
      "date": "2024-06-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1636",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8468f9d4d6c3e91a653049815ebfb352397edf5c"
    },
    {
      "sha": "66d97e5762",
      "message": "support zintercard, zdiffstore, zremrangebyrank, lpush, lpushx, lrem,\u2026 (#1634)",
      "date": "2024-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1634",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/66d97e57627efcbaf4b9e70001e8c39e34d0fb5e"
    },
    {
      "sha": "d6595bfc9c",
      "message": "support zincrby, zrem, zrank, zscore and zcard with GlideString (#1633)",
      "date": "2024-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1633",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d6595bfc9cb1dd14b45a7d6d3bf486fcc4162144"
    },
    {
      "sha": "a41887a0ed",
      "message": "support llen, strlen, xlen and hstrlen with GlideString (#1632)",
      "date": "2024-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1632",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a41887a0ed7d2d61705f42a931d2be3d1d3cc23a"
    },
    {
      "sha": "6242abbf95",
      "message": "support hincrby, hincrbyfloat, incrby and incrbyfloat with GlideString (#1630)",
      "date": "2024-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1630",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6242abbf9576a51dffaa9934c15d8c346ade1cd5"
    },
    {
      "sha": "62da7f89c7",
      "message": "support bitop, bitpos and xdel with GlideString (#1628)",
      "date": "2024-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1628",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/62da7f89c72bb9a1dc34eef6ca96f64f6ee2796e"
    },
    {
      "sha": "8f03ac99a2",
      "message": "support bitcount with GlideString (#1627)",
      "date": "2024-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1627",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8f03ac99a2fc294a1428cc5d5941599f9411aab6"
    },
    {
      "sha": "1403456b5d",
      "message": "Standalone Client: Raise an error if more than one primary node is found (#1487)",
      "date": "2024-06-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/1487",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1403456b5d523b43019686cea26f2d519006bd46"
    }
  ]
}

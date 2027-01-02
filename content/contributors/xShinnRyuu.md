{
  "title": "xShinnRyuu",
  "login": "xShinnRyuu",
  "avatar_url": "https://avatars.githubusercontent.com/u/54688146?v=4",
  "score": 722,
  "commit_count": 258,
  "review_count": 464,
  "repos": [
    ".github",
    "spring-data-valkey",
    "valkey-glide",
    "valkey-glide-csharp",
    "valkey-glide-docs",
    "valkey-glide-php",
    "valkey-glide-ruby"
  ],
  "commit_list": [
    {
      "sha": "8456fa63e3",
      "message": "fix(java): stop routed requests with an IPv6 address or an empty or null slot key from running on every node (#8568)",
      "date": "2027-01-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8568",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8456fa63e3372f1e8dea54543fd83a50eea35f86"
    },
    {
      "sha": "bcb4fadfb9",
      "message": "fix(core)!: keep a batch's commands for a slot with no connected owner on one node (#8259)",
      "date": "2027-01-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8259",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bcb4fadfb9bc1fe3662345bcba29c6d8c9270aff"
    },
    {
      "sha": "45eeed54fb",
      "message": "ci(codeql): skip unchanged languages on PRs and scan C/C++ without a build (#8546)",
      "date": "2027-01-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8546",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/45eeed54fbd07067637f9f63993ab7e3d6a098b6"
    },
    {
      "sha": "e666c6a4f9",
      "message": "test(python): fix flaky test_tcp_nodelay_configuration (#7395)",
      "date": "2027-01-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7395",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e666c6a4f90a81fa8e4e7c6389388ddb1689f87d"
    },
    {
      "sha": "43a8dc9050",
      "message": "fix(ffi): read command arguments without undefined behaviour and cover commands in Miri (#8434)",
      "date": "2027-01-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8434",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/43a8dc905035ebf1cda96d8ba189955eca32a862"
    },
    {
      "sha": "48f03106a5",
      "message": "fix(go): return RequestError for server errors (#8346)",
      "date": "2026-12-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8346",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/48f03106a54a1d8fcc85645e4df08233c322a527"
    },
    {
      "sha": "a686e4ce04",
      "message": "test(python): give each pwsh test its own cache directory (#8018)",
      "date": "2026-12-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8018",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a686e4ce04f72aa8c7986381897ca0d8834ca3b1"
    },
    {
      "sha": "fecd5190d8",
      "message": "fix(core): close a dropped connection without waiting for replies nobody awaits (#8360)",
      "date": "2026-12-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8360",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fecd5190d8e6a6812d39459a5c82a3a578643204"
    },
    {
      "sha": "88601007a7",
      "message": "fix(python): stop leaking a pending future when a command's arguments fail to encode (#8553)",
      "date": "2026-12-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8553",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/88601007a7965aeb376c9cbfe742e5879ec8ccc2"
    },
    {
      "sha": "006ea58fe6",
      "message": "ci(python): build the macOS x86_64 sync library once per release (#8356)",
      "date": "2026-12-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8356",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/006ea58fe62dcd993d5bc49e77362585c923a71d"
    },
    {
      "sha": "6ab81900b8",
      "message": "fix(tls): trust certificates passed to TrustIssuer(X509Certificate2) (#758)",
      "date": "2026-12-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/758",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/6ab81900b86af802da82d982855bb8b6becb382c"
    },
    {
      "sha": "1921a1cb79",
      "message": "fix(core): keep every root certificate when an entry lacks a trailing newline (#8566)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8566",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1921a1cb79ea818a1e378012e785925226ed1ddd"
    },
    {
      "sha": "fb49ef5123",
      "message": "perf(core): return an HGETALL map as is when it needs no conversion (#8408)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8408",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fb49ef5123d723794753c9c4849ca63067e73f78"
    },
    {
      "sha": "0caafd7efd",
      "message": "chore(deps): bump valkey-glide to fe28e1c5f (#608)",
      "date": "2026-12-30",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/608",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/0caafd7efd7291745cc58eb0b13ba287e98b1843"
    },
    {
      "sha": "e1ff13f1e1",
      "message": "chore(deps): bump valkey-glide submodule to fe28e1c (#528)",
      "date": "2026-12-30",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/528",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/e1ff13f1e11cd08ba104ba0e5fceb3c014c047fd"
    },
    {
      "sha": "fe28e1c5f1",
      "message": "ci(java): install Corretto instead of Temurin in every setup-java step (#8463)",
      "date": "2026-12-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8463",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fe28e1c5f18c85e69fc6a9c88b66a7a0d9fa6839"
    },
    {
      "sha": "2e4a3748fd",
      "message": "fix(java): keep SslVerifyMode.INSECURE with a connection timeout and reject a custom HostnameVerifier next to SslOptions in the Jedis compatibility layers (#8398)",
      "date": "2026-12-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8398",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2e4a3748fdc0c377a45c064ac494a252f1e73a7b"
    },
    {
      "sha": "b72cd45997",
      "message": "test(python): send the unkillable tests' SCRIPT KILL and FUNCTION KILL only to the busy node (#8066)",
      "date": "2026-12-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8066",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b72cd459977acb5aca2c13e0ec876096776c7e40"
    },
    {
      "sha": "0a194ea53d",
      "message": "fix(core): ignore out-of-range slots in CLUSTER SLOTS and MOVED replies (#8417)",
      "date": "2026-12-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8417",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0a194ea53dd7c5e2acb4b23dcf1eecf64e90857f"
    },
    {
      "sha": "9d4675233d",
      "message": "fix(ffi): stop printing every failed sync command to stderr (#8400)",
      "date": "2026-12-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8400",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9d4675233d49dee8de320419ea16d52ad07e6918"
    },
    {
      "sha": "eb6295acd6",
      "message": "test(core): fix shared-cluster flakes in cluster_client_tests (#8107)",
      "date": "2026-12-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8107",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/eb6295acd67e6fb84fa8f90bfb34fc4e9238fcab"
    },
    {
      "sha": "2db4323adc",
      "message": "build(python): stop building the unused PyO3 module into the async wheel (#8367)",
      "date": "2026-12-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8367",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2db4323adc409d68161b673de86dffd46b802902"
    },
    {
      "sha": "456abe4595",
      "message": "fix(core): count each standalone connection out of total_connections once (#8270)",
      "date": "2026-12-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8270",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/456abe4595e8f5744f1a89f67961bf35cc45d3ff"
    },
    {
      "sha": "cc1b197f24",
      "message": "ci: limit rustfmt to the binding's own crate (#769)",
      "date": "2026-12-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/769",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/cc1b197f24abd7b3f91e918fb43e9be9cc620ac3"
    },
    {
      "sha": "500c918a4d",
      "message": "ci: remove use-self-hosted macOS runner option (#517)",
      "date": "2026-12-24",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/517",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/500c918a4d4aaec88f41da767cf044701275cba6"
    },
    {
      "sha": "e1c2321ddb",
      "message": "chore(ruby): remove unused create_client FFI binding (#518)",
      "date": "2026-12-24",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/518",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/e1c2321ddb3734c98ce22cc6ffd891a8f744f4f4"
    },
    {
      "sha": "9a1fb51f20",
      "message": "perf(core): check a reply for an error before rebuilding it (#8154)",
      "date": "2026-12-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8154",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9a1fb51f20fe9606efca79f0558162b0b52a1d7d"
    },
    {
      "sha": "f373943a1f",
      "message": "ci(python): build the macOS x86_64 wheels on Apple Silicon and test them on Intel (#8323)",
      "date": "2026-12-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8323",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f373943a1f78470f5975f99203b2d7315e0bcf6f"
    },
    {
      "sha": "d834560fae",
      "message": "fix(core)!: a scope acquire on a closed client or pool reports Closing, not Disconnect (#7976)",
      "date": "2026-12-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7976",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d834560fae2a047c7d1d53081ece5700961ed6df"
    },
    {
      "sha": "af1ab46a41",
      "message": "fix(core): correct timeout watchdog phase in cluster mode and label retry waits (#7970)",
      "date": "2026-12-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7970",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/af1ab46a41a2bbfbe8c701b6b8b4c33dfa60bd4f"
    },
    {
      "sha": "3fdb9976db",
      "message": "build: bump semver to 7.8.6 in utils and dependabot-deps (#8393)",
      "date": "2026-12-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8393",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3fdb9976dbf51e70da2e7f1f8025f4a4b4f06d2a"
    },
    {
      "sha": "07cc0b8569",
      "message": "build(deps): bump the OpenTelemetry crates to 0.33.1 (#8373)",
      "date": "2026-12-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8373",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/07cc0b85691ee31a5a167ca38414b97a6853cfe6"
    },
    {
      "sha": "b9ba262d03",
      "message": "feat(core): honor GLIDE_TOKIO_WORKER_THREADS in every GLIDE runtime (#8155)",
      "date": "2026-12-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8155",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b9ba262d03ff3058a5addb7e112b590dcb210ac1"
    },
    {
      "sha": "b4c4664025",
      "message": "feat(core, node): add connectInBackground for non-blocking client creation with fail-fast commands (#8175)",
      "date": "2026-12-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8175",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b4c4664025878118600e4e2460296128b2696e0d"
    },
    {
      "sha": "16a6c4bf0b",
      "message": "ci(python): build the sync wheels' FFI library once and skip the unused Homebrew protobuf (#8303)",
      "date": "2026-12-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8303",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/16a6c4bf0b9b8dda401b433a6643cfaf9d1a0c74"
    },
    {
      "sha": "aeeb76de2e",
      "message": "test(node): give the IAM test request a TLS mode and run the native unit tests in CI (#8296)",
      "date": "2026-12-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8296",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aeeb76de2e9935bbdcb3a9b63b0721551ea6e194"
    },
    {
      "sha": "a8e7b2368d",
      "message": "fix(core, ffi): stop a cancelled script call from running under another script's hash (#8134)",
      "date": "2026-12-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8134",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a8e7b2368d5fd32d89020202647fe41f5823e301"
    },
    {
      "sha": "56064460bc",
      "message": "ci(node): publish older npm release lines under latest-MAJOR.MINOR (#8278)",
      "date": "2026-12-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8278",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/56064460bc2e8ffd4309e2dd13818abd7817f420"
    },
    {
      "sha": "18ff88c9dd",
      "message": "fix(core)!: let multi-key commands fall back when a slot's owner has no connection (#7971)",
      "date": "2026-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7971",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/18ff88c9dda305bd32771eae75588d31a16bdbe2"
    },
    {
      "sha": "44ea820f11",
      "message": "fix(java): honor every GeoSearchParam option in the Jedis compatibility layer (#7194)",
      "date": "2026-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7194",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/44ea820f115cb1a1cc7a465d4c783c846bdfa491"
    },
    {
      "sha": "1f8ba88652",
      "message": "fix(core): include the INFO REPLICATION replies in the standalone \"No primary node found\" error (#7934)",
      "date": "2026-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7934",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1f8ba886521fac6e04e38f557c9a16000ac65601"
    },
    {
      "sha": "7b82b81a5a",
      "message": "test(core): fix flaky test_select_command_database_persistence_after_reconnection (#7826)",
      "date": "2026-12-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7826",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7b82b81a5afb806db40d05772161ee7200afa673"
    },
    {
      "sha": "2a1ba78750",
      "message": "test(go): deflake TestSubscriptionSyncTimestampMetricOnSuccess (#7265)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7265",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2a1ba78750dfe3a7b9f2b8c50288aedec348c1ab"
    },
    {
      "sha": "092c642123",
      "message": "test(python): aim the MIGRATE error cases at a refused local port (#7925)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7925",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/092c64212344cb374799929027d4ad4f2d036f18"
    },
    {
      "sha": "fd0f38b910",
      "message": "test(utils): never hand the same port to two nodes of one test cluster (#8011)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8011",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fd0f38b9107503bda30101bcfc234759ef3ed3c8"
    },
    {
      "sha": "2dfc57f429",
      "message": "fix(core): allow transactions in read-only isolated scopes (#8159)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8159",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2dfc57f42927cdf125efdff5f0ccc959050ea810"
    },
    {
      "sha": "a6f23fdb51",
      "message": "test(go): stop integration tests importing the internal package (#8189)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8189",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a6f23fdb51c8d730858d901e3700578656389022"
    },
    {
      "sha": "9359f0e4cc",
      "message": "fix(node): stop queueing and leaking non-message push notifications (#8089)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8089",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9359f0e4cc8bde45fdda04d4171cbf7d5c2b7e13"
    },
    {
      "sha": "d7302f5254",
      "message": "fix(core): keep replica-required routes and cluster scans on replicas (#8091)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8091",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d7302f5254b7e39f32ce7c16581d3ee75e36fcd7"
    },
    {
      "sha": "2c6ffe13bf",
      "message": "fix(python): keep a MonitorClient's callback alive until the core stops calling it (#8101)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8101",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2c6ffe13bfeabe6fa9c1f3ad9fff2104c4d5117b"
    },
    {
      "sha": "c51557d462",
      "message": "fix(core): share GLIDE_TOKIO_WORKER_THREADS parsing between Java and the FFI (#8001)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8001",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c51557d4628e5134118b1b20a065553298b95a5d"
    },
    {
      "sha": "3a48b72d86",
      "message": "fix(python): make the credential provider registry lock reentrant (#8100)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8100",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3a48b72d86c5426fefcc42f40802564e4be78c0f"
    },
    {
      "sha": "aa6fe629d9",
      "message": "fix(node): raise protobufjs to 7.6.6 and patch npm dev advisories (#8136)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8136",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aa6fe629d9fa00b62e42b5f20eb6b09eb715d112"
    },
    {
      "sha": "c8c764e47a",
      "message": "perf(python): reuse the sync client's FFI instance in ClientPool (#8099)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8099",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c8c764e47a0748c94a1818707e3270560c986505"
    },
    {
      "sha": "32b3fa8c3a",
      "message": "test(ruby): filter OTel test spans by per-test trace id (#435)",
      "date": "2026-12-11",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/435",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/32b3fa8c3a8707cdb63f56cc2899ab334deb13b0"
    },
    {
      "sha": "00d8bfb6a0",
      "message": "refactor(python): remove the unused sync _handle_command_response and its handlers (#8098)",
      "date": "2026-12-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8098",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/00d8bfb6a0c29aba900c5b40c75d287fd293b69b"
    },
    {
      "sha": "c12a21ddb0",
      "message": "perf(python): build the async client's FFI instance once (#8102)",
      "date": "2026-12-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8102",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c12a21ddb0eaf9d729ab13e8fd40009e0f00e155"
    },
    {
      "sha": "2b1cd3ffd3",
      "message": "test(ffi): give each test server its own port and wait for it to answer PING (#7933)",
      "date": "2026-12-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7933",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2b1cd3ffd3e640dc66b8ed2b2ebe48d745740634"
    },
    {
      "sha": "f6e942d8af",
      "message": "fix(go): send whole-second EXPIRE TTLs of 1,000,000 s or more as integers (#8072)",
      "date": "2026-12-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8072",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f6e942d8af857e11984411a9310cfe813e947ea9"
    },
    {
      "sha": "52cb748054",
      "message": "fix(core): skip non-covered slots in cluster scan in linear time (#7961)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7961",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/52cb74805495c8b7a3f7c60ac1585041e0cccbc0"
    },
    {
      "sha": "81ee3a8064",
      "message": "ci(protoc): retry setup-protoc on transient GitHub server error (#7797)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7797",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/81ee3a8064c39a11b912f0bc8f25b0ceb4b26dfe"
    },
    {
      "sha": "4dfd56b563",
      "message": "test(core): retry reconnect pipelines until no entry is a server error (#7932)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7932",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4dfd56b5636f8c14d5cc95286023900b0261f04d"
    },
    {
      "sha": "22c86ccf46",
      "message": "test(java): deflake config_reset_stat via command-scoped counter (#7928)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7928",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/22c86ccf46ae6fb6335cbb5a7edbdaf614541722"
    },
    {
      "sha": "4ac644c3bc",
      "message": "test(python): flush functions before the FUNCTION LIST count test (#7920)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7920",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4ac644c3bc2180ed14fdaebf773f8c39df500bf3"
    },
    {
      "sha": "1e7fc88d5e",
      "message": "test(java): fix flaky migrate and object-encoding stream tests (#7927)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7927",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1e7fc88d5ea0bd7be6a80481dba350abbb3b98e9"
    },
    {
      "sha": "33b59cb83b",
      "message": "test(core): wait for pubsub subscriptions to move after failover and slot migration (#7900)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7900",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/33b59cb83bf193bea8cad980243eabf2e8fae3ef"
    },
    {
      "sha": "d2dea6b4d6",
      "message": "test(python): fix flaky test_sync_inflight_request_limit race (#7400)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7400",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d2dea6b4d6067027da48e67601cd9a25c7fe8473"
    },
    {
      "sha": "07d93c7a17",
      "message": "test(python): use the harness standalone server in free-threading tests (#7909)",
      "date": "2026-12-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7909",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/07d93c7a17b18935e7c2e5b838a8ea2ce205d308"
    },
    {
      "sha": "000b8deca6",
      "message": "fix(deps): bump serde_json to 1.0.157 for RUSTSEC-2026-0649 and RUSTSEC-2026-0650 (#8043)",
      "date": "2026-12-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8043",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/000b8deca679b23a473584be0066703ebd77c837"
    },
    {
      "sha": "296f93d0eb",
      "message": "test(core): fix flaky test_server_assisted_nil_invalidation_flushes_cache (#7906)",
      "date": "2026-12-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7906",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/296f93d0ebfc20525ba4392dc8b16462ef3a3377"
    },
    {
      "sha": "aef0a74cd2",
      "message": "chore(deps): bump valkey-glide to bf03c7f22 (#508)",
      "date": "2026-12-04",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/508",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/aef0a74cd28c8ab5070abf983aba044200485aea"
    },
    {
      "sha": "30b4786a5e",
      "message": "test(ruby): make test_wait independent of replica count (#458)",
      "date": "2026-12-04",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/458",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/30b4786a5e7b02f598f7fac0fd6c149728e663db"
    },
    {
      "sha": "bf03c7f225",
      "message": "fix(go): return OK from FunctionKill and fix the flaky function kill tests (#7949)",
      "date": "2026-12-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7949",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bf03c7f225558c959252ebc46115c673f0ded636"
    },
    {
      "sha": "ce26538c19",
      "message": "test(core): avoid duplicate test ports and retry pool server bind collisions (#7931)",
      "date": "2026-12-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7931",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ce26538c1958ae92e2a48f92723f2fc312bbc3b7"
    },
    {
      "sha": "f6bb2b4975",
      "message": "feat: return per-node info results from a dedicated infoWithPartialResults, as NodeResult entries in Java (Reply or Failure, with match) and Go (#7948)",
      "date": "2026-12-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7948",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f6bb2b497592b297396e4ff089264c0382dae0cb"
    },
    {
      "sha": "d6f6efd886",
      "message": "feat(rust): info_with_partial_results for the cluster client (#7752)",
      "date": "2026-12-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7752",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d6f6efd886f7bb1a1f6e3b0436a9b6faaa299838"
    },
    {
      "sha": "03c1d00be6",
      "message": "build(deps): bump pin-project-lite to 0.2.19 in every Cargo.lock (#7960)",
      "date": "2026-12-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7960",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/03c1d00be6fee84e03954bd8a7990acd9507b95a"
    },
    {
      "sha": "cab9d3fffb",
      "message": "build(deps): bump pin-project-lite to 0.2.19 (#693)",
      "date": "2026-12-02",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/693",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/cab9d3fffb9674ebf264616d5e44a836f7688254"
    },
    {
      "sha": "b850c9979c",
      "message": "test(java): fix flaky IamTokenCallbackTest deadlines (#7733)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7733",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b850c9979c40dd8412e40bd7a15fa8fc6790415b"
    },
    {
      "sha": "b5f4a2be2a",
      "message": "fix(python): stop test_response_failure_preserves_later_frames flaking on StopIteration (#7590)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7590",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b5f4a2be2a9688a9f04ddd6da9a0b83a319ebd76"
    },
    {
      "sha": "a032e1098f",
      "message": "feat(python): allow_partial_results option for cluster info() (#7757)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7757",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a032e1098f40978924015f7a786560051180a415"
    },
    {
      "sha": "c18ef409b7",
      "message": "test(node): pin single-node route and lost-primary timeout for partial info results (#7910)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7910",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c18ef409b7a0f6f89eec3bb0c71a60a614204253"
    },
    {
      "sha": "c3c1e97699",
      "message": "test(node): reduce cluster size in Dns.test.ts to fix startup timeout flake (#7854)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7854",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c3c1e976990e8181a892c1895121050aa9a72add"
    },
    {
      "sha": "ca3de6cbf5",
      "message": "feat(java): infoWithPartialResults for the cluster client (#7754)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7754",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ca3de6cbf5e2e62cfa697f3e6afa03051325b7bc"
    },
    {
      "sha": "5021a0c88e",
      "message": "feat(ffi, go): InfoWithPartialResults for the cluster client (#7756)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7756",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5021a0c88eb2249c8e4d0a3c310a2b1a02c89399"
    },
    {
      "sha": "5ed3fdadb7",
      "message": "fix(core): keep ParseError kind in per-node partial results (#7897)",
      "date": "2026-11-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7897",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5ed3fdadb715f60a3fe70c6d49a37f0c2b44a80d"
    },
    {
      "sha": "fb0cae2d0a",
      "message": "feat(node): allowPartialResults option for cluster info() (#7753)",
      "date": "2026-11-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7753",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fb0cae2d0a50b96d68814b736c4512869731398d"
    },
    {
      "sha": "2bb23b5d0e",
      "message": "feat(core): opt-in per-node results for multi-node commands (#7751)",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7751",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2bb23b5d0e3a56a29303ea3eac932013dd0b8ca4"
    },
    {
      "sha": "ea0f1c980a",
      "message": "fix(core): send multi-node cluster requests while another request is pending (#7855)",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7855",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ea0f1c980a2fd88f4c73f3151412169c61b992fb"
    },
    {
      "sha": "0be4dcbf07",
      "message": "test(core): stop circuit breaker unit tests from timing out of the Open state (#7886)",
      "date": "2026-11-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7886",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0be4dcbf0710fe95840740ce0dcf6a59e2baf5d8"
    },
    {
      "sha": "aee90f3fc6",
      "message": "feat(core): per-node partial results in the redis-rs cluster fan-out (#7819)",
      "date": "2026-11-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7819",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aee90f3fc60cefcedbc2565c6cf05098403fb899"
    },
    {
      "sha": "bdc8aadf0c",
      "message": "fix(ffi): run address resolver callbacks on the blocked caller thread (#7818)",
      "date": "2026-11-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7818",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bdc8aadf0c850a19217f1954a504cd6e8ed3d21d"
    },
    {
      "sha": "2308b2e276",
      "message": "fix(core,python,go): trim the client availability zone and reject a whitespace-only one (#7788)",
      "date": "2026-11-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7788",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2308b2e2764a01d89631dfc5a81fb50f4c429a11"
    },
    {
      "sha": "b097678fed",
      "message": "test(python): run the scoped Unix socket test on trio (#7841)",
      "date": "2026-11-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7841",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b097678fed6985b6c445d451291ac1cb24141673"
    },
    {
      "sha": "cd7c5c98f2",
      "message": "fix: bump url to 2.5.9 in every lockfile (RUSTSEC-2026-0592) (#7838)",
      "date": "2026-11-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7838",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cd7c5c98f2a86158b259893133e60500e8965154"
    },
    {
      "sha": "9b6bd50dbc",
      "message": "fix(python): register the sync client's fork hook only after it connects (#7660)",
      "date": "2026-11-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7660",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9b6bd50dbcb4e8db792b398e8e5643dbfc57a1d6"
    },
    {
      "sha": "45fa0ac727",
      "message": "fix(core): deliver reconnect errors to cluster callers instead of dropping them (#7737)",
      "date": "2026-11-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7737",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/45fa0ac72781d1595b5eee6814c008e9ee3cf437"
    },
    {
      "sha": "dde6620eb3",
      "message": "fix(core): reject writes in read-only standalone pipelines, transactions and scopes (#7761)",
      "date": "2026-11-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7761",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dde6620eb34bcda9aa91854d676964f21301c88e"
    },
    {
      "sha": "c40178a7d4",
      "message": "fix(ffi): run a lazy sync client's first connect on the runtime worker (#7671)",
      "date": "2026-11-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7671",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c40178a7d4a1e66cb25013710e195aa545bd0256"
    },
    {
      "sha": "9e9cd2da8f",
      "message": "ci: run client CI when the shared Rust inputs they build change (#7661)",
      "date": "2026-11-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7661",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9e9cd2da8f16433e3931bdefcccab6c5f3c01ef8"
    },
    {
      "sha": "585c94446c",
      "message": "ci: run the nightly full matrix on macOS arm64 (#441)",
      "date": "2026-11-18",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/441",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/585c94446ce8aff728a813c2b42f224c22faa31d"
    },
    {
      "sha": "cbf90bd5ba",
      "message": "test(php): create and use a new client in a forked child (#431)",
      "date": "2026-11-18",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/431",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/cbf90bd5bae641c51fcc8705b01ac177173bc584"
    },
    {
      "sha": "00762b4b2a",
      "message": "test(go): run the pool and scope integration tests in CI (#7642)",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7642",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/00762b4b2a01ec3c92c289c73b1a8a2c78fa8d9f"
    },
    {
      "sha": "5b6325a687",
      "message": "test(python): raise async large-value batch test timeout to 30 s (#7695)",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7695",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5b6325a687219610c9956543d15cfe654c407938"
    },
    {
      "sha": "cf814b8da5",
      "message": "fix(ruby): allow fresh clients after fork (#420)",
      "date": "2026-11-16",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/420",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/cf814b8da5d42daef264b488635c71f90898bd74"
    },
    {
      "sha": "23dce0c8b7",
      "message": "fix: never echo ssl_params values in errors and accept PEM text (#428)",
      "date": "2026-11-16",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/428",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/23dce0c8b79c636c93ae8a6e2eacbdb95b5c50a5"
    },
    {
      "sha": "6d8c3979a5",
      "message": "ci: run Java, Node and Go CI when the shared Rust crates change (#7668)",
      "date": "2026-11-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7668",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6d8c3979a5a930e0e834ba7a08182084804b40df"
    },
    {
      "sha": "47a89ffac3",
      "message": "ci(go): give each integration test pass its own report and harden the TLS pass (#7640)",
      "date": "2026-11-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7640",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/47a89ffac3d30ab064c2c9685e571d6a5b779534"
    },
    {
      "sha": "15a485f7e7",
      "message": "fix(ffi): create clients on a runtime worker so the connect does not use the caller's stack (#7644)",
      "date": "2026-11-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7644",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/15a485f7e7ab483684c0b684e37a79b082094d34"
    },
    {
      "sha": "ffcd48d71a",
      "message": "ci(go): fix RC-version runs of the Go workflow (#7635)",
      "date": "2026-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7635",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ffcd48d71ae52c40648d45da205fe21b8fd739bc"
    },
    {
      "sha": "9a90a59610",
      "message": "fix(core): reinit the global timeout watchdog in forked children (#7569)",
      "date": "2026-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7569",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9a90a596106b65a32466b5f790c8f776153a86d1"
    },
    {
      "sha": "0c94d95d78",
      "message": "test: fix flaky memoryStats allocator-fragmentation assertion in all clients (#7619)",
      "date": "2026-11-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7619",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0c94d95d782071a2501c1e0550f9c188d0cd0940"
    },
    {
      "sha": "10f330b260",
      "message": "test(java): stabilize testAbandonMonitorDoesNotReclaimBlockingClient active-count race (#7214)",
      "date": "2026-11-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7214",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/10f330b260733fc22fe4c7a74b177fec82892ff7"
    },
    {
      "sha": "b208c2c4a6",
      "message": "test(python): raise sync large-value test timeouts to 30 s for macOS runners (#7577)",
      "date": "2026-11-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7577",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b208c2c4a6f973f7fa7478bb3b9df0010ea6ef1a"
    },
    {
      "sha": "8e21b2c3cd",
      "message": "ci: fix macOS and musl engine builds and reusable-workflow input plumbing (#7562)",
      "date": "2026-11-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7562",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8e21b2c3cd359ac36821200f119b080d4063041f"
    },
    {
      "sha": "f63dba5605",
      "message": "build(deps): remove pin-utils (RUSTSEC-2026-0441) (#7572)",
      "date": "2026-11-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7572",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f63dba5605d992263bd299de522cbad14727a6e0"
    },
    {
      "sha": "b93a39ca7a",
      "message": "ci(python): add test-filter dispatch input and fix HTML report upload paths (#7539)",
      "date": "2026-11-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7539",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b93a39ca7a3dbdad03c9f54a83e018ef8940ab3a"
    },
    {
      "sha": "0393387a79",
      "message": "fix(ffi): wait for the pool lock in glide_pool_metrics instead of reporting zeros (#7130)",
      "date": "2026-10-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7130",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0393387a798810d2dd5edb2f85c79fb66cf94e93"
    },
    {
      "sha": "20adba4b7b",
      "message": "Node: Allow opening an IsolatedScope on a (pool-borrowed) client via scopedConnection() (#6983)",
      "date": "2026-10-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6983",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/20adba4b7ba26b54908802e264b87651ca3b0121"
    },
    {
      "sha": "896acfc41e",
      "message": "fix(core): stop MONITOR and PubSub streams from dropping buffered handshake bytes (#6979)",
      "date": "2026-10-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6979",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/896acfc41eb79485d76bbf16c24ef22df7de485b"
    },
    {
      "sha": "59aabaf34f",
      "message": "fix(core, go): use uint32 for Go BackoffStrategy fields and harden reconnect RetryStrategy against out-of-range values (#6680)",
      "date": "2026-10-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6680",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/59aabaf34f789d00ca040746f3aecf922cc741b3"
    },
    {
      "sha": "610fcfec6a",
      "message": "fix(java): resolve flaky timeout in migrate_cluster_mode_basic test (#6746)",
      "date": "2026-10-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6746",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/610fcfec6a876c81a77e4b1003d318fa033c577c"
    },
    {
      "sha": "86e349014b",
      "message": "Fix flaky test: ClusterClientTests password reconnection with ACL user (#6056)",
      "date": "2026-10-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6056",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/86e349014bc8358b822f8b8fb703a509b3ae9af7"
    },
    {
      "sha": "428c136b9a",
      "message": "fix(java): clear jedis-compat-shared javadoc errors and deprecate substr (#7191)",
      "date": "2026-09-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7191",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/428c136b9ae71bcb9143c42e8392c18324cc42e3"
    },
    {
      "sha": "a5ae4b3647",
      "message": "test(python): fix test_sync_resubscribe_after_connection_kill TimeoutError in cluster mode (#6701)",
      "date": "2026-09-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6701",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a5ae4b3647e998f01fe9f8db37fefba31695ebbf"
    },
    {
      "sha": "ab65e37cb5",
      "message": "test(go): always run TLS integration tests in CI (#6748)",
      "date": "2026-09-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6748",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ab65e37cb5d861da52c101058fd81af35133eafe"
    },
    {
      "sha": "eff3ac46f7",
      "message": "ci: key the engine cache on the runner image and rebuild bad restores (#7158)",
      "date": "2026-09-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7158",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/eff3ac46f7be4ab6bec64579b6c198c11d7ddda0"
    },
    {
      "sha": "82ef99dffe",
      "message": "Java: Fix flaky pubsub_with_binary test and synchronize PubSubTests callback lists (#6481)",
      "date": "2026-09-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6481",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/82ef99dffe730ac0a050d5bef6aa446ff7ef06b0"
    },
    {
      "sha": "3243fbdbd3",
      "message": "build(deps): raise js-yaml and browserslist npm override floors (#7100)",
      "date": "2026-09-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7100",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3243fbdbd386b0348a6066839d30b9468a15ffe9"
    },
    {
      "sha": "da0db305dd",
      "message": "fix(java): decode scoped-connection responses larger than 16 KB (#6958)",
      "date": "2026-09-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6958",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/da0db305ddd8ff5c62ae339f3e5a8ef4eab708aa"
    },
    {
      "sha": "a939ef1ac5",
      "message": "fix(java): allow scopedConnection on pool-borrowed GlideClient (#6765)",
      "date": "2026-08-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6765",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a939ef1ac5d9fe5e8f40676163d87a57658b60f5"
    },
    {
      "sha": "45a1378c66",
      "message": "Fix rustup-init 'unknown proxy name: tmp' error in MUSL containers (#6863)",
      "date": "2026-08-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6863",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/45a1378c66759561ffc7a18dd008adf54d7700fb"
    },
    {
      "sha": "00f4f55170",
      "message": "fix(deps): bump lru to 0.18.2 to resolve RUSTSEC-2026-0253 (#6821)",
      "date": "2026-08-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6821",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/00f4f5517033536dfad82c00f438744f3edea3ec"
    },
    {
      "sha": "d00e3899b0",
      "message": "fix(deps): bump h2 to 0.4.16 in the remaining standalone workspaces (#6812)",
      "date": "2026-08-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6812",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d00e3899b0e856c2a492277beeecf1852bb0e3ac"
    },
    {
      "sha": "78f4a74f19",
      "message": "fix(core): allow the large reconnect Err variant to satisfy clippy (#6813)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6813",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/78f4a74f19e984367f1942a713bbb5db369f91c0"
    },
    {
      "sha": "df5d9076ba",
      "message": "fix(core): retry empty-receivers multi-node fan-out under topology churn (#6768)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6768",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/df5d9076bae40edbc20cdc7bfec1f84221a3acac"
    },
    {
      "sha": "f8dfc51a1d",
      "message": "fix(deps): bump h2 to 0.4.16 to resolve RUSTSEC-2026-0258 (#6784)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6784",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f8dfc51a1d954a36d5cd54936d9f37985b65af01"
    },
    {
      "sha": "9a268ea3e0",
      "message": "Node: Fix flaky save test timeout in CI (#6758)",
      "date": "2026-08-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6758",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9a268ea3e057073312698b7fbf0f9d6af20a35eb"
    },
    {
      "sha": "23d6f115a7",
      "message": "feat(python): expose PEM loader helpers from top-level glide packages (#6767)",
      "date": "2026-08-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6767",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/23d6f115a71044959897c99de453dd88a5c17f07"
    },
    {
      "sha": "de444cf33a",
      "message": "docs(Java, Python, Node, Go): add mTLS section to Configure TLS page (#271)",
      "date": "2026-08-13",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/271",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/de444cf33a144be946338affc7b36a2990d0c0d1"
    },
    {
      "sha": "5ef8320683",
      "message": "fix(deps): bump js-yaml and protobufjs to resolve open Dependabot alerts (#6760)",
      "date": "2026-08-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6760",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5ef83206833aaa8f2c0f5a40aa906cdc5dc6ff59"
    },
    {
      "sha": "15247fabf6",
      "message": "fix: bound mTLS cert reload interval and align Node field names across SDKs (#6678)",
      "date": "2026-08-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6678",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/15247fabf63f10a780db00db16a1688fc30b1191"
    },
    {
      "sha": "98f0d6cb4b",
      "message": "Python: Fix flaky test_subscription_sync_timestamp_metric_on_success (#6415)",
      "date": "2026-08-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6415",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/98f0d6cb4b7c1c8ac89212d44708b3d48b4f070d"
    },
    {
      "sha": "703590cd4a",
      "message": "Update TLS test Cluster creation setup in cluster_manager.py to fix timeouts. (#6700)",
      "date": "2026-08-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6700",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/703590cd4a2c4f86ea0f709c9aa425bd92957099"
    },
    {
      "sha": "c083c78d10",
      "message": "Python: fix trio hang on free-threaded builds by waking `_CompatFuture` waiters from the owning trio thread (#6685)",
      "date": "2026-08-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6685",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c083c78d10084d5d4116200f3e01d9d275161faf"
    },
    {
      "sha": "7d9d4ce1b7",
      "message": "[Java] Fix flaky test SharedCommandTests.copy - ensure SET completes before COPY (#6548)",
      "date": "2026-08-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6548",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7d9d4ce1b7ae9bcfb8f1f4ed80e07d26e234195e"
    },
    {
      "sha": "dae3488278",
      "message": "test(go): fix flaky TestScriptKill race condition (#6263)",
      "date": "2026-08-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6263",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dae34882786b183c3d33aa53a4f102c27a7d2b87"
    },
    {
      "sha": "4f74de20b0",
      "message": "feat(node): add mTLS client certificate/key support with automatic certificate reloading (#6383)",
      "date": "2026-07-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6383",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4f74de20b02acb14cd2e244006ea53637484271c"
    },
    {
      "sha": "c67e8f18a3",
      "message": "Python: stabilize flaky cluster tests and fix trio pub/sub BusyResourceError (auth, atomic batch, script finalizers, trio pub/sub) (#6605)",
      "date": "2026-07-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6605",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c67e8f18a3b26302b69f184ec95dc0bacd0d2fcf"
    },
    {
      "sha": "ba1ad81a4f",
      "message": "feat(python): add automatic mTLS client certificate/key reload (#6596)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6596",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ba1ad81a4fca9895f2174ce1d98f6951d6cd1579"
    },
    {
      "sha": "a0770b0fc5",
      "message": "Java: Fix Dockerfile for AL2023 compatibility (#6634)",
      "date": "2026-07-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6634",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a0770b0fc5be5cb249a655e6d1cfaa6480512c09"
    },
    {
      "sha": "6fb198b706",
      "message": "feat(go): add mTLS client certificate support with automatic reload (#6384)",
      "date": "2026-07-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6384",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6fb198b706cd6d2adf1350137e21a23e2951e48c"
    },
    {
      "sha": "6012b8581c",
      "message": "Python: Fix flaky test_update_connection_password TimeoutError (#6595)",
      "date": "2026-07-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6595",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6012b8581c1abcccc71384c8cf3033541a6461cf"
    },
    {
      "sha": "67790a317c",
      "message": "feat(core/java): mTLS configuration with client cert reload (#6386)",
      "date": "2026-07-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6386",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/67790a317c494a2f5d1a6ef6c9c2e6a25e6622fc"
    },
    {
      "sha": "6949a7b8e2",
      "message": "test(python): stabilize systemic FMT flakes from fire-and-forget CLIENT KILL (#6545)",
      "date": "2026-07-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6545",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6949a7b8e2c006c91d5afb7261c3e9c6ca53e651"
    },
    {
      "sha": "052899accd",
      "message": "fix(ffi): forward Disconnection push notifications past the malformed-frame guard (#6543)",
      "date": "2026-07-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6543",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/052899accdf3a8f55093590ad7a94e3e32f5d44b"
    },
    {
      "sha": "ded4868ee9",
      "message": "ci(python): run test-release when only one package is published manually (#6542)",
      "date": "2026-07-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6542",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ded4868ee96bdb52cd549ab55785b837f7ca41e4"
    },
    {
      "sha": "946d826b1f",
      "message": "fix(ffi): prevent pub/sub DoS from malformed server push frames (#6530)",
      "date": "2026-07-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6530",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/946d826b1ff1285e5d6481b7aa87f29dfc4f1404"
    },
    {
      "sha": "d12ab462c9",
      "message": "Remove the repository-level SECURITY.md in favor of the organization-level SECURITY.md (#6439)",
      "date": "2026-07-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6439",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d12ab462c99a68987c9a1d0cba049a064fc0228e"
    },
    {
      "sha": "c883d86ccd",
      "message": "Add organization-wide SECURITY.md default",
      "date": "2026-07-13",
      "repo": ".github",
      "pr_url": "https://github.com/valkey-io/.github/pull/3",
      "commit_url": "https://github.com/valkey-io/.github/commit/c883d86ccdc44f69663eea0ff52429b00d5cd0b1"
    },
    {
      "sha": "7c84faddfe",
      "message": "Fix flaky test: test_update_connection_password timeout in cluster mode (#6373)",
      "date": "2026-07-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6373",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7c84faddfe39113705ec459b0d6129e92b271f69"
    },
    {
      "sha": "30dffc44a8",
      "message": "Fix flaky test: test_sync_resubscribe_after_connection_kill TimeoutError in cluster mode (#6377)",
      "date": "2026-07-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6377",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/30dffc44a875f8ec499727b2e0ca80833ff7f0ec"
    },
    {
      "sha": "445b1c563a",
      "message": "fix(node): stabilize CLIENT LIST count in lazy connection test (#6482)",
      "date": "2026-07-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6482",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/445b1c563a275ba0348632a4af76f7c5e0f510c5"
    },
    {
      "sha": "cdacd2aa61",
      "message": "ci(python): publish to PyPI via Trusted Publishing with PEP 740 attestations (#6478)",
      "date": "2026-07-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6478",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cdacd2aa618c5917e2ec3e79835f78b324452230"
    },
    {
      "sha": "4238616930",
      "message": "style(node): reconcile union-type formatting with pinned Prettier (#6487)",
      "date": "2026-07-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6487",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/42386169304f10e23c736ac03f28014f37f18f64"
    },
    {
      "sha": "31caeef48b",
      "message": "fix(core): enforce RESP3 recursion-depth guard for all aggregate types (#6477)",
      "date": "2026-07-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6477",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/31caeef48b0d217524855b2845fc6bdfe42c6660"
    },
    {
      "sha": "1eb85d4e0a",
      "message": "build(deps): bump opentelemetry stack to 0.32 to fix W3C Baggage unbounded allocation advisory (#6366)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6366",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1eb85d4e0abcee2d4b20b91e95e470db8989d77e"
    },
    {
      "sha": "d67764cda5",
      "message": "Update crossbeam-epoch to fix RUSTSEC-2026-0204 vulnerability (#6435)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6435",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d67764cda5c72612ebb915b6e6b2b7b99ec3dfb7"
    },
    {
      "sha": "fdd752fa0c",
      "message": "ci(dependabot): cover all cargo build roots so shared-dep bumps fan out automatically (#6376)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6376",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fdd752fa0c1549ff75efa883e0cd350777a283d4"
    },
    {
      "sha": "e094fe54ac",
      "message": "Fix Node 26.x container tests: install libatomic on Amazon Linux (#6393)",
      "date": "2026-07-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6393",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e094fe54ac2f9f983e27f8b9f14a876ada673b0f"
    },
    {
      "sha": "8044b23e26",
      "message": "Fix flaky test: test_lazy_connection_establishes_on_first_command (#6221)",
      "date": "2026-07-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6221",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8044b23e265d87b62fa4e75cb6bb4db263da8710"
    },
    {
      "sha": "6be2801727",
      "message": "test(java): fix flaky memoryStats_multi_node_route assertion (#6355)",
      "date": "2026-07-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6355",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6be2801727bf5c66ca11b9c977c0c94c216b3dca"
    },
    {
      "sha": "dd473cead1",
      "message": "Fix clientSideCache_set_and_get flaky test by polling for cache hit (#6306)",
      "date": "2026-07-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6306",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dd473cead1d0da316d2ea3718cc0f5df02c9128d"
    },
    {
      "sha": "acd067567d",
      "message": "fix(python): correct set return type hint to Optional[Union[TOK, bytes]] (#6351)",
      "date": "2026-07-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6351",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/acd067567d86a7a18ffbaf62b88a8b63446eb4fc"
    },
    {
      "sha": "a537e3e413",
      "message": "test(java): make BatchTests client setup resilient to slow CI connects (#6395)",
      "date": "2026-07-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6395",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a537e3e41307a9cac98866888b4b08b61dabec86"
    },
    {
      "sha": "d41c989d4b",
      "message": "docs: Add Pending 2.6 changelog section (#6398)",
      "date": "2026-07-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6398",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d41c989d4b9257e09cc2d169d55ad6ca799d225e"
    },
    {
      "sha": "d7e56f7be5",
      "message": "test(core): deflake monitor start-and-receive-line test (#6163)",
      "date": "2026-06-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6163",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d7e56f7be5a172a9a7511395db1bf71c2d130177"
    },
    {
      "sha": "8815277106",
      "message": "build(deps): update anyhow to 1.0.103 to fix RUSTSEC-2026-0190 (#6364)",
      "date": "2026-06-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6364",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/881527710637b236120968f14acb5195c72ada2c"
    },
    {
      "sha": "6eb7464c21",
      "message": "test(core): deflake subscription-survives-failover test (#5999)",
      "date": "2026-06-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5999",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6eb7464c2186b01bd33b803f395429df1f20a474"
    },
    {
      "sha": "36c24cfb47",
      "message": "test(node): fix flaky ClientSideCache beforeAll timeout (#6116)",
      "date": "2026-06-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6116",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/36c24cfb47cc0c33546800c09ab284c0554f3fa4"
    },
    {
      "sha": "204dc7d161",
      "message": "test(python): deterministic channel names in sync pubsub test (#6205)",
      "date": "2026-06-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6205",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/204dc7d161c423ff537bc975cf53427fe79cf70d"
    },
    {
      "sha": "9a63972b9c",
      "message": "Fix flaky test_pipeline_all_primary_routing timeout (#6339)",
      "date": "2026-06-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6339",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9a63972b9c6d523b73be280919bb7aadf565f489"
    },
    {
      "sha": "d35b639441",
      "message": "[CI] Add retry logic to cargo-zigbuild install (#6313)",
      "date": "2026-06-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6313",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d35b6394413cc782e3daeb39a38581d17cca94dc"
    },
    {
      "sha": "6707667814",
      "message": "test(ffi): add native-memory leak regression tests for OpenTelemetry spans (#6227)",
      "date": "2026-06-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6227",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/67076678143537704bc0b22bb4e6d53e783bb1f1"
    },
    {
      "sha": "7a3482cceb",
      "message": "fix(node): use only primary address in Static mode write test (#5997)",
      "date": "2026-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5997",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7a3482cceb3a9c947a8395aab6064b6acd5312a2"
    },
    {
      "sha": "4996a81b33",
      "message": "Fix scriptKill_unkillable flaky test (#6055)",
      "date": "2026-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6055",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4996a81b334f3b05ebedaaafefed818ff9afd15c"
    },
    {
      "sha": "0344e6ddc1",
      "message": "Fix flaky test_sync_pubsub_combined_exact_and_pattern_one_client (#6089)",
      "date": "2026-06-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6089",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0344e6ddc1cd8d5fc0fdd645fa47eb9a5452d2e6"
    },
    {
      "sha": "c0984ef12d",
      "message": "deps(node): fix transitive dev-only advisories in node/ and examples/node/ (js-yaml, markdown-it, @babel/core, minimatch) (#6277)",
      "date": "2026-06-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6277",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c0984ef12da20e86f1849157d32620e6c776d631"
    },
    {
      "sha": "3d4ee6f70f",
      "message": "deps(node): bump protobufjs to ^7.6.3 (CVE-2026-48712, CVE-2026-54269) (#6274)",
      "date": "2026-06-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6274",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3d4ee6f70f914eb2005cb8dc7d16d75ea5538207"
    },
    {
      "sha": "307ad2447d",
      "message": "[Go] Fix flaky TestScriptKillWithRoute race condition (#6194)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6194",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/307ad2447dd93fa453e27a2156b7b70c4a11b5d4"
    },
    {
      "sha": "5308dc9bdf",
      "message": "[Node] Fix flaky CompressionMaxSize.test.ts beforeAll timeout (#6197)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6197",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5308dc9bdf9d453bdd69c3c2a613bf7391e0ea62"
    },
    {
      "sha": "3c51249c08",
      "message": "Node: Fix flaky migrate and move tests connection timeout (#6043)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6043",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3c51249c08cebe1083ba6b951441fd79545ab042"
    },
    {
      "sha": "3641a9b582",
      "message": "[Java] Remove inaccurate JVM-heap OpenTelemetry memory-leak tests (#6119)",
      "date": "2026-06-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6119",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3641a9b582b0148364d2e523778f553d79adabd1"
    },
    {
      "sha": "16d5d89374",
      "message": "Update CD workflows to be consistent across all clients, add pre-publish smoke tests, and better AWS_ACTION gates (#6062)",
      "date": "2026-06-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6062",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/16d5d8937492dbbcd3829f496bb9734e495a6eae"
    },
    {
      "sha": "16be93b127",
      "message": "Fix PubSub test timeouts on Windows CI (#6085, #6088) (#6090)",
      "date": "2026-06-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6090",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/16be93b12796e50e2207f26a5995325ab89c351d"
    },
    {
      "sha": "90dd658654",
      "message": "Java: Skip AZ affinity tests on Windows due to zero replicas (#6128)",
      "date": "2026-06-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6128",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/90dd658654971fadce0f3c2c1f111990c7cd9a3e"
    },
    {
      "sha": "bfd31dac2c",
      "message": "[Python] Fix flaky test: test_sync_pubsub_sharded_large_size_message_callback (#6027)",
      "date": "2026-06-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6027",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bfd31dac2c1ece212088a98ed3b56dfad653627c"
    },
    {
      "sha": "53bde5f846",
      "message": "Update/review prs.md comment resolving policy (#6061)",
      "date": "2026-06-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6061",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/53bde5f846c7c6ceba04726ced3e371e6bdd13e2"
    },
    {
      "sha": "235459c72b",
      "message": "[Go] Fix/flaky TestPubSubPatternCoexistence and TestPubSubExactCoexistence (#6009)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6009",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/235459c72b93ba29e2ba906ca90dc32be8976743"
    },
    {
      "sha": "e8f4c1c54b",
      "message": "[Python] Fix flaky test: test_tls_with_self_signed_certificate_succeeds (#6024)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6024",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e8f4c1c54b301e25058ff09d6eff47efeec28a71"
    },
    {
      "sha": "3fc2ba876f",
      "message": "[Python] Fix flaky test: test_sync_standalone_scan_with_count timeout (#6026)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6026",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3fc2ba876f6ad848f46a1adf360ccb9ab1113467"
    },
    {
      "sha": "5271e8cab2",
      "message": "[Core] Fix flaky test test_pipeline_can_reconnect (#6028)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6028",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5271e8cab2999dd9fec6491dc23020cae5ab7752"
    },
    {
      "sha": "db44232087",
      "message": "[Go] Fix flaky TestZScan by removing invalid no-duplicates assertion (#6030)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6030",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/db4423208757b188c82a7c8893336aca43ce3809"
    },
    {
      "sha": "5233c40c4b",
      "message": "Python: Include _fast_response extension in glide-sync wheel (#6015)",
      "date": "2026-05-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6015",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5233c40c4bf14407d78bc66649ee13f2a1ead048"
    },
    {
      "sha": "343145f0b6",
      "message": "Python: Fix sync client FFI signature mismatch for address resolver (#6013)",
      "date": "2026-05-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6013",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/343145f0b69332135df9a81cec6fd44f7fe08ff4"
    },
    {
      "sha": "efccf41d18",
      "message": "Fix Java scriptKill flaky tests by replacing Thread.sleep with polling (#5951)",
      "date": "2026-05-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5951",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/efccf41d186726470081f618429712b3d5bc506c"
    },
    {
      "sha": "1474524d3b",
      "message": "Fix flaky scan_with_options and scan_binary_with_options tests (#5902)",
      "date": "2026-05-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5902",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1474524d3b623ba55efdf673b731955dfd8f01a6"
    },
    {
      "sha": "b6051e4cc3",
      "message": "Fix flaky OpenTelemetryTests memory leak tests (#5896)",
      "date": "2026-05-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5896",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b6051e4cc34b788e46391be2e260bced4e706ace"
    },
    {
      "sha": "79ccfa208f",
      "message": "Go: Fix flaky TestScriptKillWithRoute race condition (#5950)",
      "date": "2026-05-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5950",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/79ccfa208fd98d6da2786272feec7902c58b1cb7"
    },
    {
      "sha": "b6b2cd69ce",
      "message": "Enable PeriodicCheck parameter for Go Client in AdvancedClusterClient Configuration (#5839)",
      "date": "2026-04-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5839",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b6b2cd69ce0b487381dd9b9c23b14a1b72e91c46"
    },
    {
      "sha": "60c08c35cb",
      "message": "Fix error log credentials potentially leaking sensitive information (#5822)",
      "date": "2026-04-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5822",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/60c08c35cb02ba8ce36968d550e05c4c3b9538bf"
    },
    {
      "sha": "d6f1f82693",
      "message": "Update ORT workflow to use `peter-evans/create-pull-request` (#327)",
      "date": "2026-04-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/327",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d6f1f8269368bc54cfc9ac5db2c4b3b7da494f3b"
    },
    {
      "sha": "412039d18d",
      "message": "Cherry pick/java cd deployment fixes to main (#5787)",
      "date": "2026-04-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5787",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/412039d18d86e59c226991bf35276743569e2c90"
    },
    {
      "sha": "0a52881ae1",
      "message": "Allow ORT updates commits from github-actions[bot] to be signed (#5744)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5744",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0a52881ae140996e1c92513e1902c98644f7cc1e"
    },
    {
      "sha": "df5345bf54",
      "message": "Disable CICD due to flakiness (#309)",
      "date": "2026-04-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/309",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/df5345bf545855a668414ccfccaa94ea43ff5913"
    },
    {
      "sha": "f838e3af09",
      "message": "Update CHANGELOG.md after release of 2.3 (#5636)",
      "date": "2026-03-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5636",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f838e3af093985bcca759f126e6729bb23e6efc3"
    },
    {
      "sha": "8014a8657d",
      "message": "Fix/go/python cicd test-container tests (#5560)",
      "date": "2026-03-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5560",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8014a8657da86cb0fbd8957e96ce941ad5e1ee83"
    },
    {
      "sha": "5fd6da717a",
      "message": "Python: Recycle callback indices for cancelled futures and use monotonic counter to prevent index collisions that permanently closed the client (#5517)",
      "date": "2026-03-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5517",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5fd6da717aff8e23c92164e34960715e7619678a"
    },
    {
      "sha": "5b331f8cde",
      "message": "Revert/napi upgrade and node support drop (#5496)",
      "date": "2026-03-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5496",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5b331f8cde6012129979cc750395b596fcb10d5d"
    },
    {
      "sha": "2e759e7350",
      "message": "Fix/fcall_readonly_function flaky test by using WAIT command to ensure function replication to replicas before asserting for errors (#5417)",
      "date": "2026-03-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5417",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2e759e735013665c6b8ed7d1b06ee98eada7185d"
    },
    {
      "sha": "ed1d12bddf",
      "message": "Fix/Replace sleep with retry-polling loop in TestScriptKillWithRoute to fix race condition (#5423)",
      "date": "2026-02-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5423",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ed1d12bddf5b9c64d81a8dfd946a9a7e2e5d1ea3"
    },
    {
      "sha": "722e2a4319",
      "message": "Updated CONTRIBUTING.md to be more detailed, explicit, and to include our recent label automation changes (#5412)",
      "date": "2026-02-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5412",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/722e2a4319b99b1be72aa755f4b36e4b2956b82c"
    },
    {
      "sha": "dd4e413f21",
      "message": "fix/scriptKill_unkillable flaky test by adding connection timeout, finally-block cleanup, and post-test health check (#5418)",
      "date": "2026-02-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5418",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dd4e413f21b660154b9b11fdfbc5297c2023d920"
    },
    {
      "sha": "1d1d901703",
      "message": "Update bug report issue template to include engine environment (#5403)",
      "date": "2026-02-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5403",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1d1d901703be487fabc0bb2db2f1c28500d83e8d"
    },
    {
      "sha": "f20ce2c420",
      "message": "Fix the auto-labeling behavior for Github workflows (#5360)",
      "date": "2026-02-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5360",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f20ce2c4206f8e23fe13efad4e0ebda57d8496d2"
    },
    {
      "sha": "9f2b482410",
      "message": "Fix/xpendingAndXclaim tests for Java binary and Go (#5344)",
      "date": "2026-02-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5344",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9f2b4824109b906134293f0f0a045af34499a8bf"
    },
    {
      "sha": "2c4b22bd81",
      "message": "Refactor complexity and remove timeout for scriptkill_unkillable test (#5338)",
      "date": "2026-02-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5338",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2c4b22bd81fbab64a0dc21a3005b6653ffd8cf26"
    },
    {
      "sha": "89fcf4e2af",
      "message": "Increase retry iterations to more reliably catch the correct exception (#5335)",
      "date": "2026-02-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5335",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/89fcf4e2af23251eadb71bfe9c34293bfe0f82ab"
    },
    {
      "sha": "a952ba1f6b",
      "message": "[Java] Updated fcall readonly binary function to be similar to fcall readonly function (#5302)",
      "date": "2026-02-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5302",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a952ba1f6bdf454338187ef4445f63bdf079acb5"
    },
    {
      "sha": "00f5d6de24",
      "message": "Update default connectionTImeout for Java test client from 2000ms to 10000ms (#5309)",
      "date": "2026-02-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5309",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/00f5d6de24a3dc7c12878cbd6f3ee6fa9e61f906"
    },
    {
      "sha": "9d0b87e9cd",
      "message": "Drop support for Node.js 16.x and 18.x. Minimum supported version is now Node.js 20.x. (#5292)",
      "date": "2026-02-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5292",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9d0b87e9cd3ba9db626c1ab3d0f68486fa0704e0"
    },
    {
      "sha": "5acdde857e",
      "message": "Reduce upper inflight limit for Python from 500 to 250 and increase blocking time (#5278)",
      "date": "2026-01-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5278",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5acdde857e0503ea469d7fb85f52866662307266"
    },
    {
      "sha": "784dc69292",
      "message": "Reduce upper inflight limit for Python from 1500 to 500 (#5266)",
      "date": "2026-01-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5266",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/784dc6929297faec44d36c637b300e31736a74eb"
    },
    {
      "sha": "5ba8475ef4",
      "message": "Fix fcall_readonly_function flaky test by removing unreliable wait assertion and adding in retry loop (#5246)",
      "date": "2026-01-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5246",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5ba8475ef4d46223e9cf10451bc2fdacb7c96814"
    },
    {
      "sha": "6ec5e8baf9",
      "message": "Pin usage of CodeQL 2.23.9 to prevent Rust analyzer hanging (#5268)",
      "date": "2026-01-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5268",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6ec5e8baf95313f755a7d8e2cf552411ebc72478"
    },
    {
      "sha": "bf68b3db56",
      "message": "Add missing CHANGELOG for java internal statistics support (#5251)",
      "date": "2026-01-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5251",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bf68b3db564867ffd60c613900890cb74f1a57be"
    },
    {
      "sha": "fd626a8268",
      "message": "Fix scriptKill_unkillable test with waitForNotBusy to prevent connection refused error (#5237)",
      "date": "2026-01-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5237",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fd626a8268ed0d38d249931ea0a3b4ce41fa100b"
    },
    {
      "sha": "38feeb39ee",
      "message": "Fix the default connection timeout for test usage to be 10000ms (#5236)",
      "date": "2026-01-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5236",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/38feeb39ee96ef11a0d4840ff9a5f9d4460ea07f"
    },
    {
      "sha": "2ad5a59d59",
      "message": "Fix: Remove DEFAULT_CLIENT_CREATION_TIMEOUT and honor user-provided connection timeout by centralizing timeout logic in ConnectionRequest (#5198)",
      "date": "2026-01-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5198",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2ad5a59d59a4f6a9831b6d211e3c16ed17cf28e6"
    },
    {
      "sha": "a5085fc0e7",
      "message": "Re-enable tests that were skipped due to issue #2277 (#5208)",
      "date": "2026-01-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5208",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a5085fc0e76e3afcb19a66de451d3f7348fde994"
    },
    {
      "sha": "77100adfa4",
      "message": "[Node] Fix to handle non-string types in toBuffersArray (#5166)",
      "date": "2026-01-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5166",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/77100adfa40698a83aa31525dcca7f753ef0ca3f"
    },
    {
      "sha": "af0345d453",
      "message": "Cherry pick 5049 5074 5150 from release-2.2 (#5173)",
      "date": "2026-01-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5173",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/af0345d45302bedc43534fe0430632c058f42010"
    },
    {
      "sha": "877bdee683",
      "message": "Cherry pick 5028 5029 5031 from release-2.2 into main (#5168)",
      "date": "2026-01-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5168",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/877bdee6830b5fb8581361256bc45d9a04b7e597"
    },
    {
      "sha": "c78aae46bd",
      "message": "Update ORT to 59.0.0 to fix Synopsys repo 403 error (#5170)",
      "date": "2026-01-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5170",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c78aae46bddda1bb7d021e0fd303d5dcb8cf874c"
    },
    {
      "sha": "090a9ee818",
      "message": "Fix exclusion name comparison for python (#5164)",
      "date": "2026-01-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5164",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/090a9ee818467ccb0a54df22ad8acb3b06abf81a"
    },
    {
      "sha": "85bcf15719",
      "message": "Fix duplicate artifact name error during FMT report upload (#5161)",
      "date": "2026-01-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5161",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/85bcf15719cf044beb8e90bfb571efeb6b49142c"
    },
    {
      "sha": "9cfcd3edf5",
      "message": "Fix flaky TLS test timeouts by increasing cluster creation timeout and improving cleanup (#5159)",
      "date": "2026-01-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5159",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9cfcd3edf55b5ee2a46a551ead4773be6cbc3a56"
    },
    {
      "sha": "b576f80b12",
      "message": "Fix/node zscan assertion logic (#5144)",
      "date": "2026-01-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5144",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b576f80b12984f22402857dc0155703dbf21bbee"
    },
    {
      "sha": "0031ed0392",
      "message": "Add RUSTSEC-2025-0141 to ignore list in deny.toml (#5137)",
      "date": "2026-01-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5137",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0031ed039272a6ae31cbfc15b000acce7b9aa6c3"
    },
    {
      "sha": "0b9163bbaf",
      "message": "[Python] Enforce connection_timeout for initial standalone connection failures (#5082)",
      "date": "2026-01-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5082",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0b9163bbafc60c4300520e968bc50d97655295e8"
    },
    {
      "sha": "a46313f05a",
      "message": "Fix the skip for unsupported HGETDEL test (#5062)",
      "date": "2025-12-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5062",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a46313f05a7580533737723926ea39c430379d64"
    },
    {
      "sha": "a24c9a64d5",
      "message": "Cherry-pick from 2.2: Node: Fix build time type error #5052 (#5058)",
      "date": "2025-12-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5058",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a24c9a64d574fd0f38903df0d745a12b5608ba7f"
    },
    {
      "sha": "19aa5ba9b9",
      "message": "Fix java applications from hanging after logic completion (#4984)",
      "date": "2025-11-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4984",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/19aa5ba9b9cc5250beb520a373472c54c25b979a"
    },
    {
      "sha": "356848543a",
      "message": "connection timeout value fix for clients (#4966)",
      "date": "2025-11-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4966",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/356848543af8dae85994f1b6b95ff66bdf89c64c"
    },
    {
      "sha": "2935e69a70",
      "message": "Implement TLS support for Java client (#4905)",
      "date": "2025-11-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4905",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2935e69a702b401b4e813144473a6a47c636fb3a"
    },
    {
      "sha": "698324aae7",
      "message": "Implement TLS support for Node client (#4911)",
      "date": "2025-10-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4911",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/698324aae7aeac0100e28f8fb6e8245a539df7ff"
    },
    {
      "sha": "81079af701",
      "message": "Add documentation to how to use Lua scripts with Glide (#4811)",
      "date": "2025-10-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4811",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/81079af701e6d1d24028d4414736709fc342acd1"
    },
    {
      "sha": "24c47d1f36",
      "message": "Add explicit rustfmt and clippy components to install-rust-and-protoc action (#4817)",
      "date": "2025-09-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4817",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/24c47d1f3650e772a872f22d4a9cc168a4a07754"
    }
  ],
  "review_list": [
    {
      "sha": "bc5c11bc13",
      "message": "fix(go): add Unwrap to BatchError (#8575)",
      "date": "2027-01-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8575",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bc5c11bc13687310f6d9468d583c283598d8bd79"
    },
    {
      "sha": "077a0cf62f",
      "message": "fix(core): bound the reconnect PING probe by the connection timeout (#8500)",
      "date": "2027-01-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8500",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/077a0cf62f64cac61c794e927068a81689b9df97"
    },
    {
      "sha": "371494ae68",
      "message": "fix(python): reject custom address resolvers in client pools (#8510)",
      "date": "2026-12-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8510",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/371494ae68fcc1359df00c0c75cc60a7e71856ff"
    },
    {
      "sha": "4e86622531",
      "message": "fix(go): prevent GeoSearch from panicking with empty info options (#8507)",
      "date": "2026-12-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8507",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4e86622531a64e87bf462d61d047d577ecd6f3d5"
    },
    {
      "sha": "07bbcef57e",
      "message": "refactor(search): clean up the Valkey Search command implementation (#762)",
      "date": "2026-12-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/762",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/07bbcef57e09696cd9e6e89d0d973bdd8aba90d8"
    },
    {
      "sha": "f734be7fa2",
      "message": "fix(cluster): route by the slot of the whole key (#612)",
      "date": "2026-12-31",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/612",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/f734be7fa296dc6c8634f929797f8092684c3a25"
    },
    {
      "sha": "7cce096db3",
      "message": "build(deps): bump the patch-updates group across 8 directories with 13 updates (#8601)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8601",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7cce096db3388b480dc9d6a6d314ed368a5aee2d"
    },
    {
      "sha": "e9df19a86d",
      "message": "fix(core): return a TypeError for invalid UTF-8 in LOLWUT bulk replies (#8509)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8509",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e9df19a86d1f9d8de8958db998f197630a539a86"
    },
    {
      "sha": "0d743eb747",
      "message": "build(deps): bump rand from 0.8.8 to 0.10.3 in /benchmarks/rust (#7228)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7228",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0d743eb747e1f92e2cdc783801adca9124a0e0b6"
    },
    {
      "sha": "92726b6038",
      "message": "build(deps): bump tokio-retry2 from 0.6.2 to 0.9.1 in /glide-core (#7220)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7220",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/92726b603828bb98c4ad1b0955587bb03f183ed3"
    },
    {
      "sha": "ba9e2f6637",
      "message": "build(deps): bump lru from 0.18.4 to 0.19.3 in /glide-core/redis-rs (#7480)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7480",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ba9e2f66378d2d98762e80d4eda14ecd796a46ba"
    },
    {
      "sha": "a11b631e2a",
      "message": "build(deps): bump the minor-updates group across 1 directory with 8 updates (#7327)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7327",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a11b631e2aece9d9c1c95f5cccd6444bbdbc9115"
    },
    {
      "sha": "f60d20fe8c",
      "message": "build(deps): bump rand from 0.8.6 to 0.10.3 in /glide-logger (#7229)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7229",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f60d20fe8c0924bbf9ea2a26305a5a2b0c8f4dfb"
    },
    {
      "sha": "368f9f9e6f",
      "message": "build(deps): bump tracing from 0.1.44 to 0.1.45 in /node/rust-client in the patch-updates group across 1 directory (#8521)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8521",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/368f9f9e6f439069c9aeaca40cc0d84b0f2704c6"
    },
    {
      "sha": "ef89071e5a",
      "message": "build(deps): bump aws-actions/configure-aws-credentials from 4.3.1 to 6.3.3 (#8475)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8475",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ef89071e5a532e983cb4dcc2477bb2a9d49647f7"
    },
    {
      "sha": "bcc400832b",
      "message": "build(deps-dev): bump es-toolkit from 1.47.0 to 1.54.0 in /node/rust-client in the npm_and_yarn group across 1 directory (#8409)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8409",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bcc400832bb5f8ed1f2f712adcf5ac3bdcc08009"
    },
    {
      "sha": "b50651fd4b",
      "message": "build(deps-dev): bump @napi-rs/cli from 3.11.1 to 3.12.0 in /node in the minor-updates group across 1 directory (#8256)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8256",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b50651fd4be503daff22e4b6b120ac45d84b9df4"
    },
    {
      "sha": "8006b20968",
      "message": "build(deps-dev): bump the patch-updates group across 1 directory with 2 updates (#8387)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8387",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8006b2096879023c56630908f8c97d9d567847fe"
    },
    {
      "sha": "1ccd864d65",
      "message": "build(deps-dev): bump @types/node from 26.6.11 to 26.6.12 in /node/pm-and-types-tests/depend-on-glide-dependent in the patch-updates group across 1 directory (#8389)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8389",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1ccd864d65899479935be79563b0ac52872a01b4"
    },
    {
      "sha": "8030593ec3",
      "message": "build(deps): bump the minor-updates group across 1 directory with 3 updates (#8522)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8522",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8030593ec34cd6c9dee2671ac0809304e3c6395f"
    },
    {
      "sha": "fcbdd0073d",
      "message": "build(deps): bump the minor-updates group across 3 directories with 2 updates (#8523)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8523",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fcbdd0073d386a1501295793e57b67bed54da7fd"
    },
    {
      "sha": "79035927d6",
      "message": "build(deps): bump tracing-subscriber from 0.3.23 to 0.3.24 in /java in the patch-updates group across 1 directory (#8520)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8520",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/79035927d6dcdc1ff629196c0a959fbe25c01bf8"
    },
    {
      "sha": "e3c0c517b5",
      "message": "build(deps): bump Swatinem/rust-cache from e18b497796c12c097a38f9edb9d0641fb99eee32 to 770a4141d216c808f6a0edd5ce7e70f2a7731e2f (#8476)",
      "date": "2026-12-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8476",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e3c0c517b53a0d9cb44ee01638fc32932c90251c"
    },
    {
      "sha": "b791148955",
      "message": "feat(config): default `refreshTopologyFromInitialNodes` to `true` (#779)",
      "date": "2026-12-30",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/779",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/b79114895536a6f38f36117ba23929243b43516c"
    },
    {
      "sha": "6f9ea4f305",
      "message": "fix(packaging): report the release version in the Valkey.Glide assembly (#757)",
      "date": "2026-12-30",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/757",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/6f9ea4f3052e85de9b8281b404a9184910b60623"
    },
    {
      "sha": "0d7b073d4c",
      "message": "fix(go): return a nil row for each missing GeoPos member (#8508)",
      "date": "2026-12-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8508",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0d7b073d4c0cc5875d94484f9be55baa69f60080"
    },
    {
      "sha": "dbc129e71d",
      "message": "test(core): remove the fixed 300 ms sleep from IAM server setup (#8506)",
      "date": "2026-12-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8506",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dbc129e71d861f91181a4ed8acc60a712a5a9d29"
    },
    {
      "sha": "bdab930ec4",
      "message": "build: move CS1573 suppression to `.editorconfig` and document XML doc rules (#761)",
      "date": "2026-12-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/761",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/bdab930ec455493b6104aedccad06f0b9e5f43c3"
    },
    {
      "sha": "8ba58dde55",
      "message": "build(deps): bump the patch-updates group with 4 updates (#772)",
      "date": "2026-12-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/772",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8ba58dde55082989fddf5418e0c8db9fef478f33"
    },
    {
      "sha": "58ed2d86f9",
      "message": "Bump the patch-updates group with 1 update (#773)",
      "date": "2026-12-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/773",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/58ed2d86f90b7f08e858bf24cae5ac8040793ba0"
    },
    {
      "sha": "273249e3a4",
      "message": "build(deps): bump tokio from 1.54.2 to 1.55.0 in /rust in the minor-updates group (#775)",
      "date": "2026-12-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/775",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/273249e3a4f12c69181dcd5a49dab7d70ad95732"
    },
    {
      "sha": "43e053fcc2",
      "message": "build(deps): bump valkey-glide from `16a6c4b` to `2db4323` (#774)",
      "date": "2026-12-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/774",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/43e053fcc2d66e8427e1798fac8538060612b085"
    },
    {
      "sha": "88dcd0ff26",
      "message": "fix(core): fail standalone client creation at once when the server's TLS certificate fails verification (#8350)",
      "date": "2026-12-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8350",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/88dcd0ff2655c3ac3c76e3ae81558f16f2407580"
    },
    {
      "sha": "135439f84c",
      "message": "feat(rust,python): typed FalkorDB graph queries (R1a bindings) (#8381)",
      "date": "2026-12-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8381",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/135439f84c89319776bfe5aba3a3fc126a5272c5"
    },
    {
      "sha": "a4451ada27",
      "message": "style(core): fix rustfmt and clippy drift for Rust 1.101 (#8460)",
      "date": "2026-12-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8460",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a4451ada2757d5a9021c8bef2deeb0b8876af0c1"
    },
    {
      "sha": "6501a8433d",
      "message": "feat(java): add an opt-in fastPath for client-side cache GET hits (#8116)",
      "date": "2026-12-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8116",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6501a8433d142ebac65c6b784a70b42b44a42457"
    },
    {
      "sha": "a2490c5708",
      "message": "fix(client): expose `WatchAsync`, `UnwatchAsync`, and `SelectAsync` on client and database interfaces (#746)",
      "date": "2026-12-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/746",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/a2490c5708a20a46fffc8f7cf2dc94feecb98ac3"
    },
    {
      "sha": "91c1dc5a6f",
      "message": "feat(rust): expose recovery_requests_queue_size for cluster clients (#8331)",
      "date": "2026-12-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8331",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/91c1dc5a6f8da4178fd77304447df2fe5a8aa67d"
    },
    {
      "sha": "dbfa7e480e",
      "message": "fix(core): count a closed cluster client's connections out of total_connections once (#8338)",
      "date": "2026-12-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8338",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dbfa7e480e99c47e54c37bf387c83cbbab52eb52"
    },
    {
      "sha": "af38576f60",
      "message": "docs(node): pub/sub decoder and non-UTF-8 messages (#442)",
      "date": "2026-12-23",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/442",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/af38576f60dbb936a6369cc42d0549a2fe22ef6d"
    },
    {
      "sha": "1f86a1a652",
      "message": "ci(engine): check the binary cache before cloning Valkey (#8186)",
      "date": "2026-12-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8186",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1f86a1a652f7a7d29290813fed5d8374e8827160"
    },
    {
      "sha": "79489ecd1c",
      "message": "ci(java): install protoc once per Java CI job (#8184)",
      "date": "2026-12-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8184",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/79489ecd1ccead2d4ef3c0e0d1663e2a1c9cb853"
    },
    {
      "sha": "4d4a54d379",
      "message": "fix(core): route HSCAN, SSCAN, ZSCAN and standalone SCAN to the primary (#8140)",
      "date": "2026-12-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8140",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4d4a54d37982bd3e5ed7af8ffea9797d043e9b7b"
    },
    {
      "sha": "807cfdd4b3",
      "message": "build(deps): bump rstest from 0.27.0 to 0.29.1 in /glide-core (#7477)",
      "date": "2026-12-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7477",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/807cfdd4b3c92e5d0c39522565c86a9bf9e97bf0"
    },
    {
      "sha": "14e358a76d",
      "message": "Bump Microsoft.NET.Test.Sdk and 2 others (#752)",
      "date": "2026-12-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/752",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/14e358a76dfd6a921707220776d992d76c7c97db"
    },
    {
      "sha": "b0d59d7dd6",
      "message": "build(deps): bump the patch-updates group with 2 updates (#749)",
      "date": "2026-12-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/749",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/b0d59d7dd6d040d0439802e8d39f1a06c8caf61c"
    },
    {
      "sha": "75b15a73bd",
      "message": "build(deps): bump valkey-glide from `18423e4` to `16a6c4b` (#754)",
      "date": "2026-12-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/754",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/75b15a73bdaa12d010a4d7506f2f97f9df043611"
    },
    {
      "sha": "4f127cddac",
      "message": "build(deps): bump tokio from 1.54.1 to 1.54.2 in /rust in the patch-updates group (#753)",
      "date": "2026-12-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/753",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4f127cddace848c20aae95386856094d4b112a6f"
    },
    {
      "sha": "7de01cc502",
      "message": "Bump the patch-updates group with 2 updates (#751)",
      "date": "2026-12-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/751",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7de01cc50257332270d98993492fb128f50c9602"
    },
    {
      "sha": "651a24a9be",
      "message": "build(deps): bump taiki-e/install-action from 2.90.16 to 2.91.1 in the minor-updates group (#750)",
      "date": "2026-12-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/750",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/651a24a9be721b5872a1dbd0fa7c25f6195d8698"
    },
    {
      "sha": "33237a860a",
      "message": "docs(java): document the client-side cache fastPath option (#436)",
      "date": "2026-12-21",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/436",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/33237a860a2027d2531b26414e758b8455154779"
    },
    {
      "sha": "17607618b8",
      "message": "ci: add AppSec security review trigger (#509)",
      "date": "2026-12-21",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/509",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/17607618b85d3d035a31bb1d6c5a31a1a9f73307"
    },
    {
      "sha": "17607618b8",
      "message": "ci: add AppSec security review trigger (#509)",
      "date": "2026-12-21",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/509",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/17607618b85d3d035a31bb1d6c5a31a1a9f73307"
    },
    {
      "sha": "f3aba3fa04",
      "message": "ci: add polyglot trigger (#490)",
      "date": "2026-12-21",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/490",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/f3aba3fa0410fa84fbb5e697dad3366928f7f263"
    },
    {
      "sha": "2636116e81",
      "message": "feat(ffi): add create_client_from_json, deprecate create_client_from_uri (#7852)",
      "date": "2026-12-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7852",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2636116e814955311c4cda30839488433f0514a0"
    },
    {
      "sha": "3eb15bfb51",
      "message": "fix(core): discard closed scoped connections and say so in the scope error (#7958)",
      "date": "2026-12-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7958",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3eb15bfb51e8089e6526c94b2c268728bf723f33"
    },
    {
      "sha": "9495ff9a84",
      "message": "fix(node): deliver non-UTF-8 pub/sub messages and add a pub/sub decoder (#8285)",
      "date": "2026-12-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8285",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9495ff9a84c1a9944c385672f94d54f0c1d7efa5"
    },
    {
      "sha": "08b96d43f4",
      "message": "build(deps): bump rstest from 0.27.0 to 0.28.0 in /ffi (#7476)",
      "date": "2026-12-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7476",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/08b96d43f42f5340348ed8df2ebd70b4a50e278c"
    },
    {
      "sha": "ced6ea2e3c",
      "message": "build(deps): bump gungraun from 0.19.4 to 0.20.1 in /glide-core (#7478)",
      "date": "2026-12-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7478",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ced6ea2e3cfb073571bd422817bf2ecc8df8fa71"
    },
    {
      "sha": "3d1ab91e2a",
      "message": "ci(ort): use the verified ORT release instead of building from source (#8191)",
      "date": "2026-12-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8191",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3d1ab91e2ad51fe2385e4303d35b72b046d99fa5"
    },
    {
      "sha": "46d52df4d0",
      "message": "ci(ort): use a shallow target checkout for pull requests (#8190)",
      "date": "2026-12-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8190",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/46d52df4d079f49e2ac09f853d1000fda92a6bd5"
    },
    {
      "sha": "71b8acfaa5",
      "message": "test(node): unskip FT.AGGREGATE module tests now that bare * is supported (#8075)",
      "date": "2026-12-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8075",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/71b8acfaa580a35d6146a4a630f7ff647fc3d91e"
    },
    {
      "sha": "84575169d9",
      "message": "fix: round time spans up so positive values are never sent as 0 (#738)",
      "date": "2026-12-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/738",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/84575169d976da65ce2b907cd7947b03c97da2ac"
    },
    {
      "sha": "c1939f8d63",
      "message": "docs: add options guidelines and guidelines index (#739)",
      "date": "2026-12-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/739",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/c1939f8d633df5b0299f72196f5df726dfb7645f"
    },
    {
      "sha": "faac957db9",
      "message": "build(packaging): patch builder-style CompressionConfig in glide-core types.rs (#549)",
      "date": "2026-12-17",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/549",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/faac957db9cc2936fc6e34230eea424d1ce3b0e4"
    },
    {
      "sha": "3c38248f71",
      "message": "fix(python): include the README in the valkey-glide package metadata (#8295)",
      "date": "2026-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8295",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3c38248f7173986c73236f8eb193c57bc65f53bf"
    },
    {
      "sha": "903a20e91f",
      "message": "ci: Enforce clean git worktrees across workflows (#7025)",
      "date": "2026-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7025",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/903a20e91f2ebafc88aaf9a913047fa8940c14e3"
    },
    {
      "sha": "1252fbcc37",
      "message": "refactor(rdma): own fi_info lists and borrow their entries (#8153)",
      "date": "2026-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8153",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1252fbcc37c94ba7487e5728a8b7c8eb29018108"
    },
    {
      "sha": "b716eff312",
      "message": "ci(go): skip duplicate FFI lint and cache restores (#8185)",
      "date": "2026-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8185",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b716eff3125b6870b33ea9dde19a461dbcf7be43"
    },
    {
      "sha": "7a7e7010f3",
      "message": "docs: update Node.js requirement on the API landing page (#423)",
      "date": "2026-12-16",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/423",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/7a7e7010f3338df88dd9802fdc1a80c1a2177122"
    },
    {
      "sha": "0e51d2dee8",
      "message": "ci(python): reuse debug wrapper wheels on PR retries (#8167)",
      "date": "2026-12-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8167",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0e51d2dee836d22e9efa0889752f1f0e1ac9d560"
    },
    {
      "sha": "18423e4ee4",
      "message": "fix(core): apply the default decompressed size limit when none is set (#8264)",
      "date": "2026-12-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8264",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/18423e4ee497d006539f14c999cb90c0081f7a17"
    },
    {
      "sha": "a08caab7d5",
      "message": "ci(python): run async and sync PubSub tests in parallel (#8162)",
      "date": "2026-12-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8162",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a08caab7d55e21649310065143eb528d629f7356"
    },
    {
      "sha": "636f170782",
      "message": "ci(ffi): run Miri tests in parallel with native tests (#8160)",
      "date": "2026-12-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8160",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/636f1707827b5f4bc987bbd2beb0deb276c47f4b"
    },
    {
      "sha": "ff1b19d0d1",
      "message": "chore(deps): bump valkey-glide to v2.7.0 (#502)",
      "date": "2026-12-15",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/502",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/ff1b19d0d16aa767c08b3e2c29af6803b49bead4"
    },
    {
      "sha": "2a9d86f15c",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#8203)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8203",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2a9d86f15cc739a95fae2c961f1a26141e8b4080"
    },
    {
      "sha": "86d574d487",
      "message": "build(deps-dev): bump @types/node from 24.13.2 to 26.6.11 in /node (#8200)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8200",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/86d574d4877a0d6f882f6dda1b4b9c2b00a71f14"
    },
    {
      "sha": "86fb12a439",
      "message": "build(deps-dev): bump lint-staged from 17.6.3 to 17.7.0 in /node in the minor-updates group (#8198)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8198",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/86fb12a439233f7da1e9483baa60fe5b0d105c06"
    },
    {
      "sha": "86fb12a439",
      "message": "build(deps-dev): bump lint-staged from 17.6.3 to 17.7.0 in /node in the minor-updates group (#8198)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8198",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/86fb12a439233f7da1e9483baa60fe5b0d105c06"
    },
    {
      "sha": "13a034af4c",
      "message": "build(deps-dev): bump eslint-plugin-jsdoc from 64.2.1 to 65.7.3 (#8197)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8197",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/13a034af4c68dd3fdf57fe03f2ec9f97ea8a7e6c"
    },
    {
      "sha": "529da52686",
      "message": "build(deps-dev): bump the patch-updates group in /node with 3 updates (#8196)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8196",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/529da52686631c7f6136053ceffbfdc0872683a1"
    },
    {
      "sha": "839c428688",
      "message": "build(deps): bump pyo3 from 0.29.3 to 0.30.1 in /python/glide-shared (#8194)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8194",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/839c4286889cc7ef670359f176925b69eab4e3b5"
    },
    {
      "sha": "066103193d",
      "message": "build(deps): bump pyo3 from 0.29.3 to 0.30.1 in /python/glide-async (#8193)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8193",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/066103193d77ee6789bed42b7c40afe07fde1697"
    },
    {
      "sha": "8969b58385",
      "message": "build(deps): bump bytes from 1.12.1 to 1.12.2 in /python/glide-async in the patch-updates group across 1 directory (#8192)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8192",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8969b583858c0a42ba70ac6b8d246b29e89378b8"
    },
    {
      "sha": "f9f67a6201",
      "message": "build(deps): bump tikv-jemallocator from 0.7.0 to 0.8.0 in /node/rust-client (#8206)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8206",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f9f67a62011eb71410ab07bdf085f46d3c7d04c7"
    },
    {
      "sha": "84aad5fe73",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#8205)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8205",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/84aad5fe735149b51977102a0d4d544243cb872c"
    },
    {
      "sha": "6828a99441",
      "message": "fix(core): mark HTTL, HPTTL, HEXPIRETIME, HPEXPIRETIME as readonly (#7717)",
      "date": "2026-12-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7717",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6828a99441858440d1b85436e127be9b181091d5"
    },
    {
      "sha": "789d5feb4a",
      "message": "Bump the patch-updates group with 4 updates (#728)",
      "date": "2026-12-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/728",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/789d5feb4abcf3c2d1020446fa22ed12cd55aa92"
    },
    {
      "sha": "54547f2c79",
      "message": "chore(deps): bump the patch-updates group with 2 updates (#727)",
      "date": "2026-12-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/727",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/54547f2c792828df2436e19fa988d94968310973"
    },
    {
      "sha": "a56df7e039",
      "message": "docs: update client versions for the upcoming releases (#433)",
      "date": "2026-12-14",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/433",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/a56df7e0391fe02140e414fa566b28101ef02466"
    },
    {
      "sha": "dac01c1beb",
      "message": "chore(deps): Bump valkey-io/valkey-glide/.github/workflows/git-secrets-scan.yml from 296f93d0ebfc20525ba4392dc8b16462ef3a3377 to ab360f80e357bc61fd50bec9147a5a7fc1ed1747 (#496)",
      "date": "2026-12-14",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/496",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/dac01c1beb4e18de308dc10cc86a8dbeaf9a8e6c"
    },
    {
      "sha": "232070720c",
      "message": "chore(deps): Bump valkey-io/valkey-glide/.github/workflows/semgrep.yml from 296f93d0ebfc20525ba4392dc8b16462ef3a3377 to ab360f80e357bc61fd50bec9147a5a7fc1ed1747 (#497)",
      "date": "2026-12-14",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/497",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/232070720caa700b4a0076ee485468fe30e9d196"
    },
    {
      "sha": "7f1db0df04",
      "message": "chore(deps): Bump dtolnay/rust-toolchain from 683b588c487a69d01f6c6ddf40f036ff682cc2c8 to d915a31d3cb64096b97269d1c7dd6373c82e7d31 (#498)",
      "date": "2026-12-14",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/498",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/7f1db0df044b599c412aa71dcef2a3ebc78b48e7"
    },
    {
      "sha": "32aeff18e2",
      "message": "chore(deps): Bump ruby/setup-ruby from 1.345.0 to 1.348.0 in the minor-updates group (#495)",
      "date": "2026-12-14",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/495",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/32aeff18e2c23df802dcd33b25aef93b8593a628"
    },
    {
      "sha": "ab360f80e3",
      "message": "build(deps): bump parking_lot from 0.12.5 to 0.13.0 in /java (#7726)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7726",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ab360f80e357bc61fd50bec9147a5a7fc1ed1747"
    },
    {
      "sha": "47952696ed",
      "message": "build(deps): bump parking_lot from 0.12.5 to 0.13.0 in /node/rust-client (#7728)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7728",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/47952696ed377857670ba1949471fc953e17e490"
    },
    {
      "sha": "d8de76fcc2",
      "message": "fix(core): stop the reconnect loop when its connection is no longer owned (#7810)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7810",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d8de76fcc2fa118f3fe9f7e2be577108433ffa6d"
    },
    {
      "sha": "556c7fce46",
      "message": "build(deps): bump tokio from 1.53.3 to 1.54.1 in /java in the minor-updates group across 1 directory (#7725)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7725",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/556c7fce4678e2804fb27fd3c0001a29a5011914"
    },
    {
      "sha": "0d524639da",
      "message": "build(deps): bump the minor-updates group across 1 directory with 5 updates (#7727)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7727",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0d524639da2d40bfedb281d52cd3ccfde3cfca36"
    },
    {
      "sha": "aba8b38646",
      "message": "build(deps-dev): bump @types/node from 26.6.1 to 26.6.11 in /node/pm-and-types-tests/depend-on-glide-dependent in the patch-updates group across 1 directory (#7215)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7215",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aba8b38646de9ba844021d8c105f9108d5ae12a1"
    },
    {
      "sha": "054e6c1d63",
      "message": "build(deps-dev): bump the minor-updates group across 1 directory with 3 updates (#7829)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7829",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/054e6c1d6313be9626cf51485492c70947c849e5"
    },
    {
      "sha": "13f0861087",
      "message": "build(deps): bump uuid from 1.26.1 to 1.29.3 in /python/glide-async in the minor-updates group across 1 directory (#7325)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7325",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/13f086108788d5b5b1d5e9cdd8c151e46c7487aa"
    },
    {
      "sha": "c2e3079889",
      "message": "build(deps-dev): bump the minor-updates group across 1 directory with 4 updates (#7724)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7724",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c2e30798893c63a48beb4b2022ec5ab4ca45669f"
    },
    {
      "sha": "d10ebc24d4",
      "message": "test(ffi): import TcpListener in the device region test (#8156)",
      "date": "2026-12-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8156",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d10ebc24d4d2c3924bd7f9e07ab295ae25bf4dec"
    },
    {
      "sha": "adb6a1b15d",
      "message": "build(deps): bump markdown-it from 14.2.0 to 14.3.3 in /node (#7405)",
      "date": "2026-12-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7405",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/adb6a1b15d42c28f6a43aa5c4de9533a2d8f5b9f"
    },
    {
      "sha": "5947639a66",
      "message": "build(deps): bump protobufjs from 7.6.5 to 7.6.6 in /node/pm-and-types-tests/depend-on-glide-dependent (#8132)",
      "date": "2026-12-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8132",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5947639a6629820661a82822019355411543ece0"
    },
    {
      "sha": "60946e8cc4",
      "message": "build(deps-dev): bump brace-expansion from 5.0.7 to 5.1.4 (#8047)",
      "date": "2026-12-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8047",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/60946e8cc4861eb4e7a4b6df3e6fc5254e22494a"
    },
    {
      "sha": "0deb47ddfa",
      "message": "test: add Assert.Ok for OK replies (#699)",
      "date": "2026-12-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/699",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/0deb47ddfa5f8232514bad5033f16d022781bf6c"
    },
    {
      "sha": "7c34d2cb7d",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#709)",
      "date": "2026-12-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/709",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7c34d2cb7d24b5c4d3467c416bfd1830ef86ba6e"
    },
    {
      "sha": "88c932b52f",
      "message": "Bump the patch-updates group with 1 update (#710)",
      "date": "2026-12-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/710",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/88c932b52fb50a7c6767669d24625f98c22a2c86"
    },
    {
      "sha": "70cba8528a",
      "message": "chore(deps): bump valkey-glide from `4ff8d1e` to `ce26538` (#711)",
      "date": "2026-12-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/711",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/70cba8528a80077eba1eaa36748edadad8c72643"
    },
    {
      "sha": "7d3cab1984",
      "message": "fix(ci): bump serde_json and serde and refresh the coverage baseline (#722)",
      "date": "2026-12-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/722",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7d3cab1984891d086d489cc5bccb507623fe765b"
    },
    {
      "sha": "f1fe61f6a1",
      "message": "fix(deps): bump serde to 1.0.230, past the yanked 1.0.229 (#8092)",
      "date": "2026-12-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/8092",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f1fe61f6a14bffbe20aa92370c90920e47ec856d"
    },
    {
      "sha": "01a9e6a423",
      "message": "build(deps-dev): bump handlebars from 4.7.9 to 4.7.10 in /node (#7318)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7318",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/01a9e6a4235fbc6658e8b4a67d80960daf636f5c"
    },
    {
      "sha": "0a56675d3a",
      "message": "fix(java): guard `GLIDE_TOKIO_WORKER_THREADS` parsing against zero and overflow (#7774)",
      "date": "2026-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7774",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0a56675d3a2e2b3fc7e87eac968c99a953c57660"
    },
    {
      "sha": "9c7f9aec48",
      "message": "chore(deps): Bump valkey-io/valkey-glide/.github/workflows/semgrep.yml from 0682f238f8bfc6d0ba1fe52eed758c4faf1f86fe to 296f93d0ebfc20525ba4392dc8b16462ef3a3377 (#474)",
      "date": "2026-12-07",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/474",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/9c7f9aec48c9ded570f6d6380d5b5ee4a5cdeac9"
    },
    {
      "sha": "15cb9d15fc",
      "message": "chore(deps): Bump ruby/setup-ruby from 1.344.0 to 1.345.0 in the minor-updates group (#473)",
      "date": "2026-12-07",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/473",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/15cb9d15fc30ed07a64d5640baee32dbe290912b"
    },
    {
      "sha": "74285fb81e",
      "message": "chore(deps): Bump valkey-glide from `68769f0` to `ce26538` (#476)",
      "date": "2026-12-07",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/476",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/74285fb81ebb95356218cc75a6b975d8d4a6f0a1"
    },
    {
      "sha": "9913295b9c",
      "message": "chore(deps): Bump valkey-io/valkey-glide/.github/workflows/git-secrets-scan.yml from 0682f238f8bfc6d0ba1fe52eed758c4faf1f86fe to 296f93d0ebfc20525ba4392dc8b16462ef3a3377 (#475)",
      "date": "2026-12-07",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/475",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/9913295b9ca5f9b1a96b52ae02e333cab23c7b24"
    },
    {
      "sha": "d7db66cdc1",
      "message": "perf(python): reduce memory overhead of Trio futures (#7823)",
      "date": "2026-12-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7823",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d7db66cdc1e7c7ddcc7122f1407a857d761e35fb"
    },
    {
      "sha": "2adc528492",
      "message": "docs: retire CHANGELOG.md in favour of drafted release notes (#510)",
      "date": "2026-12-05",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/510",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/2adc528492ab2109246bb962c812d21fd85be481"
    },
    {
      "sha": "ee433840c8",
      "message": "docs: retire CHANGELOG.md in favour of drafted release notes (#7998)",
      "date": "2026-12-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7998",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ee433840c8ba39411f7c5ca98158fb20a1017065"
    },
    {
      "sha": "1376320952",
      "message": "docs: retire CHANGELOG.md in favour of drafted release notes (#466)",
      "date": "2026-12-04",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/466",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/13763209527400235bc3fd4dfc8458c63f5d3f81"
    },
    {
      "sha": "07bc1ff67b",
      "message": "test: add `Assert.Equal` overloads for `ValkeyResult` (#679)",
      "date": "2026-12-03",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/679",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/07bc1ff67b162b3d9a286e1ae57bf80a0953d88b"
    },
    {
      "sha": "72732dc43f",
      "message": "chore(deps): bump valkey-glide to v2.7.0-rc1 (#467)",
      "date": "2026-12-03",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/467",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/72732dc43f2a61f0145045219618b8a4fb027778"
    },
    {
      "sha": "caa8cb14a0",
      "message": "ci(glide-rdma): add EFA hardware test for RDMA (#7741)",
      "date": "2026-12-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7741",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/caa8cb14a048589729ef09fa9ca40ed116c8371b"
    },
    {
      "sha": "c8c482d5c0",
      "message": "feat(ffi, go, java, node, python): expose search_coordinator connection option (#7907)",
      "date": "2026-12-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7907",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c8c482d5c05ee0bb26c328a5a61c62d8f69f3c45"
    },
    {
      "sha": "e1f154a237",
      "message": "build(deps): bump brace-expansion in /node (#7946)",
      "date": "2026-12-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7946",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e1f154a23767fea3e9b069a8cdb0e7cda3562a2f"
    },
    {
      "sha": "3e9ccf7d4e",
      "message": "build(deps): bump cross-spawn in /node (#7947)",
      "date": "2026-12-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7947",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3e9ccf7d4e968c20cb2d3bee9fcecb8cfdcde104"
    },
    {
      "sha": "2e026eccaa",
      "message": "docs: allow fresh Ruby clients after fork (#381)",
      "date": "2026-12-02",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/381",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/2e026eccaa8f5d80b1abb4322c8275898fe9728c"
    },
    {
      "sha": "c0d9783aee",
      "message": "chore(deps): Bump the minor-updates group across 1 directory with 2 updates (#459)",
      "date": "2026-12-02",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/459",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/c0d9783aee44b62762c41fe9406cd1c4405894bb"
    },
    {
      "sha": "1f1cd6afe7",
      "message": "chore(deps): Bump valkey-glide from `836f68e` to `156406c` (#455)",
      "date": "2026-12-02",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/455",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/1f1cd6afe7619e53f0f598dfa3724e349dd8305b"
    },
    {
      "sha": "a436d2d0e6",
      "message": "fix(go): initialize pubsub handlers before client registration (#7822)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7822",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a436d2d0e62b5347a840f5c9f549d3401179af3a"
    },
    {
      "sha": "0d7e846727",
      "message": "fix(core): reject empty commands to avoid shifted replies (#7892)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7892",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0d7e846727bd82f952d84e1fa09a48308068012b"
    },
    {
      "sha": "aa18eece79",
      "message": "fix(core): count every request timeout in glide.timeout_errors (#7845)",
      "date": "2026-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7845",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aa18eece79f45ec163fc99ade57bd9c987e16330"
    },
    {
      "sha": "125e6350c6",
      "message": "chore(deps): Bump valkey-io/valkey-glide/.github/workflows/semgrep.yml from 8d5d1355dfd433edb6058e477fa5d15840712ad8 to 0682f238f8bfc6d0ba1fe52eed758c4faf1f86fe (#453)",
      "date": "2026-12-01",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/453",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/125e6350c648f7c8c5ea21e331f994da9d173787"
    },
    {
      "sha": "eb89d223f7",
      "message": "chore(deps): Bump valkey-io/valkey-glide/.github/workflows/git-secrets-scan.yml from 8d5d1355dfd433edb6058e477fa5d15840712ad8 to 0682f238f8bfc6d0ba1fe52eed758c4faf1f86fe (#454)",
      "date": "2026-12-01",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/454",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/eb89d223f749aaf6bad714517e057776312b8a99"
    },
    {
      "sha": "1f72edb4b3",
      "message": "build(deps): bump the patch-updates group across 8 directories with 21 updates (#7903)",
      "date": "2026-11-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7903",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1f72edb4b36d70a08a3399cda8cbc8a858fd7471"
    },
    {
      "sha": "6cafa1667c",
      "message": "docs: replace redirecting links with their final URLs (#687)",
      "date": "2026-11-30",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/687",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/6cafa1667c6f536bcf4b335c105c60b726a914a3"
    },
    {
      "sha": "4826cf72a4",
      "message": "chore(deps): bump valkey-glide from `cd7c5c9` to `2bb23b5` (#683)",
      "date": "2026-11-30",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/683",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4826cf72a45dcef0c180aef7196426fd99cbce2f"
    },
    {
      "sha": "7ba4076326",
      "message": "Bump the patch-updates group with 2 updates (#682)",
      "date": "2026-11-30",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/682",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7ba4076326ee8c594b4eef307b9cab575308bf19"
    },
    {
      "sha": "cc4a8e46a7",
      "message": "chore(deps): bump astral-sh/setup-uv from 10.3.3 to 10.4.0 in the minor-updates group (#681)",
      "date": "2026-11-30",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/681",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/cc4a8e46a7ba3b610f84f08d86ad02e17999c9dd"
    },
    {
      "sha": "6c4626180d",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#680)",
      "date": "2026-11-30",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/680",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/6c4626180d65caf8b3757ee968c0df4e16d660ce"
    },
    {
      "sha": "c95082b4d9",
      "message": "fix(node): validate cursor instance in GlideClusterClient.scan (#7610)",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7610",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c95082b4d9aca51bb4d7db6ff2156cc7f3c57e70"
    },
    {
      "sha": "62f02fc152",
      "message": "fix(core): respect command option boundaries in reply conversion (#7748)",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7748",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/62f02fc152b50487252a76f92e0a56bf2cbd5b52"
    },
    {
      "sha": "156406c06e",
      "message": "fix(core): restore constant-time argument lookup for cluster routing",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7882",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/156406c06e0832d5479c43b8a3ada7d31818f6ed"
    },
    {
      "sha": "6b58c7b364",
      "message": "fix(core): bound the explicit GLIDE_SOCKET_LISTENER_WORKERS override at 64 (#7712)",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7712",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6b58c7b364c2cefacc2b463f1b35dfd42b436e0f"
    },
    {
      "sha": "256bf295da",
      "message": "fix(ci): add retry with backoff for PyPI package installation in test-release (#7374)",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7374",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/256bf295daf92c8e3c3b06c21523f63c712e0a63"
    },
    {
      "sha": "b445a8028c",
      "message": "fix(core): handle groups named consumers in XINFO STREAM FULL (#7781)",
      "date": "2026-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7781",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b445a8028c597ddb20c7e9e32a5b931d6b349008"
    },
    {
      "sha": "c33ab96b69",
      "message": "fix(glide-telemetry): reject an OpenTelemetry config with no exporter (#7718)",
      "date": "2026-11-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7718",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c33ab96b694872328559657319bbf33ce1ca87f1"
    },
    {
      "sha": "29acc288d5",
      "message": "fix(python): avoid deprecation warning on legacy module introspection (#7452)",
      "date": "2026-11-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7452",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/29acc288d59e9f2f09ce34d99336fc13e32262c4"
    },
    {
      "sha": "83cd8fc02f",
      "message": "fix(scripting): binary-safe script keys and arguments, and IServer.ScriptLoadAsync(LuaScript) parameters (#674)",
      "date": "2026-11-26",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/674",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/83cd8fc02f13ed3472e67b4b11c9dafc728b6465"
    },
    {
      "sha": "478c5248f7",
      "message": "fix(core): cap the socket listener worker pool and report pool failures via init callback (#7588)",
      "date": "2026-11-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7588",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/478c5248f756f8a1574d62569d9df85bdac007f5"
    },
    {
      "sha": "9d7547da27",
      "message": "chore(php): update valkey-glide submodule to latest main (bdc8aadf0) (#471)",
      "date": "2026-11-25",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/471",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/9d7547da27799004aad734f30e562bf388641121"
    },
    {
      "sha": "5fbad58f8e",
      "message": "feat!: error handling similar to redis-rb (#414)",
      "date": "2026-11-25",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/414",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/5fbad58f8e21893e52a45c931871509de0aab5b8"
    },
    {
      "sha": "8885f15d60",
      "message": "Bump the minor-updates group with 3 updates (#669)",
      "date": "2026-11-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/669",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8885f15d60ea03211fc596044cf3b2f7fcc7322c"
    },
    {
      "sha": "97ac2dd4ad",
      "message": "fix(core, python): make pools and scopes work in forked children (#7805)",
      "date": "2026-11-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7805",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/97ac2dd4ad00d4f2500d258262c60b94f97f4992"
    },
    {
      "sha": "e0fc2294bd",
      "message": "chore(deps): bump actions/setup-java from 6.2.0 to 6.3.0 in the minor-updates group (#668)",
      "date": "2026-11-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/668",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/e0fc2294bdac29d9292e448ffd8bc1529437108b"
    },
    {
      "sha": "69bcdb9ccd",
      "message": "chore(deps): bump the patch-updates group with 2 updates (#666)",
      "date": "2026-11-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/666",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/69bcdb9ccd03d9ee84b63325fa2b267eb07451a4"
    },
    {
      "sha": "107ec476cb",
      "message": "fix(deps): bump `valkey-glide` to `cd7c5c9` and url to `2.5.9` (RUSTSEC-2026-0592) (#670)",
      "date": "2026-11-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/670",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/107ec476cbe1a294431cc9f2f887f2d96f55ac23"
    },
    {
      "sha": "8b5b4387fc",
      "message": "fix(core): release connections when a reconnecting client closes (#7492)",
      "date": "2026-11-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7492",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8b5b4387fc7e45b507d578a916fc2d637327b29f"
    },
    {
      "sha": "a189adf263",
      "message": "fix(core): flush server-assisted cache when its connection closes (#7493)",
      "date": "2026-11-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7493",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a189adf263e845ed20493239f2c40b5468076631"
    },
    {
      "sha": "d955a0426e",
      "message": "docs(ruby): add Valkey 9.2 to supported engines",
      "date": "2026-11-20",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/436",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/d955a0426eed55bbe321fe1292dda8fd3eaae007"
    },
    {
      "sha": "d955a0426e",
      "message": "docs(ruby): add Valkey 9.2 to supported engines",
      "date": "2026-11-20",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/436",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/d955a0426eed55bbe321fe1292dda8fd3eaae007"
    },
    {
      "sha": "b8a6f94544",
      "message": "refactor(node): default omitted BaseClient configuration and type this.config as non-nullable (#2679) (#7613)",
      "date": "2026-11-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7613",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b8a6f94544dc123da33f9aded226a0b9e855216a"
    },
    {
      "sha": "6bbee9c5c4",
      "message": "ci: bump Valkey 9.2 to GA (#7799)",
      "date": "2026-11-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7799",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6bbee9c5c4d7ab3f94a6abf064a1329009c94acd"
    },
    {
      "sha": "cd19c7a4fe",
      "message": "ci: bump Valkey 9.2 to GA (#661)",
      "date": "2026-11-19",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/661",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/cd19c7a4fe47552f329bd6b4fa7cf7c5b1903345"
    },
    {
      "sha": "797c96a0ac",
      "message": "ci: draft release notes per release branch from PR titles (#7770)",
      "date": "2026-11-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7770",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/797c96a0aca70d498a2aabfca5eaef62aac83400"
    },
    {
      "sha": "84e19d6398",
      "message": "chore(ffi): update FFI Miri tests to drop `pin-utils` (RUSTSEC-2026-0441) (#7775)",
      "date": "2026-11-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7775",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/84e19d6398190ae3e6395bfec2ceba7f19c5e9a1"
    },
    {
      "sha": "db0ec4e64e",
      "message": "fix(core): isolate timeout watchdog pending counters (#7762)",
      "date": "2026-11-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7762",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/db0ec4e64e9d82269da89e55bbca6881584c98f1"
    },
    {
      "sha": "4771a098ec",
      "message": "fix(core): prevent missed refresh completion notifications (#7766)",
      "date": "2026-11-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7766",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4771a098ecc623fb3ce4c900014fdb7176e6c889"
    },
    {
      "sha": "7c0bc6552c",
      "message": "Merge pull request #7739 from valkey-io/go/jamesx-fix-7648-strip-lto-bitcode",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7739",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7c0bc6552c5f57034ac4b5cc7eeb8914bbeb00d4"
    },
    {
      "sha": "7b58bab99b",
      "message": "fix(core): return the server's NOSCRIPT text in every client (#7528)",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7528",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7b58bab99ba88ced38440f69ce0e74fa5fce5632"
    },
    {
      "sha": "7b58bab99b",
      "message": "fix(core): return the server's NOSCRIPT text in every client (#7528)",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7528",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7b58bab99ba88ced38440f69ce0e74fa5fce5632"
    },
    {
      "sha": "57bf601dfa",
      "message": "fix(core): Stop discarding usable pooled clients on release (#7599)",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7599",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/57bf601dfa22c00f087fbf11e66dc0135ed74746"
    },
    {
      "sha": "97542a8310",
      "message": "fix(rust): backport #7750 (RUSTSEC-2026-0543) (#7764)",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7764",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/97542a8310516314b475462a3bd5ea34d8627af5"
    },
    {
      "sha": "4fde6ae1cd",
      "message": "ci(rdma): Regenerate glide-libfabric-sys bindings on Linux (#7687)",
      "date": "2026-11-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7687",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4fde6ae1cd3446b0463f692fb93e9731d5f3daf8"
    },
    {
      "sha": "4efdacf73e",
      "message": "Bump the patch-updates group with 2 updates (#645)",
      "date": "2026-11-16",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/645",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4efdacf73e7d4f859c2c775938a8f35640084f20"
    },
    {
      "sha": "eebcb0fb18",
      "message": "chore(deps): bump the minor-updates group across 1 directory with 3 updates (#644)",
      "date": "2026-11-16",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/644",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/eebcb0fb18df0859d28676e6dcf20baa164c8f56"
    },
    {
      "sha": "5f9f0b7541",
      "message": "Bump the minor-updates group with 2 updates (#646)",
      "date": "2026-11-16",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/646",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/5f9f0b75415646d2e6cdf811b7debfc03c1e04fc"
    },
    {
      "sha": "dc0fb20867",
      "message": "chore(deps): bump the patch-updates group across 1 directory with 4 updates (#643)",
      "date": "2026-11-16",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/643",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/dc0fb2086753256863d5c6a4b4fda5e7f7092e52"
    },
    {
      "sha": "2fa983413c",
      "message": "chore(ci): check for shellcheck and pyflakes in actionlint (#625)",
      "date": "2026-11-16",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/625",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/2fa983413c40ef3c3cd0335d89e86155cd32e854"
    },
    {
      "sha": "12991c3f1a",
      "message": "fix(ruby): swap PubSub.publish args position (#432)",
      "date": "2026-11-16",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/432",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/12991c3f1a8ff304e5882986e35ca364ee2accee"
    },
    {
      "sha": "12991c3f1a",
      "message": "fix(ruby): swap PubSub.publish args position (#432)",
      "date": "2026-11-16",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/432",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/12991c3f1a8ff304e5882986e35ca364ee2accee"
    },
    {
      "sha": "d71d28ecda",
      "message": "ci(ruby): replace retired macos-14 GitHub runner with macos-15 (#423)",
      "date": "2026-11-16",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/423",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/d71d28ecda525b2d3eef613a812dca8754248981"
    },
    {
      "sha": "99436ddde4",
      "message": "ci(benchmark): skip the benchmark smoke check on pull requests (#7643)",
      "date": "2026-11-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7643",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/99436ddde4a6185bf0fd4e09322db08adbd26b44"
    },
    {
      "sha": "dc09911997",
      "message": "test(core): outlast the poll bound in the pending-count watchdog test (#7667)",
      "date": "2026-11-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7667",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dc09911997d5881a550f2e5009f1c45c61ee38cd"
    },
    {
      "sha": "e6a3d638c9",
      "message": "test(node): Cut pubsub test wall time by 77% by replacing fixed sleeps with polling (#7617)",
      "date": "2026-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7617",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e6a3d638c9ff9600584c56dd72b8e5d1a1d6806d"
    },
    {
      "sha": "2ec4aabbbd",
      "message": "ci(core): save only the registry crates in the glide-core cargo target cache (#7598)",
      "date": "2026-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7598",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2ec4aabbbd9ae7ed1aec2c50fda0a7887bd87924"
    },
    {
      "sha": "ac54d8ac04",
      "message": "build(deps): bump tokio-util from 0.7.19 to 0.7.20 in /node/rust-client in the patch-updates group across 1 directory (#7615)",
      "date": "2026-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7615",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ac54d8ac04782d9acdfe3aa1b5ace8719d8f4693"
    },
    {
      "sha": "25b51587a7",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#7614)",
      "date": "2026-11-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7614",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/25b51587a7d268ee0214d68a52f1703982fd3e72"
    },
    {
      "sha": "d3f0b3fb63",
      "message": "perf(java): cut integTest fixed waits from 14 min to 8.5 min (#7506)",
      "date": "2026-11-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7506",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d3f0b3fb63c4cdfae2dafe63c020a925294dba02"
    },
    {
      "sha": "d3f0b3fb63",
      "message": "perf(java): cut integTest fixed waits from 14 min to 8.5 min (#7506)",
      "date": "2026-11-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7506",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d3f0b3fb63c4cdfae2dafe63c020a925294dba02"
    },
    {
      "sha": "061bd443a6",
      "message": "fix(core): Discard pooled connections that fail release reset (#7554) (#7592)",
      "date": "2026-11-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7592",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/061bd443a67eb3532a477e78bd2983486fa7d838"
    },
    {
      "sha": "598fe8a224",
      "message": "ci(node): install jq in musl CD test container (#7516) (#7591)",
      "date": "2026-11-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7591",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/598fe8a224463d1cf91134d6d4347a0ab645b9a8"
    },
    {
      "sha": "575a6e42fd",
      "message": "Updated attribution files for commit 49e9a77797da1613f3d1b5ebc74416dde8e45458 (#6822)",
      "date": "2026-11-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6822",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/575a6e42fdc6443f5b081d43b93c8803c976a598"
    },
    {
      "sha": "6814e768b3",
      "message": "fix(ruby): add project license files (#411)",
      "date": "2026-11-04",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/411",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/6814e768b3561c945106255e56fd99985d4ce7da"
    },
    {
      "sha": "aa6b693e3b",
      "message": "fix(core): resolve cluster redirect addresses (#6788)",
      "date": "2026-10-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6788",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aa6b693e3bcaa5a1a516b43a1186284a57347a2e"
    },
    {
      "sha": "02b2931ae9",
      "message": "fix(node): log the disconnect warning when the Disconnection push arrives (#7277)",
      "date": "2026-10-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7277",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/02b2931ae9c265e349d0e8736c4a91f4b3561580"
    },
    {
      "sha": "8948af2bcd",
      "message": "fix(core): scoped connections inherit parent TLS cert material and address resolver (#7296)",
      "date": "2026-10-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7296",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8948af2bcd59bd9004d8184729e99ce67813fd77"
    },
    {
      "sha": "a274666bed",
      "message": "feat(ruby): add IAM authentication (#342)",
      "date": "2026-10-07",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/342",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/a274666bed686fa02433afecb4e1bd8891e44e7f"
    },
    {
      "sha": "a3eb4d8ec3",
      "message": "chore(ruby): bump GLIDE Core sub modules (#341)",
      "date": "2026-10-07",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/341",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/a3eb4d8ec3665e34622ca08979c68957e2070f71"
    },
    {
      "sha": "84f030058b",
      "message": "feat(java): add useMutualTlsFromKeyStore to load mTLS client identity (#7258)",
      "date": "2026-10-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7258",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/84f030058ba88d318050fe6942e632cf536f5639"
    },
    {
      "sha": "1ccce16974",
      "message": "refactor(rust): align the command API with redis-rs 1.7.0 (#7287)",
      "date": "2026-10-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7287",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1ccce16974473d4c0dbc1ef144dd1b51703adca7"
    },
    {
      "sha": "341070407c",
      "message": "chore(deps): bump valkey-glide from `53ad326` to `52c592d` (#572)",
      "date": "2026-10-06",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/572",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/341070407c610024113bb2dd4ff8a7b21a15fbd0"
    },
    {
      "sha": "17fe8b7e14",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#573)",
      "date": "2026-10-05",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/573",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/17fe8b7e141dd86222f77c6b109db900f1617205"
    },
    {
      "sha": "5fb5c69aa4",
      "message": "chore(rust): prepare glide-logger for crates.io publishing (#7257)",
      "date": "2026-10-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7257",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5fb5c69aa4c62da342c24552e422c6a7b5f5063d"
    },
    {
      "sha": "da524608b1",
      "message": "feat(python): propagate OpenTelemetry span context to native spans (#7069)",
      "date": "2026-09-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7069",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/da524608b127a5691081e5e8b3cf33770fe2d8ed"
    },
    {
      "sha": "b38ae3a2ed",
      "message": "refactor(rust): rework the command-table parity guard as an in-crate unit test (#7230)",
      "date": "2026-09-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7230",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b38ae3a2ede285f138f06e28d1d15e43a3c3067f"
    },
    {
      "sha": "614e9c2b19",
      "message": "test(python): fail session on unexpected cluster skips (#7127)",
      "date": "2026-09-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7127",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/614e9c2b190db48862b25851545dce39cec880bd"
    },
    {
      "sha": "7afe98e8e4",
      "message": "fix(core): re-authenticate pool-borrowed clients with a rotated IAM token on borrow (#7155)",
      "date": "2026-09-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7155",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7afe98e8e4276b3d1689538aa0b9f1ad9641d1be"
    },
    {
      "sha": "86aea18a30",
      "message": "chore(deps): Update yoke-derive to 0.8.4 (0.8.3 yanked) (#7248)",
      "date": "2026-09-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7248",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/86aea18a3039516868dfcb5cd0da9937ec3a2f2c"
    },
    {
      "sha": "4382c33eaf",
      "message": "chore(deps): bump astral-sh/setup-uv from 10.1.0 to 10.2.0 in the minor-updates group (#571)",
      "date": "2026-09-28",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/571",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4382c33eaf2ba5021a0c26b97ea28d62dc28a897"
    },
    {
      "sha": "db49ea9d02",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#570)",
      "date": "2026-09-28",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/570",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/db49ea9d02e1f0fbb0be5bfdbdba0903fa581252"
    },
    {
      "sha": "8ab9c0f6d1",
      "message": "fix(java): pool-borrowed clients honor client-config timeout, credentials, and inflight limit (#7176)",
      "date": "2026-09-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7176",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8ab9c0f6d1a93af6fb8810cd4fc384894924aa84"
    },
    {
      "sha": "4b6ac086b5",
      "message": "fix(core): build scoped connections without a redis:// URL round-trip (#7172)",
      "date": "2026-09-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7172",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4b6ac086b5260a0937616d1ae82269e2ae5ce051"
    },
    {
      "sha": "4b6ac086b5",
      "message": "fix(core): build scoped connections without a redis:// URL round-trip (#7172)",
      "date": "2026-09-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7172",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4b6ac086b5260a0937616d1ae82269e2ae5ce051"
    },
    {
      "sha": "7d45894e09",
      "message": "build(deps-dev): bump @types/node from 26.2.0 to 26.6.1 in /node/pm-and-types-tests/depend-on-glide-dependent in the minor-updates group across 1 directory (#7152)",
      "date": "2026-09-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7152",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7d45894e09c042985e05adf5d2074a794a1f5296"
    },
    {
      "sha": "84294260d6",
      "message": "chore(deps): Bump dtolnay/rust-toolchain (#327)",
      "date": "2026-09-25",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/327",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/84294260d68f00511e399765c3b8577c58ea6f2c"
    },
    {
      "sha": "7a7de416fa",
      "message": "fix(core): reclaim scope-pool reservations on cancel and dedupe scope creation retries per acquire (#7120)",
      "date": "2026-09-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7120",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7a7de416fab842524db19867b58337572646e080"
    },
    {
      "sha": "d47fc0c74a",
      "message": "chore(deps): Bump ruby/setup-ruby in the minor-updates group (#326)",
      "date": "2026-09-24",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/326",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/d47fc0c74a5e001d95e53fc769a4d3373d4d591d"
    },
    {
      "sha": "575dcfe40f",
      "message": "ci(rust): set MSRV for Rust client (1.94.1) (#7174)",
      "date": "2026-09-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7174",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/575dcfe40ff7f61858b3100906b387b7afb691e4"
    },
    {
      "sha": "8526231251",
      "message": "docs(python): document sync client zero-copy buffers for get/mget (#288)",
      "date": "2026-09-23",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/288",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/852623125176ebf4656d41cb77e75ddaae394cf8"
    },
    {
      "sha": "72d3a6c76c",
      "message": "ci(node): add id-token: write to fmt-node.yml for reusable workflow call (#7156)",
      "date": "2026-09-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7156",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/72d3a6c76ce2d154ede9978126a1205dead61e1b"
    },
    {
      "sha": "46a50d5c96",
      "message": "chore(deps): bump valkey-glide from `1809c4d` to `53ad326` (#568)",
      "date": "2026-09-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/568",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/46a50d5c96da9d55a9c822856fe7db04ee795069"
    },
    {
      "sha": "528f1093db",
      "message": "fix(core): reused scoped connections keep the parent's runtime database (#7113)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7113",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/528f1093db1d7bf188a88a3c732b9dcd1a186781"
    },
    {
      "sha": "ebfcb52707",
      "message": "build(deps): bump the patch-updates group in /node/rust-client with 4 updates (#7145)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7145",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ebfcb527071ceaf72174aff69abf0fa4f669c298"
    },
    {
      "sha": "049f2099ba",
      "message": "build(deps): bump rstest from 0.26.1 to 0.27.0 in /ffi (#7147)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7147",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/049f2099ba6bbd9f1c8ff765d26bf90227e5b3e0"
    },
    {
      "sha": "12a9fb5a89",
      "message": "build(deps): bump uuid from 1.26.0 to 1.26.1 in /ffi in the patch-updates group (#7146)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7146",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/12a9fb5a89641917c269b4bd3fcca07583657bde"
    },
    {
      "sha": "b6afc0e136",
      "message": "build(deps): bump uuid from 1.26.0 to 1.26.1 in /python/glide-async in the patch-updates group (#7144)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7144",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b6afc0e1363b8f85db7c0b94ca04e9eb728fe590"
    },
    {
      "sha": "e5eee6555a",
      "message": "build(deps): bump actions/setup-java from 6.0.0 to 6.0.1 in the patch-updates group (#7143)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7143",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e5eee6555a74b7cf2577e096efe56218b902d95d"
    },
    {
      "sha": "bc5206a2ad",
      "message": "build(deps): bump rstest from 0.26.1 to 0.27.0 in /glide-core (#7139)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7139",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bc5206a2adcaabfd4aa82c10a6ead6ada13fe6d8"
    },
    {
      "sha": "7da471a712",
      "message": "build(deps): bump zstd from 0.13.3 to 0.14.0 in /glide-core (#7138)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7138",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7da471a712273647c6b3c752a7ca6a4cea5c1be5"
    },
    {
      "sha": "cfd7806727",
      "message": "refactor(python): hoist cluster skip helper into require_cluster_addresses (#7114)",
      "date": "2026-09-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7114",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cfd78067274512ce754ee16b9d7ed0bc511bf88b"
    },
    {
      "sha": "da23a0832e",
      "message": "Bump the patch-updates group with 1 update (#565)",
      "date": "2026-09-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/565",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/da23a0832efc3c0ec554b4e93c72c4cd0abf5de7"
    },
    {
      "sha": "703005b547",
      "message": "chore(deps): bump the patch-updates group with 2 updates (#566)",
      "date": "2026-09-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/566",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/703005b5472e52e7b01c41bf5777288d34ee7fbc"
    },
    {
      "sha": "894400d4de",
      "message": "chore(deps): bump the minor-updates group with 3 updates (#567)",
      "date": "2026-09-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/567",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/894400d4de72d747cdc2d38d3097928ad88a6464"
    },
    {
      "sha": "c4eb62f98a",
      "message": "test(rust): add SecureTls cluster integration tests (#7089)",
      "date": "2026-09-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7089",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c4eb62f98a5fa003eb1e167944edd42a284178ab"
    },
    {
      "sha": "53ad326231",
      "message": "fix(core): Key scope targets on resolved primary address, fail closed on unresolved slots. (#7054)",
      "date": "2026-09-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7054",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/53ad32623183d8ece8a16b064ca622c3dd02f02b"
    },
    {
      "sha": "9be92472fd",
      "message": "feat(node): add AZAffinityAllNodes read strategy (#7104)",
      "date": "2026-09-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7104",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9be92472fd08aa2de66ce2bcd05c546544754d97"
    },
    {
      "sha": "9803fdfa30",
      "message": "Java: Add `AZ_AFFINITY_ALL_NODES` read strategy (#7059)",
      "date": "2026-09-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7059",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9803fdfa3084152b56b2d927631f3a03fb901e38"
    },
    {
      "sha": "6495d991d5",
      "message": "build(deps): bump the npm_and_yarn group across 2 directories with 3 updates (#7084)",
      "date": "2026-09-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7084",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6495d991d51cb9181b34331f2fc690db04ab0cb5"
    },
    {
      "sha": "6495d991d5",
      "message": "build(deps): bump the npm_and_yarn group across 2 directories with 3 updates (#7084)",
      "date": "2026-09-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7084",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6495d991d51cb9181b34331f2fc690db04ab0cb5"
    },
    {
      "sha": "ce2951513d",
      "message": "fix(core): scoped commands require a live parent client (#7062)",
      "date": "2026-09-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7062",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ce2951513df2141765a36ca8142bf1ad80537883"
    },
    {
      "sha": "fb11d94971",
      "message": "build(deps): bump which from 8.0.5 to 8.0.6 in /glide-core in the patch-updates group across 1 directory (#7081)",
      "date": "2026-09-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7081",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fb11d94971900872ee221fd24d20a04776ea79df"
    },
    {
      "sha": "6899c09bd9",
      "message": "ci(ort): fix attribution build (ORT 59.0.0) (#336)",
      "date": "2026-09-16",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/336",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/6899c09bd98a3bb21ec94162d8e6ebe151469004"
    },
    {
      "sha": "445908e116",
      "message": "build(deps): bump strum_macros from 0.26.4 to 0.28.0 in /glide-core (#5426)",
      "date": "2026-09-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5426",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/445908e11633b08ace083bfc0ad8276d116a59ce"
    },
    {
      "sha": "9439b2ba87",
      "message": "fix: remove strum macros, pin aws-smithy-types breaking change (#7092)",
      "date": "2026-09-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7092",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9439b2ba879553d7b017777d97ce9b9ac6147ccf"
    },
    {
      "sha": "da6e52c5f1",
      "message": "fix(rust): surface scan iterator errors instead of ending iteration (#7053)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7053",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/da6e52c5f1f93b280d9c97fc896ce26699130366"
    },
    {
      "sha": "12bd6970b3",
      "message": "build(deps): bump actions/stale from 9.0.0 to 11.0.0 (#7014)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7014",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/12bd6970b3320e1b40663a6e170c933fe02607ca"
    },
    {
      "sha": "4442f968aa",
      "message": "build(deps): bump uuid from 1.25.0 to 1.26.0 in /ffi in the minor-updates group across 1 directory (#7017)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7017",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4442f968aa9b72ec47109afe3909bbf87134bfce"
    },
    {
      "sha": "515a51cd04",
      "message": "build(deps): bump strum from 0.26.3 to 0.28.0 in /glide-core (#5428)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5428",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/515a51cd0466b35e7f450ad79e38d2ea7c988523"
    },
    {
      "sha": "9c5b0a3723",
      "message": "build(deps-dev): bump @types/node from 22.15.19 to 26.2.0 in /node/pm-and-types-tests/depend-on-glide-dependent (#6841)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6841",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9c5b0a3723bedad35b43ec8733ad5fcf7129ec27"
    },
    {
      "sha": "13aaef81e2",
      "message": "build(deps-dev): bump @types/node from 22.15.19 to 26.2.0 in /node/pm-and-types-tests/depend-on-glide-package (#6843)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6843",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/13aaef81e243a754cfbfa04bc8a24a1a5cd88cae"
    },
    {
      "sha": "3b7694544a",
      "message": "build(deps): bump actions/setup-python from 5.6.0 to 7.0.0 (#7051)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7051",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3b7694544a394fa8aaadd4da558b9eca980e8b2a"
    },
    {
      "sha": "0ebb54ad93",
      "message": "build(deps): bump the minor-updates group across 1 directory with 2 updates (#7074)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7074",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0ebb54ad93726840f8bfc60f5f2c144279621f59"
    },
    {
      "sha": "e9c99fcd5a",
      "message": "build(deps-dev): bump the patch-updates group across 1 directory with 2 updates (#7073)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7073",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e9c99fcd5a03e95a3509e82fb32d272f835e380f"
    },
    {
      "sha": "1c9f73ff05",
      "message": "build(deps): bump js-yaml from 4.3.1 to 4.3.2 in /node (#7029)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7029",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1c9f73ff057a1b9185a3d73b06c24bd5cf7779ec"
    },
    {
      "sha": "8490a67990",
      "message": "build(deps): bump uuid from 1.24.1 to 1.26.0 in /node/rust-client in the minor-updates group across 1 directory (#7019)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7019",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8490a67990538bb7ee16c741bf1de5cbd064033e"
    },
    {
      "sha": "f59374a458",
      "message": "build(deps): bump uuid from 1.24.0 to 1.26.0 in /python/glide-async in the minor-updates group across 1 directory (#7018)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7018",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f59374a458645eb38fb7850f5ceaeeb49c443e92"
    },
    {
      "sha": "fcd4d19057",
      "message": "build(deps): bump the patch-updates group across 1 directory with 4 updates (#7049)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7049",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fcd4d19057b74f031c7995ecdbb50cf461faa5c6"
    },
    {
      "sha": "845e5c569b",
      "message": "docs: remove unpublished pooling-and-scopes doc (#7065)",
      "date": "2026-09-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7065",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/845e5c569bd80aee878912397b029d8d0b6e500e"
    },
    {
      "sha": "b2c7d46093",
      "message": "chore(deps): bump valkey-glide from `f09b24d` to `1809c4d` (#563)",
      "date": "2026-09-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/563",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/b2c7d4609393536a41c13b260f0bbaa6aa6b7830"
    },
    {
      "sha": "0837ed603b",
      "message": "chore(deps): bump taiki-e/install-action from 2.87.2 to 2.87.8 in the patch-updates group (#562)",
      "date": "2026-09-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/562",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/0837ed603bbf42944f3baec0ec6a88d9e4ff5d9d"
    },
    {
      "sha": "a82ae84f79",
      "message": "ci: add `dependabot` `cargo` entry for Rust client (#7032)",
      "date": "2026-09-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7032",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a82ae84f79c12e80b292b27626deb4b9265b68a4"
    },
    {
      "sha": "2a88fc9eb2",
      "message": "fix(core): authenticate scoped connections as the IAM identity (#7022)",
      "date": "2026-09-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/7022",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2a88fc9eb28a8eb1169f570eab3a46bc154ca3e7"
    },
    {
      "sha": "0db97bee4e",
      "message": "ci(rust): add test matrix for the Rust client (#6989)",
      "date": "2026-09-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6989",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0db97bee4e551ed2c12ce8c589407d4cbbd2633c"
    },
    {
      "sha": "c8e9358f96",
      "message": "fix(core): honor blocking-command timeouts and discard poisoned scoped connections (#6978)",
      "date": "2026-09-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6978",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c8e9358f9691cf9340726336ade52311a55b4aeb"
    },
    {
      "sha": "62bf5fe3c8",
      "message": "refactor(lint): enable RCS0053 and consolidate response converters (#557)",
      "date": "2026-09-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/557",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/62bf5fe3c8117491c23081eb1d11d8b42abb0a28"
    },
    {
      "sha": "ea397e735a",
      "message": "chore(deps): bump valkey-glide from `5614711` to `ee59d05` (#561)",
      "date": "2026-09-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/561",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ea397e735a3a53d9b9efc37a2e3d3da9854015a4"
    },
    {
      "sha": "4b2474a615",
      "message": "chore(deps): bump the patch-updates group with 2 updates (#559)",
      "date": "2026-09-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/559",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4b2474a615e59167ca94a69028e0e67e3179926e"
    },
    {
      "sha": "50ceeee0eb",
      "message": "chore(deps): bump taiki-e/install-action from 2.86.7 to 2.87.2 in the minor-updates group (#560)",
      "date": "2026-09-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/560",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/50ceeee0eb6cddb33f47a0faa170c50e830118ae"
    },
    {
      "sha": "72554acf55",
      "message": "feat(core): add MGET client-side caching (#6807)",
      "date": "2026-09-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6807",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/72554acf5517812eff8a03881e90e06406789611"
    },
    {
      "sha": "427208e36e",
      "message": "Bump valkey-glide to 2.5.2 (#106)",
      "date": "2026-09-03",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/106",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/427208e36e8874173a376639c49a3e3017f716ea"
    },
    {
      "sha": "953b626972",
      "message": "CI: pin valkey-bundle to 9.1.3 and fix arrinsert modules tests for ValkeyJSON 1.0.3 (#6991)",
      "date": "2026-09-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6991",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/953b62697259bec5053dc655e3987790a973d09e"
    },
    {
      "sha": "7dce47242e",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#6957)",
      "date": "2026-09-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6957",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7dce47242e15c85466ad79698e75c5d4dbff0bd1"
    },
    {
      "sha": "80ae4fedd9",
      "message": "test(node): move protobuf encode/decode tests to internals #3947 (#6970)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6970",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/80ae4fedd9c797a70d2c5b531624f8cf950264df"
    },
    {
      "sha": "5e3107f684",
      "message": "build(deps-dev): bump browserslist from 4.28.2 to 4.28.8 in /node (#6974)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6974",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5e3107f684d067957ee94e9d24f1d94bced25da5"
    },
    {
      "sha": "f2f07b093c",
      "message": "build(deps): bump peter-evans/create-pull-request from 7.0.11 to 8.1.1 (#6952)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6952",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f2f07b093c94d6e96185df1b42f11e1e10e864d8"
    },
    {
      "sha": "c2ca18b561",
      "message": "build(deps): bump the minor-updates group in /glide-core with 3 updates (#6949)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6949",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c2ca18b561a8367eb879df76223da3aa810a6bf1"
    },
    {
      "sha": "eaf236d380",
      "message": "build(deps-dev): bump eslint-plugin-jsdoc from 63.0.13 to 64.2.1 (#6947)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6947",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/eaf236d380465c267880a41fe23781a2ee444b0a"
    },
    {
      "sha": "373a30c490",
      "message": "build(deps): bump gradle/actions/wrapper-validation from 6.2.0 to 6.3.0 in the minor-updates group across 1 directory (#6950)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6950",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/373a30c49018b00b40f5763fe8d96b447049bc01"
    },
    {
      "sha": "0fb7b54b09",
      "message": "build(deps-dev): bump eslint from 10.8.1 to 10.9.0 in the minor-updates group (#6946)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6946",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0fb7b54b093592a890548c2876b6acbe5397780d"
    },
    {
      "sha": "ecf96dd668",
      "message": "build(deps-dev): bump prettier-eslint from 17.1.1 to 17.1.2 in the patch-updates group (#6945)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6945",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ecf96dd6680d58a416e0c53b1724d33cbd3b507a"
    },
    {
      "sha": "b7f0cd099f",
      "message": "build(deps): bump log from 0.4.33 to 0.4.34 in /java in the patch-updates group (#6944)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6944",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b7f0cd099faa70ad2de3b6d3a7fc2c3ca3b13237"
    },
    {
      "sha": "463b6db3f0",
      "message": "chore(go): use proto.* helpers for optional protobuf assignments in config.go (#6858)",
      "date": "2026-09-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6858",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/463b6db3f000e9a7144773b8fd7a166935e56896"
    },
    {
      "sha": "8c652936ed",
      "message": "ci(rust): add `lint` job for Rust client and drop `rustfmt.toml` (#6972)",
      "date": "2026-09-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6972",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8c652936eda4bda5b1e361cc11e3f61bf2709658"
    },
    {
      "sha": "0d0419d04f",
      "message": "build(deps): bump actions/cache from 4.3.0 to 6.1.0 (#6953)",
      "date": "2026-08-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6953",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0d0419d04f92b0498a8f2965e4e97a0c87a2c169"
    },
    {
      "sha": "c191afa171",
      "message": "build(deps): bump actions/setup-java from 5.7.0 to 6.0.0 (#6954)",
      "date": "2026-08-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6954",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c191afa171475a660bbeb786271f23b28708a709"
    },
    {
      "sha": "d75c0003c6",
      "message": "build(deps): bump uuid from 1.24.1 to 1.25.0 in /ffi in the minor-updates group (#6955)",
      "date": "2026-08-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6955",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d75c0003c6f320935e4dcd385236f58146dbe6ee"
    },
    {
      "sha": "72ef9c4ef5",
      "message": "build(deps): bump pyo3 from 0.29.0 to 0.29.2 in /python/glide-async in the patch-updates group across 1 directory (#6956)",
      "date": "2026-08-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6956",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/72ef9c4ef511d59ee078a6b4e6561fe4dcc70714"
    },
    {
      "sha": "eca00ce2fe",
      "message": "feat(go): add AzAffinityAllNodes read strategy (#6927)",
      "date": "2026-08-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6927",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/eca00ce2fed859730207bac45557137e01fd89be"
    },
    {
      "sha": "894b458db6",
      "message": "chore(deps): bump valkey-glide from `0a88c16` to `5614711` (#554)",
      "date": "2026-08-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/554",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/894b458db646d1afcaf02d49ee14eab87d39dfde"
    },
    {
      "sha": "084046cf86",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#552)",
      "date": "2026-08-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/552",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/084046cf865ac7e7e6330994c5c2abb2fa1345d0"
    },
    {
      "sha": "b706fb0f4c",
      "message": "chore(deps): bump actions/setup-java from 5.7.0 to 6.0.0 (#553)",
      "date": "2026-08-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/553",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/b706fb0f4c262998c928a639453aea59fa06c19a"
    },
    {
      "sha": "5614711abe",
      "message": "chore(rust): Cargo.lock dashmap cleanup (#6914)",
      "date": "2026-08-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6914",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5614711abee69bc7e77b1bed79bc68259f7784f1"
    },
    {
      "sha": "0b86d579dc",
      "message": "feat(config): add mTLS (mutual TLS) client certificate support (#321)",
      "date": "2026-08-28",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/321",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/0b86d579dc28eb02a9f968a62aeb5159ffe29c14"
    },
    {
      "sha": "d4df273ba0",
      "message": "fix(go): allow ScopedConnection on pool-borrowed Client (#6814)",
      "date": "2026-08-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6814",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d4df273ba0d8dcc7016e7a37968d3fdb4c9e9ebd"
    },
    {
      "sha": "3c1734974c",
      "message": "perf(go): drop get_response_type_string FFI call from response type checks (#6899)",
      "date": "2026-08-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6899",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3c1734974cc2cb11f174ec96922c1f6ae4d6a591"
    },
    {
      "sha": "0e02ff9730",
      "message": "fix(core): Validate client library names (#6891)",
      "date": "2026-08-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6891",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0e02ff9730172ec791d62aba4430b9326cc00220"
    },
    {
      "sha": "4ba33c8d36",
      "message": "Update submodule glide core (#325)",
      "date": "2026-08-27",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/325",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/4ba33c8d36719637be828ca05d56435bfd0c43fc"
    },
    {
      "sha": "aeb3b45e19",
      "message": "Bump xunit.v3 from 3.2.2 to 4.0.0 (#541)",
      "date": "2026-08-25",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/541",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/aeb3b45e1936e73265a96a001d44bdf78add1944"
    },
    {
      "sha": "d3feeaaf08",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#6851)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6851",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d3feeaaf08e0cb4b8eff17ea7df1ddbc6e6d0c73"
    },
    {
      "sha": "5bc7a281d4",
      "message": "build(deps-dev): bump @eslint/js from 9.39.4 to 10.0.1 (#5329)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5329",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5bc7a281d4f7eaa39a78a8900754007d03540426"
    },
    {
      "sha": "5bc7a281d4",
      "message": "build(deps-dev): bump @eslint/js from 9.39.4 to 10.0.1 (#5329)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5329",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5bc7a281d4f7eaa39a78a8900754007d03540426"
    },
    {
      "sha": "bfd77bec7d",
      "message": "build(deps): bump actions/setup-java from 4.8.0 to 5.7.0 (#6852)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6852",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bfd77bec7d94a9cdcb8a7f2bdca4baa76056083e"
    },
    {
      "sha": "bec02e98c3",
      "message": "build(deps): bump actions/checkout from 5.0.1 to 7.0.1 (#6854)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6854",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bec02e98c36310dbf38b2a7d936f8d14d09443ca"
    },
    {
      "sha": "6384ffdbe8",
      "message": "build(deps): bump the patch-updates group across 1 directory with 12 updates (#6847)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6847",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6384ffdbe8b3d84b5f7fad000e6df8435ee882c6"
    },
    {
      "sha": "39bbceaa4b",
      "message": "cherry-pick: fix(core) buffer pending requests for all recovery paths (#6770)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6770",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/39bbceaa4b1805103e310f92fb5feb99beb45a15"
    },
    {
      "sha": "39bbceaa4b",
      "message": "cherry-pick: fix(core) buffer pending requests for all recovery paths (#6770)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6770",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/39bbceaa4b1805103e310f92fb5feb99beb45a15"
    },
    {
      "sha": "531defee18",
      "message": "build(deps): bump actions/setup-node from 5.0.0 to 7.0.0 (#6853)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6853",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/531defee189cabd3f891c395ecf73f4fb4163def"
    },
    {
      "sha": "5aaac35104",
      "message": "build(deps): bump dashmap from 5.5.3 to 6.2.1 in /glide-core (#6848)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6848",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5aaac35104bf1a77f9ac24ca103c3f938e5f8165"
    },
    {
      "sha": "65bb547c3b",
      "message": "build(deps): bump serial_test from 3.5.0 to 4.0.1 in /glide-core (#6849)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6849",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/65bb547c3b143a2ed2d83fd8862bc94560a42645"
    },
    {
      "sha": "b8c29f62d9",
      "message": "build(deps-dev): bump prettier from 3.9.5 to 3.9.6 in the patch-updates group (#6832)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6832",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b8c29f62d9fa5318d78654bf084bd0c85ec51840"
    },
    {
      "sha": "aa41f0a12f",
      "message": "build(deps): bump uuid from 1.24.0 to 1.24.1 in /ffi in the patch-updates group (#6835)",
      "date": "2026-08-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6835",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aa41f0a12fa703dd24657f57c40b2cec64a961b3"
    },
    {
      "sha": "5b62f1a9df",
      "message": "feat(php): implement CONFIG command with routing for cluster (#320)",
      "date": "2026-08-25",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/320",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/5b62f1a9df2559b1c3d51c0814f0a81ed9d4e421"
    },
    {
      "sha": "32d8333525",
      "message": "Bump xunit.runner.visualstudio from 3.0.2 to 4.0.0 (#540)",
      "date": "2026-08-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/540",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/32d83335252526562d026d222914128780f3b52a"
    },
    {
      "sha": "717aa3aa19",
      "message": "chore(deps): bump the patch-updates group with 2 updates (#542)",
      "date": "2026-08-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/542",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/717aa3aa192fe85740ac56cd3a8dce3886ad1469"
    },
    {
      "sha": "1afa0115b9",
      "message": "chore(deps): bump taiki-e/install-action from 2.85.11 to 2.86.2 in the minor-updates group (#543)",
      "date": "2026-08-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/543",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/1afa0115b974ef7b5f6fc1a23c85cd65ac651ccd"
    },
    {
      "sha": "65cb35ee4a",
      "message": "chore(deps): bump astral-sh/setup-uv from 9.0.0 to 10.0.1 (#544)",
      "date": "2026-08-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/544",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/65cb35ee4a931c4c466f3e32df46ce2a2a6702e0"
    },
    {
      "sha": "ad1954e688",
      "message": "chore(deps): bump valkey-glide from `645396a` to `0a88c16` (#545)",
      "date": "2026-08-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/545",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ad1954e6881b4b4f605c9e3ad6408b9a266d9bda"
    },
    {
      "sha": "15b56cadc0",
      "message": "refactor(stream): re-enable GLIDE-native interfaces for remaining stream commands (#530)",
      "date": "2026-08-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/530",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/15b56cadc0e77c9f1a2ca4d4b35f6d0d313eabdf"
    },
    {
      "sha": "15fb2d85eb",
      "message": "Add AZ Affinity All Nodes read strategy documentation (#323)",
      "date": "2026-08-24",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/323",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/15fb2d85ebaca5c2c00172207c9336b1d93fefb4"
    },
    {
      "sha": "7d61630b07",
      "message": "ci: fix semgrep blocking findings (#6661)",
      "date": "2026-08-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6661",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7d61630b076946608e2c87567905df6b33eba0d8"
    },
    {
      "sha": "0a88c1607a",
      "message": "build(deps): bump serial_test from 3.5.0 to 4.0.1 in /ffi (#6698)",
      "date": "2026-08-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6698",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0a88c1607a150d960cde2fff0fa7780ebd3536ef"
    },
    {
      "sha": "af52e3dca7",
      "message": "Bump valkey-glide to 2.4.2",
      "date": "2026-08-20",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/104",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/af52e3dca7b974f5a422a76b1492fe56ee75dd86"
    },
    {
      "sha": "bc1f631a01",
      "message": "fix(go): use GoStringN for one-copy FFI string conversion (#6752)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6752",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bc1f631a010ad6c5bd5932f0f65903aed8e57628"
    },
    {
      "sha": "231c192dc8",
      "message": "build(deps-dev): bump @napi-rs/cli from 2.18.4 to 3.8.3 in /node (#6694)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6694",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/231c192dc89702a3c0c1dfbab52f66ff4f8efa3e"
    },
    {
      "sha": "12f44a7feb",
      "message": "build(deps): bump the minor-updates group across 1 directory with 5 updates (#6697)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6697",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/12f44a7feb0b928411176a474c5c17a58567bacb"
    },
    {
      "sha": "037e992cf0",
      "message": "build(deps-dev): bump the minor-updates group across 1 directory with 2 updates (#6742)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6742",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/037e992cf028506d0a87173f1b2484514205e6a0"
    },
    {
      "sha": "e265dca4df",
      "message": "Updated attribution files for commit 6bba71368a3a837b03254028008a21da1e281e36 (#6705)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6705",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e265dca4df4e74f560f4112ead109b787bef9175"
    },
    {
      "sha": "68de636ba5",
      "message": "build(deps): bump dashmap from 5.5.3 to 6.1.0 in /ffi (#6696)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6696",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/68de636ba5466fae887e4c7329648a6025305709"
    },
    {
      "sha": "99f82ecd92",
      "message": "build(deps): bump serial_test from 3.5.0 to 4.0.1 in /glide-core/redis-rs (#6637)",
      "date": "2026-08-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6637",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/99f82ecd92c637955621dbbdabb80efa12f34548"
    },
    {
      "sha": "c2304cf716",
      "message": "fix(deps): cargo update (#535)",
      "date": "2026-08-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/535",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/c2304cf7163f57cf69f6f14d0dba27e8c2751291"
    },
    {
      "sha": "2f33a7ebdf",
      "message": "fix(perf): build GlideString hex-dump Str lazily, not on every construction (#522)",
      "date": "2026-08-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/522",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/2f33a7ebdf090055b98553bde45438c28c8c0b87"
    },
    {
      "sha": "cb902a7436",
      "message": "fix(deps): bump `h2` to `0.4.18` (#534)",
      "date": "2026-08-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/534",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/cb902a7436c52321e32bfffc855e0262062abd25"
    },
    {
      "sha": "6bba71368a",
      "message": "[Python] Add `AZ_AFFINITY_ALL_NODES` read policy (#6721)",
      "date": "2026-08-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6721",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6bba71368a3a837b03254028008a21da1e281e36"
    },
    {
      "sha": "e5d50c8693",
      "message": "docs(csharp): add mTLS examples to TLS page (#313)",
      "date": "2026-08-19",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/313",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/e5d50c86938a832fd28858287ef8c20ea9db5d00"
    },
    {
      "sha": "bcb1c106cd",
      "message": "feat(php): Implement lolwut command (#314)",
      "date": "2026-08-19",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/314",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/bcb1c106cdd83ea769844c56c985fd1216da9942"
    },
    {
      "sha": "15925e41db",
      "message": "feat(php): implement LASTSAVE command (#315)",
      "date": "2026-08-19",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/315",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/15925e41db6859e325fa233451bf7b50a428be23"
    },
    {
      "sha": "2e52a6f716",
      "message": "Bump version to 2.0.0 (#103)",
      "date": "2026-08-18",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/103",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/2e52a6f716c7de2e724f85637a712029550f8ffd"
    },
    {
      "sha": "f6678c9b49",
      "message": "Pin action versions, scope permissions, and remove dead workflow (#102)",
      "date": "2026-08-18",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/102",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/f6678c9b4980f24d978dbba2f5a6da28ffb2a4fd"
    },
    {
      "sha": "1c5ce0beaf",
      "message": "build(deps): bump the patch-updates group across 1 directory with 3 updates (#6564)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6564",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1c5ce0beafc0fea3aa6a2a989927d90a7446219d"
    },
    {
      "sha": "90d54539ea",
      "message": "build(deps): bump the minor-updates group across 1 directory with 6 updates (#6691)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6691",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/90d54539eadc6a05b4ad5d280e9fc532448648e9"
    },
    {
      "sha": "484861310b",
      "message": "build(deps): bump gradle/actions/wrapper-validation from 4.4.3 to 6.2.0 (#6512)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6512",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/484861310b30638400c32653e5ed1ce6110612d1"
    },
    {
      "sha": "d6623c75a6",
      "message": "build(deps-dev): bump ts-jest from 29.4.11 to 29.4.12 in /node in the patch-updates group across 1 directory (#6692)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6692",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d6623c75a6c1c058670d5e8b00a39a0322c70f79"
    },
    {
      "sha": "97ead34198",
      "message": "build(deps): bump uuid from 1.23.1 to 1.24.0 in /python/glide-async in the minor-updates group across 1 directory (#6695)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6695",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/97ead341985597b6320b6080a6da4792e3f2c1f1"
    },
    {
      "sha": "e06b17b1e1",
      "message": "build(deps): bump pyo3 from 0.29.0 to 0.29.2 in /python/glide-shared in the patch-updates group across 1 directory (#6743)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6743",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e06b17b1e1f89e44bb12ce51f34a08dcd5f647d4"
    },
    {
      "sha": "ced77acc2f",
      "message": "build(deps): bump the patch-updates group across 1 directory with 3 updates (#6570)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6570",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ced77acc2f48db2ddaeaff42111fa9ae098288b4"
    },
    {
      "sha": "5a00e9b622",
      "message": "build(deps): bump tokio from 1.52.3 to 1.53.1 in /glide-core/telemetry in the minor-updates group across 1 directory (#6572)",
      "date": "2026-08-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6572",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5a00e9b622950e55ab08d733ec2ac0342b4c7bfb"
    },
    {
      "sha": "ec1c45040c",
      "message": "chore(deps): Bump actions/checkout from 4.3.1 to 7.0.1 (#281)",
      "date": "2026-08-18",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/281",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/ec1c45040c5d6b1f8846f3301f742614aa6bf07d"
    },
    {
      "sha": "e667fce8d7",
      "message": "chore(deps): Bump actions/cache from 4.3.0 to 6.1.0 (#280)",
      "date": "2026-08-18",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/280",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/e667fce8d71e2a2ef22075d9ac907b2a01e865a7"
    },
    {
      "sha": "5a40ed074c",
      "message": "chore(deps): Bump actions/upload-artifact from 4.6.2 to 7.0.1 (#279)",
      "date": "2026-08-18",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/279",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/5a40ed074c120513632a4e138ec793e665286550"
    },
    {
      "sha": "8a73609d5d",
      "message": "chore(deps): Bump the minor-updates group with 2 updates (#278)",
      "date": "2026-08-18",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/278",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/8a73609d5d2ea0800bfd322e7b1bfca28803b9f8"
    },
    {
      "sha": "65174c951d",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#6779)",
      "date": "2026-08-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6779",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/65174c951d4210de11de4382bfc69dc99181bcfa"
    },
    {
      "sha": "dc52d02778",
      "message": "build(deps-dev): bump the minor-updates group across 1 directory with 2 updates (#6776)",
      "date": "2026-08-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6776",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/dc52d027784dafbfff4d05cc6304840913bfb2a7"
    },
    {
      "sha": "4058b9ea9c",
      "message": "build(deps): bump the patch-updates group in /glide-core/redis-rs with 3 updates (#6778)",
      "date": "2026-08-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6778",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4058b9ea9cf2cd25c4c58c8d759bd5dff7bf7ce0"
    },
    {
      "sha": "2aea54128b",
      "message": "chore(deps): bump valkey-glide from `98f0d6c` to `9a268ea` (#529)",
      "date": "2026-08-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/529",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/2aea54128b118223dc4f3299954613253a0f9b57"
    },
    {
      "sha": "85ec4c3919",
      "message": "chore(deps): bump go-task/setup-task from 2.1.0 to 2.2.0 in the minor-updates group (#528)",
      "date": "2026-08-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/528",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/85ec4c391909f2f5a8ac722c12b501fce50a1d5c"
    },
    {
      "sha": "21d734bc4b",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#527)",
      "date": "2026-08-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/527",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/21d734bc4b8c4ba840d6b7e0e9540c331de42f40"
    },
    {
      "sha": "6cb5a7cb43",
      "message": "docs: update Ruby documentation for release 1.0 (#319)",
      "date": "2026-08-14",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/319",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/6cb5a7cb4325033498252dd042b10b73d2c66b5f"
    },
    {
      "sha": "9113b0469f",
      "message": "feat(php): implement CLIENT TRACKINGINFO command (#293)",
      "date": "2026-08-13",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/293",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/9113b0469f30a0147f1de999380ff299f485fb17"
    },
    {
      "sha": "8dd6c14d04",
      "message": "Add `CLIENT KILL` command support (#510)",
      "date": "2026-08-12",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/510",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8dd6c14d04b6efafd2bf286da09598a32ecd11e3"
    },
    {
      "sha": "c624b7e539",
      "message": "build(deps): bump brace-expansion in /node (#6726)",
      "date": "2026-08-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6726",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c624b7e53946fd668e8171a88c0421a9b5031e96"
    },
    {
      "sha": "fd6ca5d4a1",
      "message": "build(deps): bump the patch-updates group in /glide-core/redis-rs with 2 updates (#6745)",
      "date": "2026-08-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6745",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fd6ca5d4a1ab8338619b28894052b2298ccfed63"
    },
    {
      "sha": "8a041e431a",
      "message": "build(deps): bump the npm_and_yarn group across 2 directories with 2 updates (#6727)",
      "date": "2026-08-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6727",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8a041e431ac5958f81a4c6f46349f14e295bb535"
    },
    {
      "sha": "da2b3d34f1",
      "message": "style: enforce IDE0090 and use var for simplifiable new expressions (#521)",
      "date": "2026-08-12",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/521",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/da2b3d34f17f1d90d60a04917522ce1d7d2fd649"
    },
    {
      "sha": "18fcf20481",
      "message": "chore(deps): bump actions/setup-java from 5.6.0 to 5.7.0 in the minor-updates group (#517)",
      "date": "2026-08-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/517",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/18fcf204819956cb9a3b4828cbfb7265ef7e5103"
    },
    {
      "sha": "92ca2edb8f",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#516)",
      "date": "2026-08-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/516",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/92ca2edb8f88059d9bfa2bf0453b4a919413770c"
    },
    {
      "sha": "de246e7045",
      "message": "chore(deps): bump valkey-glide from `cf3d56f` to `98f0d6c` (#518)",
      "date": "2026-08-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/518",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/de246e7045013c3548705653b752cee15cdefbde"
    },
    {
      "sha": "2e16fb453a",
      "message": "Bump the patch-updates group with 1 update (#515)",
      "date": "2026-08-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/515",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/2e16fb453afa8af333ba6bea7dc5fe37752bae43"
    },
    {
      "sha": "5885031976",
      "message": "Implement LATENCY HISTORY, LATEST, and RESET commands (#283)",
      "date": "2026-08-08",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/283",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/5885031976698d001dda26af0689765e08005ba6"
    },
    {
      "sha": "4c90d80b2a",
      "message": "fix: make TimeoutWatchdog singleton fork-safe (#6716)",
      "date": "2026-08-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6716",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4c90d80b2a45a441bc62f5fd3d2bfaea15be7759"
    },
    {
      "sha": "d81c8caef3",
      "message": "ci: raise file descriptor limit for pool tests (#6717)",
      "date": "2026-08-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6717",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d81c8caef3a56a7fc5696feda52f350ba0d3730d"
    },
    {
      "sha": "645396a8e4",
      "message": "feat(glide-core): route CLIENT KILL to all nodes (#6709)",
      "date": "2026-08-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6709",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/645396a8e4008e1d82686e8a2c0d1062179bc7f6"
    },
    {
      "sha": "cb6f3d55a4",
      "message": "feat(config): Add mutual TLS (mTLS) client certificate support (#500)",
      "date": "2026-08-06",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/500",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/cb6f3d55a4963a8e0fb1de459530ff5326e7ccc3"
    },
    {
      "sha": "ce37641486",
      "message": "Implement MEMORY DOCTOR, MALLOC-STATS, PURGE, and STATS commands (#285)",
      "date": "2026-08-06",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/285",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/ce37641486987e02f2975ee513085a71dfc99e60"
    },
    {
      "sha": "4fa1bb064d",
      "message": "Add automated Maven Central publishing to release workflow (#100)",
      "date": "2026-08-05",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/100",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/4fa1bb064d055fbb04e8a7b8cc73fe4233d7ff7b"
    },
    {
      "sha": "7080d47fc1",
      "message": "fix(python): make async pipe transport fork-safe (#6679)",
      "date": "2026-08-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6679",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7080d47fc1c257420aa0032d12d168dea75efc46"
    },
    {
      "sha": "0988bde808",
      "message": "chore(dev): improve dev tooling \u2014 check-todos PR validation, Python lint/format (#503)",
      "date": "2026-08-05",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/503",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/0988bde80805aa6a112e3aa4d17ce45ae19600d8"
    },
    {
      "sha": "3a06cf0750",
      "message": "Upgrade to Spring Boot 4.1 (#99)",
      "date": "2026-08-04",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/99",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/3a06cf0750368b49dcb4ef323213840371b91fa9"
    },
    {
      "sha": "181876bbe6",
      "message": "chore(deps): bump taiki-e/install-action from 2.84.0 to 2.85.2 in the minor-updates group (#506)",
      "date": "2026-08-04",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/506",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/181876bbe6b1bce24bd61f2c34ba437f45ca121a"
    },
    {
      "sha": "fa4dd656c0",
      "message": "chore(deps): bump actions/setup-python from 6.3.0 to 7.0.0 (#507)",
      "date": "2026-08-04",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/507",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/fa4dd656c0b7f32a17b8b77abcfd6cc3a173b2b3"
    },
    {
      "sha": "0190469692",
      "message": "chore(deps): bump tokio from 1.53.0 to 1.53.1 in /rust in the patch-updates group (#504)",
      "date": "2026-08-04",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/504",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/0190469692cb87e2b53ed2b89bc501217eabca31"
    },
    {
      "sha": "b3df3446f6",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#505)",
      "date": "2026-08-04",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/505",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/b3df3446f60da6a3d0886e3a424b28f958e46f2c"
    },
    {
      "sha": "7c059a9a70",
      "message": "Fix flaky TestClientPause integration tests (#508)",
      "date": "2026-08-04",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/508",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7c059a9a70157f4b366f1644b435278af25e802d"
    },
    {
      "sha": "bf93881b8e",
      "message": "Valkey-Glide fix ort workflow to prevent stale ORT PRs (#6552)",
      "date": "2026-07-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6552",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bf93881b8e8597b5c473a603959c24f9c555a8a1"
    },
    {
      "sha": "bf93881b8e",
      "message": "Valkey-Glide fix ort workflow to prevent stale ORT PRs (#6552)",
      "date": "2026-07-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6552",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bf93881b8e8597b5c473a603959c24f9c555a8a1"
    },
    {
      "sha": "3ce4ed2f34",
      "message": "fix(client): GetServers() throws FormatException on DNS hostnames (#497)",
      "date": "2026-07-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/497",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/3ce4ed2f3410926c5da07ece9e30105211706f9b"
    },
    {
      "sha": "292bee8521",
      "message": "Consolidate redundant command implementations into BaseClient (#498)",
      "date": "2026-07-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/498",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/292bee85215b2833c390662043f2b881228b6cb5"
    },
    {
      "sha": "1adddc712c",
      "message": "dev(clean): Fix labels, add `address_resolver` clarification, xUnit1051 (#489)",
      "date": "2026-07-31",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/489",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/1adddc712cddf6d2e0499af0c5097241980f58ab"
    },
    {
      "sha": "c0842b0797",
      "message": "build(deps): bump tokio from 1.52.3 to 1.53.1 in /java in the minor-updates group across 1 directory (#6567)",
      "date": "2026-07-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6567",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c0842b07978261b09318e2f5fb44f978974e00cf"
    },
    {
      "sha": "cf3d56f080",
      "message": "feat(utils): support cluster-announce-hostname in cluster_manager.py (#6667)",
      "date": "2026-07-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6667",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cf3d56f08075dec7f6bab38395a6d85050b493bb"
    },
    {
      "sha": "0b60899f44",
      "message": "build(deps-dev): bump lint-staged from 17.0.8 to 17.2.0 in /node in the minor-updates group across 1 directory (#6563)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6563",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0b60899f442f48439be489bdd129647929322f65"
    },
    {
      "sha": "d7813de0e6",
      "message": "build(deps): bump bytes from 1.12.0 to 1.12.1 in /python/glide-async in the patch-updates group across 1 directory (#6569)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6569",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d7813de0e676eb1301a18fe279197c70de77ca23"
    },
    {
      "sha": "945c4d25e7",
      "message": "Updated attribution files for commit 08c4a5e1fdbd26ba6b35b406ac3f86deead20a77 (#6644)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6644",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/945c4d25e7e1b4eef71b3d4762164fe7466a294d"
    },
    {
      "sha": "4757797a6d",
      "message": "build(deps): bump the minor-updates group across 1 directory with 3 updates (#6575)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6575",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4757797a6d5f176ce105d364f8c4b3acbd56f7fd"
    },
    {
      "sha": "e8bbb805a6",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#6614)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6614",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e8bbb805a6724f4f8f36384290f5fa986e70c291"
    },
    {
      "sha": "f8348b06f6",
      "message": "build(deps): bump rustls-pki-types from 1.15.0 to 1.15.1 in /glide-core/redis-rs in the patch-updates group (#6636)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6636",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f8348b06f6c3b6e62619744d376ec685d7e83288"
    },
    {
      "sha": "c0e1ab60fb",
      "message": "feat(core): buffer pending requests during cluster reconnect with bounded recovery queue (#6640)",
      "date": "2026-07-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6640",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c0e1ab60fb5785b355a87a938e9baebd1bf98dce"
    },
    {
      "sha": "b2c4a6f766",
      "message": "chore: Triage and clean up TODO comments (#473)",
      "date": "2026-07-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/473",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/b2c4a6f766c09964494ae2dd205e8bc455a786ec"
    },
    {
      "sha": "08c4a5e1fd",
      "message": "ci: remove Python 3.13t from test matrix (pyo3 0.29 requires 3.14t+ for free-threaded builds) (#6647)",
      "date": "2026-07-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6647",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/08c4a5e1fdbd26ba6b35b406ac3f86deead20a77"
    },
    {
      "sha": "a738816418",
      "message": "Apply spring-javaformat to GLIDE classes (#98)",
      "date": "2026-07-27",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/98",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/a73881641828f769a28c3464385c2ba966c54fc3"
    },
    {
      "sha": "9e93e419d7",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#477)",
      "date": "2026-07-27",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/477",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/9e93e419d728dc7fe229838623726b8195f957b2"
    },
    {
      "sha": "4250cb61c1",
      "message": "chore(deps): bump taiki-e/install-action from 2.83.2 to 2.84.0 in the minor-updates group (#478)",
      "date": "2026-07-27",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/478",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4250cb61c19b8add5d9017200f079a370380cdac"
    },
    {
      "sha": "ff9bfc488c",
      "message": "chore(deps): bump actions/setup-python from 6.3.0 to 7.0.0 (#479)",
      "date": "2026-07-27",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/479",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ff9bfc488ccfe8374e2d1c89a12a04607ea66bf7"
    },
    {
      "sha": "ff45f1d26c",
      "message": "chore(deps): bump valkey-glide from `7467f00` to `6d9fae2` (#482)",
      "date": "2026-07-27",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/482",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ff45f1d26c5b2b5ef77e05d53c30263f1c0d317f"
    },
    {
      "sha": "e2721fe430",
      "message": "chore(deps): bump actions/setup-dotnet from 5.4.0 to 6.0.0 (#480)",
      "date": "2026-07-27",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/480",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/e2721fe430a9786344c987bf4357187d685313a3"
    },
    {
      "sha": "8d9be73163",
      "message": "chore(deps): bump tokio from 1.52.3 to 1.53.0 in /rust in the minor-updates group (#481)",
      "date": "2026-07-27",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/481",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8d9be73163a4c303131d8a8eb71bb62ab504ebd3"
    },
    {
      "sha": "6d9fae25ae",
      "message": "Updated attribution files for commit b8dc624ce2fe68cf21dbdb3247fadee8ededcbe4 (#6599)",
      "date": "2026-07-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6599",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6d9fae25aef473cbfbdc253c0475d5499c959d1b"
    },
    {
      "sha": "8a3bb2b8c1",
      "message": "Upgrade to Spring Boot 4 / Spring Framework 7 (#95)",
      "date": "2026-07-24",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/95",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/8a3bb2b8c15bc57d8cb695ce5ed7acae5c9c6b69"
    },
    {
      "sha": "b8dc624ce2",
      "message": "build(deps): bump the patch-updates group across 1 directory with 9 updates (#6590)",
      "date": "2026-07-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6590",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b8dc624ce2fe68cf21dbdb3247fadee8ededcbe4"
    },
    {
      "sha": "1b7f532a64",
      "message": "build(deps): bump the patch-updates group across 1 directory with 4 updates (#6598)",
      "date": "2026-07-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6598",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1b7f532a648ba575b7afda6c3627e650c6001f1a"
    },
    {
      "sha": "fe2b175c7d",
      "message": "build(deps-dev): bump linkify-it from 5.0.1 to 5.0.2 in /node (#6597)",
      "date": "2026-07-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6597",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fe2b175c7d5182aea1743fdce65ce0a6a3a19512"
    },
    {
      "sha": "e02fb98e54",
      "message": "chore(deps): bump actions/setup-java from 5.5.0 to 5.6.0 in the minor-updates group (#471)",
      "date": "2026-07-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/471",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/e02fb98e5411aa2877465874a53dc3fc66d7fd5f"
    },
    {
      "sha": "7fa25b664e",
      "message": "chore: code cleanup following new command PRs (#436\u2013#457) (#464)",
      "date": "2026-07-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/464",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7fa25b664e5ed6b419202d8a6d2d007ae356a6a0"
    },
    {
      "sha": "b3b4a3f51f",
      "message": "ci(node): install exact release_version in RC test, not dist-tag (#6594)",
      "date": "2026-07-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6594",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b3b4a3f51f4dcad797a375b2eae8ecb44e1990f0"
    },
    {
      "sha": "c9b4d0a6d9",
      "message": "CI: exempt Task and Feature labels from stale workflow auto-close (#6591)",
      "date": "2026-07-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6591",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c9b4d0a6d953b020568438863dff1bd25fbbd17f"
    },
    {
      "sha": "05e98f0d11",
      "message": "build(deps): bump tokio from 1.52.3 to 1.53.0 in /benchmarks/rust in the minor-updates group (#6576)",
      "date": "2026-07-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6576",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/05e98f0d110489f7721db2ac2567c8ce557af034"
    },
    {
      "sha": "7467f00cc6",
      "message": "build(deps): bump tokio from 1.52.3 to 1.53.1 in /glide-core/redis-rs in the minor-updates group across 1 directory (#6578)",
      "date": "2026-07-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6578",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7467f00cc63234aa499b5e27def532552f7fe00d"
    },
    {
      "sha": "7c29d56fa6",
      "message": "build(deps-dev): bump brace-expansion from 5.0.6 to 5.0.7 (#6588)",
      "date": "2026-07-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6588",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7c29d56fa6936bd49e8e4cf8ce02b2dd29f48b1c"
    },
    {
      "sha": "7f910133c2",
      "message": "build(deps-dev): bump brace-expansion from 1.1.15 to 1.1.16 in /node/rust-client in the npm_and_yarn group across 1 directory (#6589)",
      "date": "2026-07-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6589",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7f910133c2472c7c60da4fe0ed9baef450259ecd"
    },
    {
      "sha": "353274ee82",
      "message": "Fix native panic for setex psetex and setnx commands (#6551)",
      "date": "2026-07-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6551",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/353274ee82fa0920b39d2cfe7d86a4735c969ea3"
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
      "sha": "bac60d2fb0",
      "message": "ci(fix): dependabot gitsubmodule cooldown crash (#463)",
      "date": "2026-07-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/463",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/bac60d2fb0fbed29402e664e99c4523199761bb4"
    },
    {
      "sha": "d5c20bb2e6",
      "message": "Fix flaky `TestClientPauseWrite_ReadsNotPaused` test (#468)",
      "date": "2026-07-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/468",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d5c20bb2e6d7339d7b4b824ca2dc590e383102ce"
    },
    {
      "sha": "054f9eded9",
      "message": "chore(deps): bump taiki-e/install-action from 2.82.11 to 2.83.2 in the minor-updates group (#461)",
      "date": "2026-07-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/461",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/054f9eded923bbb27eda6b44178eb47a22215668"
    },
    {
      "sha": "a38ce5a3cf",
      "message": "feat(go): expose inflightRequestsLimit configuration (#6580)",
      "date": "2026-07-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6580",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a38ce5a3cf410994cd2f4ba0208c1f6e68e9c7f2"
    },
    {
      "sha": "35eb5d20cc",
      "message": "Remove Windows from standard CI profile (#465)",
      "date": "2026-07-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/465",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/35eb5d20ccef38f86790750e24e01619b3752661"
    },
    {
      "sha": "caccdcdda5",
      "message": "docs(go): add inflightRequestsLimit support for Go (#270)",
      "date": "2026-07-20",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/270",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/caccdcdda55ed7bf2ee76c8a8391b2aca100df8f"
    },
    {
      "sha": "e44efa3a61",
      "message": "docs: add cluster-mode tuning guidance to circuit breaker guide (#268)",
      "date": "2026-07-20",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/268",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/e44efa3a61f54242aa2ff75b439f848418c711f0"
    },
    {
      "sha": "f420e79ad0",
      "message": "Updated attribution files for commit 841d6cfc5428387984c05cda5abeb567abb10a7b (#6281)",
      "date": "2026-07-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6281",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f420e79ad032a8f91c92a9f00d58dcd74c07a8d9"
    },
    {
      "sha": "f420e79ad0",
      "message": "Updated attribution files for commit 841d6cfc5428387984c05cda5abeb567abb10a7b (#6281)",
      "date": "2026-07-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6281",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f420e79ad032a8f91c92a9f00d58dcd74c07a8d9"
    },
    {
      "sha": "7d5042a214",
      "message": "fix: free command results to prevent memory leak (#163)",
      "date": "2026-07-17",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/163",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/7d5042a2147f22491838a401180241b803a77777"
    },
    {
      "sha": "7d5042a214",
      "message": "fix: free command results to prevent memory leak (#163)",
      "date": "2026-07-17",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/163",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/7d5042a2147f22491838a401180241b803a77777"
    },
    {
      "sha": "9f9bcbb4a9",
      "message": "Python: restore BaseClient.__aenter__ return type to Self (#6533)",
      "date": "2026-07-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6533",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9f9bcbb4a9d53c46f994794f6be3c1e8b168da35"
    },
    {
      "sha": "a20ff9046d",
      "message": "chore(deps): bump taiki-e/install-action from 2.82.9 to 2.82.11 in the patch-updates group (#458)",
      "date": "2026-07-15",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/458",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/a20ff9046dffe48cb7320018cd3f26e6d3fea635"
    },
    {
      "sha": "af7b51d4db",
      "message": "chore(deps): bump the minor-updates group with 3 updates (#459)",
      "date": "2026-07-15",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/459",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/af7b51d4db5f2edbe3114b748e19122561af1840"
    },
    {
      "sha": "dfed76c103",
      "message": "Add`dependabot` submodule updates (#450)",
      "date": "2026-07-15",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/450",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/dfed76c1039ff66e70582e4ad8ebeae45ec1d105"
    },
    {
      "sha": "8763372faf",
      "message": "Add `MIGRATE` command support (#447)",
      "date": "2026-07-15",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/447",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8763372faf02e644edb4799fac035e2930146bf6"
    },
    {
      "sha": "e70873a6dc",
      "message": "Add `serverAssisted` client-side caching config and `CLIENT TRACKINGINFO` command (#451)",
      "date": "2026-07-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/451",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/e70873a6dcc924a821cbe922c93c2b6b122cca20"
    },
    {
      "sha": "8aed0eea92",
      "message": "chore(deps): bump lycheeverse/lychee-action from 2.8.0 to 2.9.0 in the minor-updates group (#448)",
      "date": "2026-07-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/448",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8aed0eea920ea1c5a884710f79a60189951cf61f"
    },
    {
      "sha": "781c94855c",
      "message": "git: ignore kiro and vscode folders (#159)",
      "date": "2026-07-14",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/159",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/781c94855c155c959d7f000a8c4a1c8b76deafab"
    },
    {
      "sha": "8487910895",
      "message": "docs: update security reference to org level (#158)",
      "date": "2026-07-14",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/158",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/8487910895e49d3e32e720285539b238149d2cdc"
    },
    {
      "sha": "80cf1194b6",
      "message": "build(deps-dev): bump shx from 0.3.4 to 0.4.0 in /node in the minor-updates group (#6500)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6500",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/80cf1194b6c80216b7dbd1f825bbe33af5682ffc"
    },
    {
      "sha": "5e86989b83",
      "message": "build(deps): bump the patch-updates group in /glide-core with 3 updates (#6508)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6508",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5e86989b83687f3d382f7e0ebec6f4e25a6e3b5e"
    },
    {
      "sha": "c05bff7f03",
      "message": "build(deps): bump the patch-updates group across 1 directory with 5 updates (#6516)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6516",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c05bff7f03be42aa39fb59a6ddfec70a33dd2643"
    },
    {
      "sha": "c05bff7f03",
      "message": "build(deps): bump the patch-updates group across 1 directory with 5 updates (#6516)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6516",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c05bff7f03be42aa39fb59a6ddfec70a33dd2643"
    },
    {
      "sha": "88e34cd508",
      "message": "build(deps): bump the patch-updates group across 1 directory with 7 updates (#6517)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6517",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/88e34cd508df3db693b3e8357b75ee151e448b69"
    },
    {
      "sha": "5ee97a433d",
      "message": "build(deps): bump uuid from 1.23.4 to 1.23.5 in /ffi in the patch-updates group (#6515)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6515",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5ee97a433d42d1e2738f2c7d023baa59e41cd926"
    },
    {
      "sha": "ed66b3b0f2",
      "message": "build(deps): bump bytes from 1.12.0 to 1.12.1 in /java in the patch-updates group (#6501)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6501",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ed66b3b0f25c575a215a4ec69eb72361294fd36e"
    },
    {
      "sha": "6224a1d2ec",
      "message": "build(deps-dev): bump the minor-updates group with 2 updates (#6503)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6503",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6224a1d2ecbf823611d7051c09ab1bf6c5f95fcd"
    },
    {
      "sha": "7feccdeab5",
      "message": "build(deps-dev): bump the patch-updates group with 3 updates (#6499)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6499",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7feccdeab5bc4d9ab710f0aae0863be304e564d9"
    },
    {
      "sha": "e5f403f56a",
      "message": "chore(deps-dev): update black requirement from >=24.3.0 to >=25.11.0 in /python (#5829)",
      "date": "2026-07-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5829",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e5f403f56aad3640a0e056909eb86efdd2cd90b4"
    },
    {
      "sha": "9d3d36c5a3",
      "message": "PHP: fix ort workflow to verify signatures (#255)",
      "date": "2026-07-13",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/255",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/9d3d36c5a30e5958eb243a99481b1e4aca458fb5"
    },
    {
      "sha": "42ff40321e",
      "message": "feat: Add `SAVE` command (#440)",
      "date": "2026-07-10",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/440",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/42ff40321ef9131c44df5d50933c4c3972a2e258"
    },
    {
      "sha": "1f1a0e30fe",
      "message": "CI: fix stale workflow exempt-issue-labels to match repo labels (#6489)",
      "date": "2026-07-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6489",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1f1a0e30fe41710eefd640b3686d796be81a9bb8"
    },
    {
      "sha": "4493d355ca",
      "message": "Go: allow committing vendored module by removing shipped .gitignore (#6441)",
      "date": "2026-07-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6441",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4493d355ca2937b0b4670e0d98c30783306ecbe4"
    },
    {
      "sha": "d9e702d958",
      "message": "ci(deps): bump actions/upload-artifact from 4.6.2 to 7.0.1 (#249)",
      "date": "2026-07-10",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/249",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/d9e702d958ce5c33ea0fba053b6ef04cc0d94e4e"
    },
    {
      "sha": "7c21e98396",
      "message": "ci(deps): bump actions/attest-build-provenance (#248)",
      "date": "2026-07-10",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/248",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/7c21e98396d0eb6258e7233f205a159545583550"
    },
    {
      "sha": "d398309c75",
      "message": "ci(deps): bump actions/stale from 9.1.0 to 10.3.0 (#247)",
      "date": "2026-07-10",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/247",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/d398309c75f8c5049f06bcd51cb4516a6fbd7347"
    },
    {
      "sha": "c4c8b711fe",
      "message": "build(deps): bump actions/download-artifact from 4.3.0 to 8.0.1 (#6253)",
      "date": "2026-07-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6253",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c4c8b711fe1e5b2cdf3f5f93a4f24bfbe689f8d4"
    },
    {
      "sha": "ce830a258f",
      "message": "Add Rust to `dependabot` updates (#445)",
      "date": "2026-07-09",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/445",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ce830a258f642f9f6dc602ea5b10ce329f5236ef"
    },
    {
      "sha": "1eeb3cf330",
      "message": "build(deps): bump tikv-jemallocator from 0.6.1 to 0.7.0 in /node/rust-client (#6465)",
      "date": "2026-07-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6465",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1eeb3cf330489aa1f2cdce38dee39eac7af78fd5"
    },
    {
      "sha": "5c5f64d602",
      "message": "ci: fix cargo-deny CLI flag order for v0.20+ (#6490)",
      "date": "2026-07-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6490",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5c5f64d602450434146229fcce30e107b960b91a"
    },
    {
      "sha": "89d83893fd",
      "message": "feat: Add `BGREWRITEAOF` command (#444)",
      "date": "2026-07-09",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/444",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/89d83893fd59bc1a5912d7ee217cef8d4089bc07"
    },
    {
      "sha": "0b8df42749",
      "message": "feat: Add missing core options (#131)",
      "date": "2026-07-09",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/131",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/0b8df427498a052fb1ce3ef3bf2367b280352a1a"
    },
    {
      "sha": "23fc7fd4af",
      "message": "Implement generic command execution: call(), call_v() (#132)",
      "date": "2026-07-09",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/132",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/23fc7fd4af6d7af115bb06bba60db42974ab4d44"
    },
    {
      "sha": "c0d9e75081",
      "message": "Merge pull request #145 from valkey-io/fix-modules-test",
      "date": "2026-07-09",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/145",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/c0d9e75081864b5b57fa28d929538dc71f3f166c"
    },
    {
      "sha": "c0d9e75081",
      "message": "Merge pull request #145 from valkey-io/fix-modules-test",
      "date": "2026-07-09",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/145",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/c0d9e75081864b5b57fa28d929538dc71f3f166c"
    },
    {
      "sha": "b7a5121c62",
      "message": "build(deps-dev): bump lint-staged from 16.4.0 to 17.0.8 in /node (#6299)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6299",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b7a5121c621a1753edd46119c8b26e722f84b5eb"
    },
    {
      "sha": "8573f4c037",
      "message": "build(deps): bump strum_macros from 0.27.2 to 0.28.0 in /glide-core/redis-rs (#6467)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6467",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8573f4c0376985246d51532581a5f87d462324fa"
    },
    {
      "sha": "be60d6ca8e",
      "message": "build(deps): bump the minor-updates group across 1 directory with 4 updates (#6466)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6466",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/be60d6ca8e1f7de6f4e2e0df323a37633626d476"
    },
    {
      "sha": "a2b13c3797",
      "message": "build(deps): bump actions/checkout from 5.0.1 to 7.0.0 (#6476)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6476",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a2b13c3797e2440a1b12276065f5711efdf63f06"
    },
    {
      "sha": "78719504fb",
      "message": "build(deps): bump the patch-updates group across 1 directory with 4 updates (#6359)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6359",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/78719504fb1a815db6dfb7869d0555fa27a5830d"
    },
    {
      "sha": "e2782a246f",
      "message": "build(deps-dev): bump the patch-updates group across 1 directory with 3 updates (#6427)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6427",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e2782a246f12fb5cd3553ce07dcfa7d9996a55b7"
    },
    {
      "sha": "e2782a246f",
      "message": "build(deps-dev): bump the patch-updates group across 1 directory with 3 updates (#6427)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6427",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e2782a246f12fb5cd3553ce07dcfa7d9996a55b7"
    },
    {
      "sha": "c46e590ce7",
      "message": "build(deps): bump actions/github-script from 8.0.0 to 9.0.0 (#6252)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6252",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c46e590ce779c051a6d207bb69f284457ae0d902"
    },
    {
      "sha": "54b1f917d6",
      "message": "build(deps): bump rstest from 0.23.0 to 0.26.1 in /ffi (#6458)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6458",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/54b1f917d6d52f6dd6150344e4b4176be38fabba"
    },
    {
      "sha": "089f944bdf",
      "message": "build(deps): bump the minor-updates group in /node/rust-client with 2 updates (#6462)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6462",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/089f944bdf92a63a1c5d4565490fdbabbcfa0e0a"
    },
    {
      "sha": "481f09b2d1",
      "message": "build(deps): bump average from 0.15.1 to 0.17.0 in /benchmarks/rust (#6459)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6459",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/481f09b2d1c81f7514993a4064711bba45af42b1"
    },
    {
      "sha": "7bd2ee6a8a",
      "message": "build(deps-dev): bump maturin from 1.13.3 to 1.14.1 in /python in the minor-updates group across 1 directory (#6250)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6250",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7bd2ee6a8a9307496a8f58a3ffa103e4b5e125d5"
    },
    {
      "sha": "a8bb87956e",
      "message": "build(deps): bump bytes from 1.11.1 to 1.12.0 in /java in the minor-updates group across 1 directory (#6300)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6300",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a8bb87956e4fbe9fc5e4372eb2c7b5a01f2b6e29"
    },
    {
      "sha": "4cd31afa3d",
      "message": "build(deps-dev): bump the minor-updates group across 1 directory with 3 updates (#6357)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6357",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4cd31afa3d99a2810967428460668e9445106945"
    },
    {
      "sha": "6d2dba6f6b",
      "message": "build(deps): bump cmov from 0.5.3 to 0.5.4 in /java (#6430)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6430",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6d2dba6f6b21db09b17eac5e82741edd50f85ae5"
    },
    {
      "sha": "fe0bb2f0c5",
      "message": "build(deps): bump file-rotate from 0.7.6 to 0.8.0 in /logger_core (#6442)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6442",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fe0bb2f0c539924ccd4995b4bb07afb44a72a6a2"
    },
    {
      "sha": "f4ce404c25",
      "message": "build(deps): bump the patch-updates group in /glide-core/telemetry with 3 updates (#6445)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6445",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f4ce404c2533c3e4bb553bc2e40cc546128ee82c"
    },
    {
      "sha": "194479b90e",
      "message": "build(deps): bump lru from 0.16.4 to 0.18.0 in /glide-core/redis-rs (#6468)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6468",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/194479b90e1d364b11dc830203616e0c362a50a8"
    },
    {
      "sha": "8bf99b7c97",
      "message": "build(deps): bump strum from 0.27.2 to 0.28.0 in /glide-core/redis-rs (#6471)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6471",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8bf99b7c97b9ca1e46e0c38887361763ceec6c50"
    },
    {
      "sha": "10abc91a31",
      "message": "build(deps): bump criterion from 0.6.0 to 0.8.2 in /glide-core/redis-rs (#6472)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6472",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/10abc91a31230d1591a9d77675b1e257a5da7a87"
    },
    {
      "sha": "8fc37bf612",
      "message": "build(deps): bump rustls-platform-verifier from 0.6.2 to 0.7.0 in /glide-core/redis-rs (#6473)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6473",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8fc37bf61203f2460f29da042867019e421c58b8"
    },
    {
      "sha": "796c79a3a3",
      "message": "build(deps): bump dorny/paths-filter from 3.0.3 to 4.0.2 (#6475)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6475",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/796c79a3a33179fa19ad98cfdcba1bc1f220a1e3"
    },
    {
      "sha": "043d394b31",
      "message": "build(deps): bump bytes from 1.11.1 to 1.12.0 in /python/glide-async in the minor-updates group (#6446)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6446",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/043d394b3118e7e3bd15be2967571cdf9689cee9"
    },
    {
      "sha": "ca4fffc793",
      "message": "build(deps): bump the patch-updates group in /ffi with 3 updates (#6448)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6448",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ca4fffc7932a59cc4ed5f86a938b3f4ad3de8cdf"
    },
    {
      "sha": "fd440b7560",
      "message": "build(deps): bump the patch-updates group in /benchmarks/rust with 3 updates (#6450)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6450",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fd440b7560c38ae8ddd2e5753bbcc3ba0f51dcd2"
    },
    {
      "sha": "bacf59661d",
      "message": "build(deps): bump serial_test from 3.4.0 to 3.5.0 in /ffi in the minor-updates group (#6456)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6456",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bacf59661d6bc5822af090d08f63fc740b0c8628"
    },
    {
      "sha": "c470f62b41",
      "message": "build(deps): bump tikv-jemallocator from 0.5.4 to 0.7.0 in /benchmarks/rust (#6457)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6457",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c470f62b41a5808eeca0733a8bf6dc8abe7580f6"
    },
    {
      "sha": "a5c3484621",
      "message": "build(deps): bump cmov from 0.5.3 to 0.5.4 in /node/rust-client (#6451)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6451",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a5c3484621ee5212a09f9ce1d7c07c9de916b650"
    },
    {
      "sha": "e2c088d0c2",
      "message": "feat(python-sync): add zero-copy buffers to mget (#6367)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6367",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e2c088d0c21243f3ea2cdf28d98eb5610534199d"
    },
    {
      "sha": "e53b395c99",
      "message": "build(deps): bump cmov from 0.5.3 to 0.5.4 in /python/glide-async (#6452)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6452",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e53b395c9983f80c8f32dea907159216643dcead"
    },
    {
      "sha": "987bebbb04",
      "message": "build(deps): bump cmov from 0.5.3 to 0.5.4 in /ffi (#6453)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6453",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/987bebbb0453a69ba4e30c03a2dfe8981f9e6ce6"
    },
    {
      "sha": "1e27770e1c",
      "message": "build(deps): bump cmov from 0.5.3 to 0.5.4 in /benchmarks/rust (#6454)",
      "date": "2026-07-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6454",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1e27770e1ccb94f48bb184dce89bc9a332b07ecf"
    },
    {
      "sha": "6d33926bd3",
      "message": "chore(deps): bump the patch-updates group with 3 updates (#441)",
      "date": "2026-07-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/441",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/6d33926bd30b778afc29efce793b485f486afb4e"
    },
    {
      "sha": "e35f1f26f6",
      "message": "Remove `NET8_0_OR_GREATER` preprocessor directives (#442)",
      "date": "2026-07-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/442",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/e35f1f26f6f80e0199af37423ed2ec63e93e8a16"
    },
    {
      "sha": "63cbf18118",
      "message": "perf(test): optimize test client lifecycle for Node, Go, and Java (#6336)",
      "date": "2026-07-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6336",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/63cbf18118fc28cf6ce780b625550ea2848468d4"
    },
    {
      "sha": "4b243c09cd",
      "message": "Add `CLIENT PAUSE` and `CLIENT UNPAUSE` commands (#437)",
      "date": "2026-07-03",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/437",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4b243c09cdbdbf0e655c9b9ff3ed1fb32459295e"
    },
    {
      "sha": "052ae4ef62",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#6380)",
      "date": "2026-07-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6380",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/052ae4ef62b3ab055ce991d74ea27a5cf1762a20"
    },
    {
      "sha": "04cd0ec60c",
      "message": "build(deps): bump the minor-updates group across 1 directory with 2 updates (#6381)",
      "date": "2026-07-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6381",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/04cd0ec60c4557a65df3660aa664bbb25e034c60"
    },
    {
      "sha": "c4f0b8a28e",
      "message": "chore(deps): bump taiki-e/install-action from 2.82.2 to 2.82.6 in the patch-updates group (#432)",
      "date": "2026-06-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/432",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/c4f0b8a28e610c040f2066568bcb875784f2dc6b"
    },
    {
      "sha": "8760eb603c",
      "message": "chore(deps): bump the minor-updates group with 3 updates (#433)",
      "date": "2026-06-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/433",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8760eb603c7d12f216ef798fa113ff6b44aeff56"
    },
    {
      "sha": "d9d73707cf",
      "message": "chore(deps): bump actions/cache from 5.0.5 to 6.1.0 (#434)",
      "date": "2026-06-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/434",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d9d73707cfa73de315112ab483ca3f688e480f8c"
    },
    {
      "sha": "17548c74aa",
      "message": "Add Full Matrix Tests (#111)",
      "date": "2026-06-29",
      "repo": "valkey-glide-ruby",
      "pr_url": "https://github.com/valkey-io/valkey-glide-ruby/pull/111",
      "commit_url": "https://github.com/valkey-io/valkey-glide-ruby/commit/17548c74aa45d23dc3a8bba53cf676320062f8f5"
    },
    {
      "sha": "1c37ba8bf7",
      "message": "chore(deps): bump the minor-updates group with 2 updates (#428)",
      "date": "2026-06-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/428",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/1c37ba8bf79c054e3d2f2550ea37cafc87b0ccb9"
    },
    {
      "sha": "c936962474",
      "message": "chore(deps): bump actions/checkout from 6.0.3 to 7.0.0 (#429)",
      "date": "2026-06-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/429",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/c93696247450dfd31c0c8a29e9f37671808b3d14"
    },
    {
      "sha": "9945255cdf",
      "message": "CI: Add self-hosted x86 Linux runners (#6184)",
      "date": "2026-06-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6184",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9945255cdf51e7e75b084fb248d6410cc08b4f76"
    },
    {
      "sha": "3b39fd7d7d",
      "message": "perf(java): optimize memory consumption of GlideString validation (#6196)",
      "date": "2026-06-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6196",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3b39fd7d7dcafe7414af55c6b80c6037cc066580"
    },
    {
      "sha": "2103d200e4",
      "message": "docs: Go external OpenTelemetry span context propagation (#247)",
      "date": "2026-06-18",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/247",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/2103d200e4bbad915284d316d7a25d671a772440"
    },
    {
      "sha": "b571957a36",
      "message": "build(deps): bump minimatch, eslint and prettier-eslint (#6262)",
      "date": "2026-06-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6262",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b571957a36584d3df0b4c38099794baad0018cd3"
    },
    {
      "sha": "8b3a9486f2",
      "message": "build(deps-dev): bump protobufjs-cli from 1.2.2 to 1.3.2 in /node (#6265)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6265",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8b3a9486f2942d7467fcc1d4b4c620f4f7999440"
    },
    {
      "sha": "34e93d01f5",
      "message": "build(deps): bump pyo3 from 0.25.1 to 0.29.0 in /python/glide-shared in the cargo group across 1 directory (#6245)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6245",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/34e93d01f597aa233125c49381067580c968f808"
    },
    {
      "sha": "daba1a12b0",
      "message": "Updated attribution files for commit 80b79e28a709d32efe068427d3971a2ac70d5ef2 (#5984)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5984",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/daba1a12b0116a0611b612bd20a56f130a4c45d0"
    },
    {
      "sha": "daba1a12b0",
      "message": "Updated attribution files for commit 80b79e28a709d32efe068427d3971a2ac70d5ef2 (#5984)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5984",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/daba1a12b0116a0611b612bd20a56f130a4c45d0"
    },
    {
      "sha": "3551f51d96",
      "message": "build(deps-dev): bump eslint-plugin-jsdoc from 62.9.0 to 63.0.2 (#6202)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6202",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3551f51d96a9adfa5b9349c04d2a1e4e52663b84"
    },
    {
      "sha": "d018e6efcb",
      "message": "build(deps-dev): bump prettier from 3.8.3 to 3.8.4 in the patch-updates group (#6246)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6246",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d018e6efcb0842e99a24eac8c49b63207379f8ae"
    },
    {
      "sha": "8284ade7cd",
      "message": "build(deps): bump uuid from 1.23.2 to 1.23.3 in /glide-core in the patch-updates group (#6251)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6251",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8284ade7cda7cab7cfb1c2eaf05f0c8ed5134b26"
    },
    {
      "sha": "1bac22e38f",
      "message": "build(deps): bump dashmap from 6.1.0 to 6.2.1 in /java in the minor-updates group across 1 directory (#6102)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6102",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1bac22e38ffbddb20f4f05fcca00326a3222fdc9"
    },
    {
      "sha": "80cb5c96da",
      "message": "feat(go): support external OpenTelemetry span context (#6003)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6003",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/80cb5c96da2a68d14e090a61b74867cb4d1176f5"
    },
    {
      "sha": "3bad95b99b",
      "message": "Docs: Update Python documentation URL (#6223)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6223",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3bad95b99b0c3af8cd37b0bccd3e9515b31b34df"
    },
    {
      "sha": "993e2ab069",
      "message": "build(deps-dev): bump typedoc-plugin-markdown from 4.11.0 to 4.12.0 in /node in the minor-updates group across 1 directory (#6199)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6199",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/993e2ab06931e18e9873cdacd70203975e5ea765"
    },
    {
      "sha": "5df232e0e9",
      "message": "build(deps-dev): bump semver from 7.8.1 to 7.8.4 in /node in the patch-updates group across 1 directory (#6198)",
      "date": "2026-06-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6198",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5df232e0e9907e5d658bd575691e9047379c77e4"
    },
    {
      "sha": "f772db9938",
      "message": "chore(deps): bump taiki-e/install-action from 2.81.8 to 2.81.10 in the patch-updates group (#426)",
      "date": "2026-06-16",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/426",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/f772db9938b20fd443b3cccc25c31b10beb65ce5"
    },
    {
      "sha": "fe2b64ff45",
      "message": "chore: temporarily allow pyo3 advisory pending version bump (#6228)",
      "date": "2026-06-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6228",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fe2b64ff45477d7eba4f1f8f749b8ce695da0d91"
    },
    {
      "sha": "cc0fb9e285",
      "message": "chore(python): upgrade pyo3 from 0.25 to 0.29 (#6238)",
      "date": "2026-06-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6238",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cc0fb9e285bab8537317b6d3ae62fb522cb0c2c0"
    },
    {
      "sha": "3686d8487f",
      "message": "fix(ffi): avoid heap corruption in convert_vec_to_pointer (#6225)",
      "date": "2026-06-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6225",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3686d8487f9ae8d7179e48f6de0e8ef7b5e77185"
    },
    {
      "sha": "546af0b3ee",
      "message": "Go: Add MEMORY DOCTOR / MEMORY MALLOC-STATS / MEMORY PURGE / MEMORY STATS commands (#5986)",
      "date": "2026-06-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5986",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/546af0b3eef6af63e2982ea287f4c136fde3b4e5"
    },
    {
      "sha": "e1e75bb0fc",
      "message": "Replace unmaintained iai-callgrind with gungraun (#6209)",
      "date": "2026-06-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6209",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e1e75bb0fc7f8fbbaaaa60307b40fc1c8a11801a"
    },
    {
      "sha": "d42c32d1e4",
      "message": "build(deps-dev): update packaging requirement from >=22.0 to >=26.2 in /python (#5831)",
      "date": "2026-06-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5831",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d42c32d1e46954b184f8630870e416078aca9fc9"
    },
    {
      "sha": "138f44d164",
      "message": "build(deps-dev): bump semver from 7.7.4 to 7.8.1 in /node in the minor-updates group (#6099)",
      "date": "2026-06-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6099",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/138f44d16441062716862c789bfcb8ebe31a8164"
    },
    {
      "sha": "cfddef6307",
      "message": "Pin all GitHub Actions (#5987)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5987",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cfddef63078dd3fe3171226a9505b25ce6a03253"
    },
    {
      "sha": "a9608684ec",
      "message": "build(deps-dev): bump typescript-eslint from 8.59.1 to 8.60.1 in the minor-updates group (#6097)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6097",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a9608684ec2926321b1c69b38223eebf7cdd866a"
    },
    {
      "sha": "30c825f40e",
      "message": "build(deps-dev): bump ts-jest from 29.4.9 to 29.4.11 in /node in the patch-updates group (#6096)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6096",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/30c825f40e61f0c3f9a8efb095d0b1e50f4cc5d0"
    },
    {
      "sha": "aa00023bf0",
      "message": "build(deps): bump the patch-updates group in /java with 2 updates (#6098)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6098",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aa00023bf0c5fc90ee3f91565e63a639c827b9a2"
    },
    {
      "sha": "4fa47848d0",
      "message": "build(deps): bump serial_test from 3.4.0 to 3.5.0 in /glide-core in the minor-updates group (#6107)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6107",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4fa47848d04ceb3e96070072f826b86f7d898be3"
    },
    {
      "sha": "db5350a692",
      "message": "Java: Add Checkstyle to Java lint pipeline (#5687)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5687",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/db5350a6925c69c1bfb8b0bd94f0102db4efc774"
    },
    {
      "sha": "4133f08a20",
      "message": "fix(test): fix flaky `PAUSE`/`UNPAUSE` test (#6169)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6169",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4133f08a206a658f2608b0a140347c40a455cf04"
    },
    {
      "sha": "2b003703b1",
      "message": "fix(core): honor AWS_ENDPOINT_URL_STS in IAM credentials-provider loader (#5968)",
      "date": "2026-06-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5968",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2b003703b13280d1596e5ff86d5f86985c3f94dc"
    },
    {
      "sha": "87d8c1a753",
      "message": "docs: fix `CHANGELOG` formatting and consistency (#6142)",
      "date": "2026-06-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6142",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/87d8c1a7534d15e615b360d46f0c0af22939fadd"
    },
    {
      "sha": "4c5636cfa3",
      "message": "go: apply gofumpt and golines formatting (#6051)",
      "date": "2026-06-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6051",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4c5636cfa327e354d5ac65bc85fb384ef81ae3f6"
    },
    {
      "sha": "27e0ea3e72",
      "message": "fix(build): fix Makefile issues across Go and root targets (#6143)",
      "date": "2026-06-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6143",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/27e0ea3e72431cb5345c4f3997c32cf77db32137"
    },
    {
      "sha": "d6f59b30ff",
      "message": "feat(ci): add coverage measurement and enforcement (#416)",
      "date": "2026-06-02",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/416",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d6f59b30ff890ec70dbba4e0fbb30035850c5d48"
    },
    {
      "sha": "bf68f1d162",
      "message": "changelog: add Go and Java RESET command support entries (#6067)",
      "date": "2026-06-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6067",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bf68f1d162d7e20f263905d652fe01527cb99b3b"
    },
    {
      "sha": "f37caab09a",
      "message": "docs: add PR reviewing guide and developer references section (#420)",
      "date": "2026-06-02",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/420",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/f37caab09a3246a3a009d06ca1ebf3aad76a0573"
    },
    {
      "sha": "d17cf7dfba",
      "message": "fix(core): avoid panic on cluster scan with AZ affinity read strategy (#5936)",
      "date": "2026-05-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5936",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d17cf7dfbaef247b6211324fa7a035c873b6c0cc"
    },
    {
      "sha": "103ebd3e6d",
      "message": "Node.js: Add RESET command support (#5945)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5945",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/103ebd3e6da9a0fdb5cf80ad2ab8fb89335ea8ff"
    },
    {
      "sha": "70a9ad0359",
      "message": "Python: Add RESET command support (#5944)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5944",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/70a9ad035926fb3af2ed7745b183eec8e47f1caa"
    },
    {
      "sha": "613b0bd350",
      "message": "feat(jedis-compatibility): standalone JedisPool parity (broken resour\u2026 (#5793)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5793",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/613b0bd3504600e092030dbba558a348e30380f6"
    },
    {
      "sha": "98bb7dfe3c",
      "message": "Commit lock files (#5859)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5859",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/98bb7dfe3c6450d9497efe409c79bb1ef73091fa"
    },
    {
      "sha": "2d8207b2ba",
      "message": "Go: Add RESET command support (#5946)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5946",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2d8207b2badaa1929a002355cc09ecc92c91599f"
    },
    {
      "sha": "ae7af2018d",
      "message": "Java: Add RESET command support (#5947)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5947",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ae7af2018d32ec904d32955303ac92f1908df803"
    },
    {
      "sha": "c881ab485c",
      "message": "fix(ci): Update `valkey-bundle` image to a stable version (#6049)",
      "date": "2026-05-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/6049",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c881ab485c664ab16f9fc92888bddf871c5d117c"
    },
    {
      "sha": "2453808b1b",
      "message": "fix(ci): Update `valkey-bundle` image to a stable version (#418)",
      "date": "2026-05-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/418",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/2453808b1bbcfa8dc2eab121dc5738cc11bd7304"
    },
    {
      "sha": "db80a1da44",
      "message": "fix(ci): Update `valkey-bundle` image to a stable version (#214)",
      "date": "2026-05-29",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/214",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/db80a1da4496f1c8155647d7782dc4d2227c95e2"
    },
    {
      "sha": "b16a9019c0",
      "message": "Core: track post-RESET connection state in handle_reset_command (#5959)",
      "date": "2026-05-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5959",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b16a9019c0200626afa172968ae8d3b4ee359e86"
    },
    {
      "sha": "3376878e26",
      "message": "fix go docs after glideft refactor (#207)",
      "date": "2026-05-28",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/207",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/3376878e26f42039ad2d0acea7ece7120f5995bc"
    },
    {
      "sha": "6c146c2c58",
      "message": "Change cluster client aggregation to test minimum clients not exact (#72)",
      "date": "2026-05-27",
      "repo": "spring-data-valkey",
      "pr_url": "https://github.com/valkey-io/spring-data-valkey/pull/72",
      "commit_url": "https://github.com/valkey-io/spring-data-valkey/commit/6c146c2c58db23d79e0b7b82fd20683cad3d0afd"
    },
    {
      "sha": "14e29b4ebd",
      "message": "Python: Add MIGRATE command support (#5933)",
      "date": "2026-05-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5933",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/14e29b4ebdf83bf15755121a6e39638a6681329e"
    },
    {
      "sha": "93ba228151",
      "message": "Go: Add MIGRATE command support (#5935)",
      "date": "2026-05-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5935",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/93ba228151f67d41195de0b54a5fbdb471d417fb"
    },
    {
      "sha": "4165bf6c53",
      "message": "Node.js: Add MIGRATE command support (#5934)",
      "date": "2026-05-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5934",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4165bf6c538f350d21bf642a02a4107ddb3a90f1"
    },
    {
      "sha": "7a822d45e7",
      "message": "Support custom socket address resolution (#392)",
      "date": "2026-05-26",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/392",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7a822d45e7dd0338144cf2f381dec193cf4690c0"
    },
    {
      "sha": "194cdba365",
      "message": "Clean up `dependabot` configuration (#412)",
      "date": "2026-05-26",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/412",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/194cdba365afe49ad6a3866ea9532a53ebe1a5a6"
    },
    {
      "sha": "3f1dbad0f1",
      "message": "chore(deps): bump taiki-e/install-action from 2.79.1 to 2.79.7 in the patch-updates group (#410)",
      "date": "2026-05-25",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/410",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/3f1dbad0f1f48c38f0c9b336f9d10bc688183aae"
    },
    {
      "sha": "cfd91a5254",
      "message": "Core: Add dedicated timeout watchdog thread independent of Tokio runtime (#5917)",
      "date": "2026-05-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5917",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cfd91a5254d35e773fed2c731b6c6699506f5948"
    },
    {
      "sha": "8601df1fc6",
      "message": "Updated attribution files for commit c83a49c97e27b5a582f70ceebf2b37205cdb0dc8 (#5930)",
      "date": "2026-05-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5930",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8601df1fc6cd8b0d0ac09ccaa11a8e6ab2d490bd"
    },
    {
      "sha": "de63653007",
      "message": "Cherry pick #5952 to main: Java: Add a synchronous check on inflight request limits before submitting tasks (#5976)",
      "date": "2026-05-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5976",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/de636530078bf1c7822748a2dc9786f94d545346"
    },
    {
      "sha": "c83a49c97e",
      "message": "build(deps-dev): bump uuid from 13.0.0 to 14.0.0 in /node (#5773)",
      "date": "2026-05-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5773",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c83a49c97e27b5a582f70ceebf2b37205cdb0dc8"
    },
    {
      "sha": "1794366575",
      "message": "build(deps-dev): update types-protobuf requirement from ~=6.30.2 to ~=6.32.1 in /python (#5776)",
      "date": "2026-05-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5776",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1794366575364260032053849282e97d8c4a6bad"
    },
    {
      "sha": "20c188d69b",
      "message": "chore(deps-dev): update wheel requirement from >=0.45 to >=0.47.0 in /python (#5834)",
      "date": "2026-05-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5834",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/20c188d69ba8eb222df7a6e521b5e5f4909e97f2"
    },
    {
      "sha": "6efff3f82f",
      "message": "chore(deps-dev): bump maturin from 1.13.1 to 1.13.3 in /python in the patch-updates group across 1 directory (#5910)",
      "date": "2026-05-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5910",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6efff3f82f0252491e18a199ad1e1c5e13e41ced"
    },
    {
      "sha": "f1ff2df919",
      "message": "chore: Upgrade build SDK to .NET 10 (#409)",
      "date": "2026-05-19",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/409",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/f1ff2df9197c86732d806d1c32168f140fba8a03"
    },
    {
      "sha": "b33c24281e",
      "message": "Core: Propagate per-command response timeout to multiplexed connection (#5916)",
      "date": "2026-05-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5916",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b33c24281e6a34fb9a4ab5ec47c4ca23abef57d8"
    },
    {
      "sha": "9d5cded7ea",
      "message": "refactor(cd): Test package locally before publishing to NuGet (#402)",
      "date": "2026-05-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/402",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/9d5cded7ea88a6b883c0335dc260613412eebf48"
    },
    {
      "sha": "786e369bb8",
      "message": "Cherry-pick `release-1.1` CHANGELOG into `main` (#403)",
      "date": "2026-05-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/403",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/786e369bb897477986046821f4dd7dd257f110c6"
    },
    {
      "sha": "74a6c9a37a",
      "message": "Update README with up-to-date information (#5941)",
      "date": "2026-05-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5941",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/74a6c9a37a6123915628d484b9d1392f16aa5841"
    },
    {
      "sha": "6c31dbbb5e",
      "message": "Add Windows 11 ARM to CI test matrix and simplify matrix infrastructure (#396)",
      "date": "2026-05-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/396",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/6c31dbbb5e14737183629a3515d42284b1aeb7f3"
    },
    {
      "sha": "ccfac112a2",
      "message": "refactor: remove PreExecCheck leaky abstraction and fix sync-over-async (#405)",
      "date": "2026-05-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/405",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ccfac112a2379b19b163638e47294267825dc4c9"
    },
    {
      "sha": "08908c567e",
      "message": "PHP: prevent script injection in create-version-pr action (#206)",
      "date": "2026-05-14",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/206",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/08908c567ed5627291d827feee44786880ab9675"
    },
    {
      "sha": "435c804779",
      "message": "fix(ci): Add Content-Length header to NuGet re-list request (#401)",
      "date": "2026-05-13",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/401",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/435c8047795b097b0f9fa49f6215ac0e1c52d7d0"
    },
    {
      "sha": "05c79b79ad",
      "message": "chore(ci): Add workflow to re-list unlisted NuGet packages (#400)",
      "date": "2026-05-13",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/400",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/05c79b79ad2023dc7590bfc39b8454316eb99cbc"
    },
    {
      "sha": "3a8ca540d1",
      "message": "Improve lint job performance (#394)",
      "date": "2026-05-13",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/394",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/3a8ca540d1b06201e154f1ed1ea60645ad44e6a0"
    },
    {
      "sha": "cb15a4934d",
      "message": "Adding reusable test and nightly FMT (#192)",
      "date": "2026-05-13",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/192",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/cb15a4934d5d6fa15e0ef712d8f553af867f61ea"
    },
    {
      "sha": "2d56a9b02b",
      "message": "Add Redis 7.1 and 7.2 to CI test matrix (#395)",
      "date": "2026-05-12",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/395",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/2d56a9b02baad5ad0685e2da3c31f59fec6703c5"
    },
    {
      "sha": "e1429e97f4",
      "message": "Refactor existing CI/CD workflow (#376)",
      "date": "2026-05-12",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/376",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/e1429e97f44587f74222f04272b5022a3035a16e"
    },
    {
      "sha": "367b813423",
      "message": "Add integration tests for all CommandFlags overloads (#393)",
      "date": "2026-05-12",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/393",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/367b8134233cf05066d78bf8b1c304ed57a21d5b"
    },
    {
      "sha": "9665eddc60",
      "message": "feat(lint): Add `markdownlint` integration (#391)",
      "date": "2026-05-12",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/391",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/9665eddc60fb76fb666dcdfcb9674813ef0c3713"
    },
    {
      "sha": "6b57f41ffc",
      "message": "Updated attribution files for commit af028806fe9fcf910aa9b5f1128a80461c7448ed (#5879)",
      "date": "2026-05-11",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5879",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6b57f41ffcfa485a018e229dfdebc465a1c84e8e"
    },
    {
      "sha": "7f52ab1e78",
      "message": "feat(lint): add actionlint for GitHub Actions workflow validation (#385)",
      "date": "2026-05-11",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/385",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/7f52ab1e78179092c59b23558731319f7ccf5220"
    },
    {
      "sha": "af028806fe",
      "message": "Compression Bugfixes (#5895)",
      "date": "2026-05-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5895",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/af028806fe9fcf910aa9b5f1128a80461c7448ed"
    },
    {
      "sha": "5623c22b67",
      "message": "fix(node): allow protobufjs build scripts in pnpm test (#5899)",
      "date": "2026-05-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5899",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5623c22b67e50faf8c4f4878d07778d4a25dee2a"
    },
    {
      "sha": "14741e1d78",
      "message": "added: nightly.yml for nightly FMT testing (#375)",
      "date": "2026-05-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/375",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/14741e1d783dec019131acbc6db239d2c8f267e9"
    },
    {
      "sha": "6b9aab0b13",
      "message": "Cherry-pick release-1.1 commits to main (#378)",
      "date": "2026-05-07",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/378",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/6b9aab0b136f818119a3659dfc57fad78ff13ca2"
    },
    {
      "sha": "ff9bb01b7f",
      "message": "feat: Add automated compilation validation for C# code examples (#201)",
      "date": "2026-05-06",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/201",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/ff9bb01b7fd708d84da83a78b5769dde413ad90d"
    },
    {
      "sha": "91ba67cbac",
      "message": "PHP: Add artifact signing (#189)",
      "date": "2026-05-06",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/189",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/91ba67cbacda48edc99a550a27f96a8c05684ad4"
    },
    {
      "sha": "675ee87b41",
      "message": "PHP: Pin github actions to SHA (#188)",
      "date": "2026-05-06",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/188",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/675ee87b412432a603c5782f37b154eb0902760f"
    },
    {
      "sha": "b1cf8539a5",
      "message": "PHP: Remove security.md file (#187)",
      "date": "2026-05-06",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/187",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/b1cf8539a543bae4d6bd3cb1888aa786ce9d8abc"
    },
    {
      "sha": "8f15ecaa85",
      "message": "Isolate flaky workflows and disabled flaky tests (#5808)",
      "date": "2026-05-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5808",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8f15ecaa85a7378065551d0819f4bde753c09115"
    },
    {
      "sha": "b9f1f7a11e",
      "message": "fix(go): Update docs after FT module refactor (#5881)",
      "date": "2026-05-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5881",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b9f1f7a11e9f3a24d9feccce76e2ce1601e80027"
    },
    {
      "sha": "81fe0f63de",
      "message": "Prevent implicit Valkey.Glide type resolution in example validation (#367)",
      "date": "2026-05-05",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/367",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/81fe0f63de95f4eb37170f74074c3b94e7deeb25"
    },
    {
      "sha": "f3d107edba",
      "message": "Update jedis-compatibility migration guide for no-classifier JAR (#203)",
      "date": "2026-05-05",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/203",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/f3d107edbacf1328afefc2458b18d79ca002dcd0"
    },
    {
      "sha": "4094f10ba5",
      "message": "fix(node): accept pointer as single i64 to prevent 64-bit truncation (#5874)",
      "date": "2026-05-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5874",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4094f10ba50b39251778d8ef3081bfea3fba5404"
    },
    {
      "sha": "5f54e5a1d7",
      "message": "CI: Add reusable test workflow (#356)",
      "date": "2026-05-04",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/356",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/5f54e5a1d78efc6d92fc72d5e6f4d0b4f3f76477"
    },
    {
      "sha": "e11d6ce64f",
      "message": "fix(glide-core): fall back to existing connections when initial nodes are unavailable during toplogy refresh (#5857)",
      "date": "2026-05-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5857",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e11d6ce64fe2c213ef3167fa5c43a2800cdb0973"
    },
    {
      "sha": "24adccbfe3",
      "message": "Support custom socket address resolution (#5328)",
      "date": "2026-04-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5328",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/24adccbfe31a607e2bb4b9dd6fd81c9605733b89"
    },
    {
      "sha": "75c9c14ad1",
      "message": "Updated attribution files for commit 863a8ef9bf03f9e74dc4ff55a5d94b9e9c2f2ce7 (#5792)",
      "date": "2026-04-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5792",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/75c9c14ad1f010b622e01ee523c2fc38eef38346"
    },
    {
      "sha": "f43dcdb94f",
      "message": "refactor: Split check_examples.py into extraction, validation, and orchestration scripts (#354)",
      "date": "2026-04-28",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/354",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/f43dcdb94f3d539c6f82650adfb736e656fb8ace"
    },
    {
      "sha": "a27bb7ea9b",
      "message": "Forward-port to main: diagnostic logging (#5756, #5791) (#5819)",
      "date": "2026-04-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5819",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a27bb7ea9ba836ad5559cb926f0e443d48d853f4"
    },
    {
      "sha": "4d96e82798",
      "message": "Node: Client-Side Caching Support (#5720)",
      "date": "2026-04-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5720",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4d96e827987de27e59a2212936b6f0f0018411ae"
    },
    {
      "sha": "53b84ab614",
      "message": "chore: Clean up deny.toml (#5820)",
      "date": "2026-04-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5820",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/53b84ab614810e7c68dbaab9b31357005974a27a"
    },
    {
      "sha": "ddb29624d8",
      "message": "Fix: Python client side cache test to use anyio (#5818)",
      "date": "2026-04-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5818",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ddb29624d8173b5f7d77e439c00c651932e99ecd"
    },
    {
      "sha": "8493f3d761",
      "message": "Fixed standalone client read strategies behavior. (#5740)",
      "date": "2026-04-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5740",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8493f3d761e898c9147ca9e8a56f9c3fb9713300"
    },
    {
      "sha": "3e375344c2",
      "message": "Go: Client-Side Caching Support (#5721)",
      "date": "2026-04-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5721",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3e375344c24c31d45eeeb9f521adfe256e3bf429"
    },
    {
      "sha": "6536eb8ed5",
      "message": "fix(java): populate actual lib-ver instead of unknown (#5741)",
      "date": "2026-04-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5741",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6536eb8ed5d0d4d8460e0988d51f4d7ea9f9b432"
    },
    {
      "sha": "c07e4cc73c",
      "message": "Fix broken language tab references in docs URLs (#341)",
      "date": "2026-04-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/341",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/c07e4cc73c3e20523d21d41c49a190677314420a"
    },
    {
      "sha": "bbb58220ed",
      "message": "Cherry-pick `release-1.0` changes into `main` (#339)",
      "date": "2026-04-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/339",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/bbb58220edf65dcf6ed5042c6867e5535592bcb5"
    },
    {
      "sha": "71671dae97",
      "message": "Forward-port to main: Invalidate JNI method cache on callback failure for client recovery (#5666) (#5797)",
      "date": "2026-04-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5797",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/71671dae974386ff5d31a127a7d5951bcd7ae5c0"
    },
    {
      "sha": "5245c559ed",
      "message": "Add GitHub issue templates and label scheme (#338)",
      "date": "2026-04-21",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/338",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/5245c559ed51f2f4913219d8159273cb168028dc"
    },
    {
      "sha": "d6ac8e1933",
      "message": "Remove \"Coming Soon\" pre-release indicators for C# client (#192)",
      "date": "2026-04-21",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/192",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/d6ac8e1933093642f91c0c35880bdc1b770c28a4"
    },
    {
      "sha": "7252af4c75",
      "message": "Add context manager support to clients (#5693)",
      "date": "2026-04-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5693",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7252af4c75f87d169b6e5ed0fcfda7ed2a9a5fca"
    },
    {
      "sha": "b72ebd1fce",
      "message": "feat(java): Add support for cluster management and node management commands (#5503)",
      "date": "2026-04-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5503",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b72ebd1fce644df5b3ea669ec8faabf482d2f5ff"
    },
    {
      "sha": "7d3579ceab",
      "message": "Bump isort from 6.0.1 to 6.1.0 in /python (#4978)",
      "date": "2026-04-20",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4978",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7d3579ceabd86ea9c5602fe2584801d579309ac8"
    },
    {
      "sha": "9fc2854655",
      "message": "chore(deps): bump dawidd6/action-download-artifact from 19 to 20 (#273)",
      "date": "2026-04-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/273",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/9fc28546557dd9e5deaf633b790e1d4e028dd77e"
    },
    {
      "sha": "61fa078bfd",
      "message": "chore(deps): bump lycheeverse/lychee-action from 2.7.0 to 2.8.0 in the minor-updates group across 1 directory (#272)",
      "date": "2026-04-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/272",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/61fa078bfd53000d0e318377329b3f5e5b0fd1ba"
    },
    {
      "sha": "154344176e",
      "message": "Bump coverlet.collector from 8.0.1 to 10.0.0 (#335)",
      "date": "2026-04-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/335",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/154344176e078356852fb66fc7922581b0611d6f"
    },
    {
      "sha": "e1a7c8ec38",
      "message": "Bump the minor-updates group across 1 directory with 2 updates (#5088)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5088",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e1a7c8ec38dbb622b35bca302478eb9f0141fdce"
    },
    {
      "sha": "f2a6b74cc3",
      "message": "build(deps): update criterion requirement from ^0.6 to ^0.8 in /glide-core (#5671)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5671",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f2a6b74cc3794346a8248652f2d7dd62ec978cf6"
    },
    {
      "sha": "655f28790b",
      "message": "Bump eslint-plugin-jsdoc from 57.2.1 to 62.5.5 (#5374)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5374",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/655f28790bd8c25e51c1691aa253c8d1221e0746"
    },
    {
      "sha": "75660eeeae",
      "message": "build(deps): bump the patch-updates group across 1 directory with 2 updates (#5736)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5736",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/75660eeeae787a59fa1d88191d26a21eb3e73ea0"
    },
    {
      "sha": "0c9c9fd24b",
      "message": "build(deps): update ctor requirement from 0.5 to 0.10 in /glide-core (#5738)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5738",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/0c9c9fd24bcb1cd846c8ed375b9015dbbff9b531"
    },
    {
      "sha": "d6f9dcaf12",
      "message": "CI: Switch Modules Test to Self-hosted Valkey Bundle Server (#5661)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5661",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d6f9dcaf120f0f1fd6c73729df31627f9196aef7"
    },
    {
      "sha": "180254c28b",
      "message": "feat(jedis-compatibility): add pub sub commands jedis layer (#5286)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5286",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/180254c28ba9e6a0675e0261b551f817c23799ef"
    },
    {
      "sha": "75eb40a969",
      "message": "feat(go): Add Valkey Search Support (#5590)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5590",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/75eb40a96957298a9f83a16c6cce1883ce717f1e"
    },
    {
      "sha": "d2ffeb7bd7",
      "message": "Fix lint errors due to new Rust version (#5761)",
      "date": "2026-04-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5761",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d2ffeb7bd77315a92345cf3ffff5a3a36f98e671"
    },
    {
      "sha": "4bc59c8114",
      "message": "PHP: Add JSON_GET and JSON_SET commands (#184)",
      "date": "2026-04-16",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/184",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/4bc59c8114e67274bf8df44a9a71b9f18d08a86d"
    },
    {
      "sha": "33809dd913",
      "message": "Fixed Modules and IAM docs (#189)",
      "date": "2026-04-15",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/189",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/33809dd9131d1248ddd8a7141447d51e81f43d75"
    },
    {
      "sha": "56ebf84879",
      "message": "Updated attribution files for commit 8e6040d8c6dcc9d63f628f72fd6f532d48b790cb (#5696)",
      "date": "2026-04-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5696",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/56ebf8487906f43feaf5eada2310394b0dc6d53f"
    },
    {
      "sha": "56ebf84879",
      "message": "Updated attribution files for commit 8e6040d8c6dcc9d63f628f72fd6f532d48b790cb (#5696)",
      "date": "2026-04-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5696",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/56ebf8487906f43feaf5eada2310394b0dc6d53f"
    },
    {
      "sha": "37ffa082f9",
      "message": "fix(pubsub): implement SER pub/sub commands and make API binary-safe with ValkeyKey/ValkeyValue (#296)",
      "date": "2026-04-14",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/296",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/37ffa082f90ffd45fbf57e715e56229831a33766"
    },
    {
      "sha": "4e85797c79",
      "message": "refactor(geo): geospatial command API cleanup (#289)",
      "date": "2026-04-13",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/289",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4e85797c79018376f3a9728c1a07f928b6fe9b19"
    },
    {
      "sha": "539346f43c",
      "message": "Exempt transitive rand 0.8.5 in deny.toml (#5739)",
      "date": "2026-04-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5739",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/539346f43c5950710d9dcc2a2f4805b8a3bc2168"
    },
    {
      "sha": "f48a350688",
      "message": "Fixed Python API reference docs with auto docs generation (#187)",
      "date": "2026-04-10",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/187",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/f48a350688bff7a66e0226f8692c669e15b06425"
    },
    {
      "sha": "05887f0bbb",
      "message": "Fix false error logs in cluster_manager.py when stopping already-dead servers (#5726)",
      "date": "2026-04-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5726",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/05887f0bbb855d9e6754e66e6a987a60a1dcb539"
    },
    {
      "sha": "926d59bc27",
      "message": "Enabling support to create connection requests from uris directly (#5620)",
      "date": "2026-04-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5620",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/926d59bc272f511dfe902d9c38d7749341639b48"
    },
    {
      "sha": "ec246f782e",
      "message": "ALL_NODES support (#5216)",
      "date": "2026-04-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5216",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ec246f782e4515fbd8355a05a94999ae8bf12c97"
    },
    {
      "sha": "530cbcd889",
      "message": "Python: Downgrade protobuf dependency to >=3.20 (#5655)",
      "date": "2026-04-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5655",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/530cbcd88967ec072942ae132d49bc2d069b111b"
    },
    {
      "sha": "6f88af2a09",
      "message": "test: fix cluster cleanup to handle TLS cluster prefixes (#5650)",
      "date": "2026-04-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5650",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6f88af2a091a650f94517cb2a6b12ad4dcae4c88"
    },
    {
      "sha": "140d1110e4",
      "message": "[Core] Fixed flaky tests: test_pipeline_can_reconnect and test_pipeline_reconnect_after_kill_all_connections (#5707)",
      "date": "2026-04-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5707",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/140d1110e4c6a18b0f6569912b58ebd8a2f09811"
    },
    {
      "sha": "5fc05410a7",
      "message": "FFI: Add OTel DB semantic convention attributes for Go and Python Sync (#5579)",
      "date": "2026-04-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5579",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5fc05410a756796befd7119a87dd39f33d117937"
    },
    {
      "sha": "50ba36a54b",
      "message": "sentinel read-only commands (#5608)",
      "date": "2026-04-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5608",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/50ba36a54b33a3dbb2a88b3a7d851c1bbf9945a0"
    },
    {
      "sha": "1ea3106852",
      "message": "fix(python,java,node,rust): add missing vector search 1.1 args (#5550)",
      "date": "2026-04-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5550",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/1ea3106852123afd0e44b7144c8592e464442d55"
    },
    {
      "sha": "4c090faace",
      "message": "refactor(abstract): Remove sync command methods and unsupported SER stubs (#267)",
      "date": "2026-04-06",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/267",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4c090faace89b53ffc685b5767c9bc0cb5ccca83"
    },
    {
      "sha": "60f6fec2eb",
      "message": "Updated attribution files for commit 745946b61daf15f5540395de2a28c47ce10efe30 (#5552)",
      "date": "2026-04-02",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5552",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/60f6fec2eb953fc25fa479d4748af315e61b2550"
    },
    {
      "sha": "d60fc18821",
      "message": "docs: Minor documentation cleanup (#257)",
      "date": "2026-04-02",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/257",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d60fc18821ff9bd8a397e02a60a3fda68d84b0d7"
    },
    {
      "sha": "45b7106c89",
      "message": "feat(test): Improve DNS and IP address tests consistency (#5513)",
      "date": "2026-04-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5513",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/45b7106c894f9d7189b4963dd0ef6281db6d6ec3"
    },
    {
      "sha": "f1126f0608",
      "message": "Fix flaky Rust core tests due to checking client id (#5667)",
      "date": "2026-04-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5667",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f1126f0608c9ad9357f12a004eb1c35cebc9fcdb"
    },
    {
      "sha": "d60e76c409",
      "message": "Add lychee link checking and improve linting (#255)",
      "date": "2026-04-01",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/255",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d60e76c409b7ca6996a94e34389cb7ed883de7db"
    },
    {
      "sha": "4d0655eecc",
      "message": "Core: Maintain throughput during cluster failover (#5399)",
      "date": "2026-03-31",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5399",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/4d0655eeccae55adf9747cd17570b38d04cbc80c"
    },
    {
      "sha": "607128e55f",
      "message": "PHP: Update approved license for aws-lc-sys:0.39.0 (#176)",
      "date": "2026-03-27",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/176",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/607128e55feefa01f5e38ac8d3e3efc298fd6ccc"
    },
    {
      "sha": "d9ada63d8c",
      "message": "Add missing blank lines between member declarations (#247)",
      "date": "2026-03-26",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/247",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d9ada63d8cce18c0d39fe4c6cf1570a7fbcba77f"
    },
    {
      "sha": "d0ee36679a",
      "message": "Use `IDisposable` for sensitive data cleanup (#241)",
      "date": "2026-03-25",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/241",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d0ee36679a009ebacce3c92f40b3ed07c8806d53"
    },
    {
      "sha": "c03124f3e1",
      "message": "fix(java): fix thread safety issue in NativeClusterScanCursor (#5528)",
      "date": "2026-03-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5528",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c03124f3e1ba605c10f8157d8f17cc26e21583a7"
    },
    {
      "sha": "57e46a6b48",
      "message": "(cleanup): Fix IDE0058, IDE0059, and IDE0060 lint violations (#233)",
      "date": "2026-03-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/233",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/57e46a6b48cea9220165622cea701b24f70dcc9c"
    },
    {
      "sha": "d7bc276df7",
      "message": "Add logging for insecure TLS client creation (#240)",
      "date": "2026-03-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/240",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d7bc276df78c59f44b72271e2902743f9a1f81e2"
    },
    {
      "sha": "605ea73f67",
      "message": "fix(java): optimize convertMapToKeyValueStringArray (#5603)",
      "date": "2026-03-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5603",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/605ea73f67b4197d877cb4d1ecfbcf03142e3c12"
    },
    {
      "sha": "06c12e8258",
      "message": "cleanup: replace \"OK\" string returns with void (#230)",
      "date": "2026-03-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/230",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/06c12e8258f394737c9168d9446fcd7575237c25"
    },
    {
      "sha": "27c957c987",
      "message": "(cleanup): Fix IDE0001 (simplify name) violations (#232)",
      "date": "2026-03-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/232",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/27c957c987d25e3845fb331e9b8c2b8746bb197d"
    },
    {
      "sha": "4993130efa",
      "message": "Add DNS and TLS tests (#215)",
      "date": "2026-03-20",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/215",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4993130efad7152428d9db8341def544f9ede4d8"
    },
    {
      "sha": "00d6eeace4",
      "message": "Cherry-pick release 2.3 JAVA/IAM changes to main (#5630)",
      "date": "2026-03-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5630",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/00d6eeace4a899ff905b2d6e16d6d54c729ed371"
    },
    {
      "sha": "90e2e6433a",
      "message": "security: address high priority issues (#228)",
      "date": "2026-03-19",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/228",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/90e2e6433a35b28ae86c4e8ea02b084e7a0f6a6b"
    },
    {
      "sha": "3b2b276af1",
      "message": "Address issues with tests in CI (#5625)",
      "date": "2026-03-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5625",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3b2b276af11bfd839a96bfae3350be43a82c99b7"
    },
    {
      "sha": "3c60ad6221",
      "message": "fix(consistency): change PingAsync return type from TimeSpan to ValkeyValue (#224)",
      "date": "2026-03-18",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/224",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/3c60ad6221462bfba660fdb1d7a7579e40b97a29"
    },
    {
      "sha": "ba8225810a",
      "message": "Fix incorrect XML doc comment on ClusterClientConfigurationBuilder, add new unit tests (#223)",
      "date": "2026-03-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/223",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ba8225810a586cf39949026dc7c353a471678c11"
    },
    {
      "sha": "2f50c8068e",
      "message": "Fix sleep usage to be compatible with trio backend (#5612)",
      "date": "2026-03-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5612",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2f50c8068eadd96cafb193ba3aa0a0d50b01e7e3"
    },
    {
      "sha": "2f50c8068e",
      "message": "Fix sleep usage to be compatible with trio backend (#5612)",
      "date": "2026-03-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5612",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2f50c8068eadd96cafb193ba3aa0a0d50b01e7e3"
    },
    {
      "sha": "9eeddadf28",
      "message": "cleanup: rename `WithDataBaseId` to `WithDatabaseId` (#222)",
      "date": "2026-03-16",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/222",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/9eeddadf285a99215f4598ca2e1c27968c30a688"
    },
    {
      "sha": "68c9e48278",
      "message": "CI: add note to avoid using GitHub runners for macOS ARM workflows (#5570)",
      "date": "2026-03-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5570",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/68c9e48278183ee4943e8bb0adfdef05c3021ce9"
    },
    {
      "sha": "148237d46d",
      "message": "Bump submodule (read only) and improve test reliability (#219)",
      "date": "2026-03-11",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/219",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/148237d46dfe3da08caa2c76229932e9890a92c8"
    },
    {
      "sha": "d1d7a85048",
      "message": "Updated attribution files for commit 8f8c3f76ffdc8bcefd140ac1b8e70bb165fcd53b (#5523)",
      "date": "2026-03-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5523",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d1d7a85048ec03d9628461606b7d20d951fa0fe1"
    },
    {
      "sha": "efd1992060",
      "message": "feat(core): Add OTel DB semantic convention attributes to command spans (#5413)",
      "date": "2026-03-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5413",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/efd1992060654876d61301d6159a3357f34b55ed"
    },
    {
      "sha": "8f8c3f76ff",
      "message": "Added PermissionDenied and AuthenticationError error to fail fast during topology calculation (#5515)",
      "date": "2026-03-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5515",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8f8c3f76ffdc8bcefd140ac1b8e70bb165fcd53b"
    },
    {
      "sha": "76e1221784",
      "message": "Bump redis.clients:jedis from 5.1.2 to 7.0.0 in /java (#4916)",
      "date": "2026-03-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4916",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/76e1221784eb92a75d6e93b6d0fef9383c19682d"
    },
    {
      "sha": "e54e65f0c7",
      "message": "feat(java): add cluster info & topology commands (#5433)",
      "date": "2026-03-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5433",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e54e65f0c7b0f808bc8e0542f354413d122b8efe"
    },
    {
      "sha": "585929499f",
      "message": "feat(node): Add DNS, TLS, and IP address tests (#5497)",
      "date": "2026-03-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5497",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/585929499f6697ed12fc03fff39198743cd76d76"
    },
    {
      "sha": "8f1f2740ac",
      "message": "feat(rust): Add DNS and TLS tests (#5436)",
      "date": "2026-03-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5436",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8f1f2740acc92834b1c635f02567b1d379c5fd65"
    },
    {
      "sha": "c06beea50e",
      "message": "Fixes for opentelemetry metrics (#5383)",
      "date": "2026-03-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5383",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c06beea50e4f4e30b47787e71f9d509b1c6cc67f"
    },
    {
      "sha": "52e7588062",
      "message": "Updated attribution files for commit 2e759e735013665c6b8ed7d1b06ee98eada7185d (#5501)",
      "date": "2026-03-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5501",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/52e7588062b96cb4e5d0da8b4f7e5602ebc86537"
    },
    {
      "sha": "ebe0fc6402",
      "message": "Fixed topology discovery flow not surfacing NOPERM errors (#5486)",
      "date": "2026-03-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5486",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/ebe0fc6402dc67db0e555d1713a79f0d40a89fc3"
    },
    {
      "sha": "933c0cbc8e",
      "message": "Read only mode (#5485)",
      "date": "2026-03-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5485",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/933c0cbc8e32239d2d1098ad45fa369a88ab948c"
    },
    {
      "sha": "61b18a29ad",
      "message": "test(java): add e2e test for cluster DNS failover (#5432)",
      "date": "2026-03-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5432",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/61b18a29adf579e5afe7adf126a72d1a14a678c7"
    },
    {
      "sha": "9d786bfaf6",
      "message": "Updated attribution files for commit 868398adcc8303307e13460faa3868b55f1b57f5 (#5461)",
      "date": "2026-03-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5461",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9d786bfaf6865adab4e1a8aed9ed50b9392f8c94"
    },
    {
      "sha": "57120965df",
      "message": "feat(node): propagate parent span context from Node.js OTel SDK to GLIDE (#5414)",
      "date": "2026-02-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5414",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/57120965dfbbb4898eb0c00cd248883e3ec180c6"
    },
    {
      "sha": "fe42c1e718",
      "message": "Bump io.lettuce:lettuce-core from 6.2.6.RELEASE to 7.0.0.RELEASE in /java (#4917)",
      "date": "2026-02-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4917",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fe42c1e7186f1ca4a37f6320440fc8cdcf4274bb"
    },
    {
      "sha": "cbb1791a1e",
      "message": "Updated attribution files for commit ed1d12bddf5b9c64d81a8dfd946a9a7e2e5d1ea3 (#5452)",
      "date": "2026-02-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5452",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/cbb1791a1e5c397b2cbe60fb132602c6da420b08"
    },
    {
      "sha": "7e260b4d4f",
      "message": "feat(java): Add DNS and TLS tests (#5419)",
      "date": "2026-02-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5419",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7e260b4d4fd37f0fe46442861c845fa2b8b172f1"
    },
    {
      "sha": "26ac6c94a0",
      "message": "feat(java): add stream commands to Jedis compatibility layer (#5289)",
      "date": "2026-02-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5289",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/26ac6c94a07b8b679b74bf09a907f0eb4b0d9b3c"
    },
    {
      "sha": "c1e72f6135",
      "message": "Updated attribution files for commit 5004718230396b2090214475251235da2d320518 (#5438)",
      "date": "2026-02-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5438",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c1e72f613508c0173a650625018656167836167e"
    },
    {
      "sha": "2ea4018f6d",
      "message": "fix(python): stabilize pubsub reconciliation interval flaky test (#5393)",
      "date": "2026-02-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5393",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2ea4018f6d0ce89acb3b08f6e4c464a053df8476"
    },
    {
      "sha": "5815754662",
      "message": "fix(node): stabilize flaky TLS certificate test startup (#5392)",
      "date": "2026-02-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5392",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/581575466230a835f7e38b1324138f3df8ec3a67"
    },
    {
      "sha": "3172ca18ed",
      "message": "feat(go): Add CLUSTER management commands (#5207)",
      "date": "2026-02-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5207",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3172ca18ed8074247822846ec57c6693ba688f47"
    },
    {
      "sha": "6f96c84f34",
      "message": "CORE: Track HELLO and AUTH state for reconnection (#5145)",
      "date": "2026-02-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5145",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6f96c84f34dfc2981fe5ee0f87b7784ec3407b7e"
    },
    {
      "sha": "22eb47cffd",
      "message": "feat(Go): Implement ACL commands (#5241)",
      "date": "2026-02-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5241",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/22eb47cffd042e6563b62be752d526b60ed27684"
    },
    {
      "sha": "2d62144352",
      "message": "feat(jedis-compatibility): add ACL commands using native GLIDE APIs (#5260)",
      "date": "2026-02-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5260",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/2d6214435233cf7f1d65afeccf5eb63d9afc451c"
    },
    {
      "sha": "f3f87d6db5",
      "message": "feat(jedis-compatibility): add set commands (#5274)",
      "date": "2026-02-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5274",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/f3f87d6db573da1a0b4bd34cda9a89d5b47739b5"
    },
    {
      "sha": "8b7f1c4b34",
      "message": "Bump dawidd6/action-download-artifact from 12 to 14 (#201)",
      "date": "2026-02-12",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/201",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/8b7f1c4b342c2f053210a51a310af886870e7249"
    },
    {
      "sha": "1227445f56",
      "message": "cleanup: remove `.vscode` files that should be untracked (#203)",
      "date": "2026-02-05",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/203",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/1227445f5616c15315b114953b9a7119e88aef63"
    },
    {
      "sha": "d1819f1747",
      "message": "Java: Add dynamic pubsub APIs and pubsub stats (#5269)",
      "date": "2026-02-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5269",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d1819f17470987907d4d3e3f25ca3986e2e0b940"
    },
    {
      "sha": "89603ca10e",
      "message": "Go: Add ALLOW_NON_COVERED_SLOTS to cluster scan (#5277)",
      "date": "2026-02-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5277",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/89603ca10e2015ec502a88d056242d6e7887e9ca"
    },
    {
      "sha": "1e70cb80eb",
      "message": "PHP: Update readme.md (#145)",
      "date": "2026-02-02",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/145",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/1e70cb80eb3c7240d358e0b0315a33f8de512408"
    },
    {
      "sha": "048ecb0568",
      "message": "- Add Windows (x86_64) platform support section to quickstart guide (#124)",
      "date": "2026-01-30",
      "repo": "valkey-glide-docs",
      "pr_url": "https://github.com/valkey-io/valkey-glide-docs/pull/124",
      "commit_url": "https://github.com/valkey-io/valkey-glide-docs/commit/048ecb0568e1e4925692194d874358afc0782ddb"
    },
    {
      "sha": "976cb03e24",
      "message": "Core: Disable aws-lc-rs CPU jitter entropy to fix TLS connection latency regression (#5223)",
      "date": "2026-01-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5223",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/976cb03e2472785438af1dc702c1ab65bbdd5852"
    },
    {
      "sha": "9927bf075f",
      "message": "Add pull request template (#200)",
      "date": "2026-01-29",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/200",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/9927bf075f31b46760c5c79e3ad9ef26dfe20e6d"
    },
    {
      "sha": "5496b40d1f",
      "message": "Enhance pull request template with additional sections (#5171)",
      "date": "2026-01-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5171",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5496b40d1f3cf528d9aed324778833bfb329b458"
    },
    {
      "sha": "d07e96b3c3",
      "message": "Python: Add OpenTelemetry support to sync client (#5204)",
      "date": "2026-01-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5204",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d07e96b3c35dac23208fcb7871eac489d5cf15c7"
    },
    {
      "sha": "b042876408",
      "message": "Python: Add inflight request limit support to sync client (#5201)",
      "date": "2026-01-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5201",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b04287640856483aea2d8e03d651a8f86e26342a"
    },
    {
      "sha": "706a7499e0",
      "message": "Core: Fix unnecessary unwrap() warning in connection.rs (#5215)",
      "date": "2026-01-23",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5215",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/706a7499e014d1261376c0a3c3599664411d76f2"
    },
    {
      "sha": "65ff249cb4",
      "message": "Core: Fix unnecessary unwrap() warning in test utilities (#5214)",
      "date": "2026-01-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5214",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/65ff249cb4ec3ee062d73cb9dd7ad620ace15162"
    },
    {
      "sha": "4b536a7540",
      "message": "feat: dynamic pub/sub 1 - update existing interface (#197)",
      "date": "2026-01-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/197",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/4b536a75402626d1e281f739c9a4629808ebba7a"
    },
    {
      "sha": "606fd7ffb5",
      "message": "cleanup: use `GuardClauses.ThrowIfCommandFlags` (#196)",
      "date": "2026-01-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/196",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/606fd7ffb54bcacd82212d7e0fc64c91f05ec8f0"
    },
    {
      "sha": "05ad906c3b",
      "message": "cleanup: Remove unnecessary ignored expression values with `await` (#195)",
      "date": "2026-01-22",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/195",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/05ad906c3bcce925c1d25e4252ef25753d6a9f5b"
    },
    {
      "sha": "8c5240aebf",
      "message": "feat(Java): Implement server management acl commands (#5132)",
      "date": "2026-01-15",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5132",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8c5240aebfe136601ed477eff56d46a6d1f92857"
    },
    {
      "sha": "608facc85b",
      "message": "[Python] Fix flaky test `test_tls_with_self_signed_certificate_succeeds` #4946 (#5054)",
      "date": "2026-01-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5054",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/608facc85b9a7adb357b55b6396d9f5e8fd95753"
    },
    {
      "sha": "003e35765d",
      "message": "[Python] Fix flaky test `test_tls_with_multiple_certificates_succeeds` #4950 (#5055)",
      "date": "2026-01-14",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5055",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/003e35765d0ed233d553e50e2f3961b3abc192ab"
    },
    {
      "sha": "15b3981a79",
      "message": "feat(go): enable go mod vendor support via CI generation (#5071)",
      "date": "2026-01-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5071",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/15b3981a79e095d8f382565a2fc547697f4c63a3"
    },
    {
      "sha": "59744fdcda",
      "message": "feat(java): Implement missing eval & script commands (#5125)",
      "date": "2026-01-09",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5125",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/59744fdcdab4a707e96b3f708a6052346a75e89f"
    },
    {
      "sha": "3122998f62",
      "message": "Python: add mTLS support (#5124)",
      "date": "2026-01-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5124",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/3122998f62e9b22e55b3ac64686769ce18b8d83d"
    },
    {
      "sha": "bd4d738fcf",
      "message": "Node: Fix `Failed to convert napi value Undefined into rust type u32` error (#5128)",
      "date": "2026-01-07",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5128",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/bd4d738fcff9c7adbb3093a418956a3bd087e6ce"
    },
    {
      "sha": "849e98ad60",
      "message": "docs: add redlock-universal to ecosystem (#5111)",
      "date": "2026-01-06",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5111",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/849e98ad60a7aa39fa5f9dbb3aa094b029b47f7f"
    },
    {
      "sha": "a90dc69660",
      "message": "test: Fix intermittent PubSub cluster test failures with retry logic (#169)",
      "date": "2026-01-06",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/169",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/a90dc69660890b63947c24be56ec3a4374490013"
    },
    {
      "sha": "b2c96790da",
      "message": "Add parameters to set mtls client cert and key (#5093)",
      "date": "2026-01-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5093",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b2c96790da1639ff23d68977c895548a5cdde9e9"
    },
    {
      "sha": "5b5184f5d9",
      "message": "fix(node): Increase TTL in SharedTests to prevent flaky set with options (#5063)",
      "date": "2026-01-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5063",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/5b5184f5d95ef0a29307184ebd4622979ccec314"
    },
    {
      "sha": "9e64c59cc3",
      "message": "[Python] Fix flaky test `test_sync_pubsub_exact_happy_path` (#5057)",
      "date": "2026-01-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5057",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/9e64c59cc31d188e21dd03f0adb4d4c47d9b8525"
    },
    {
      "sha": "aec33ddf16",
      "message": "Set options binary (#5047)",
      "date": "2026-01-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5047",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/aec33ddf16ff095edbb3ef601b90ac3b96376795"
    },
    {
      "sha": "a4957c9ae0",
      "message": "fix (python): handle cancelled requests gracefully (#5080)",
      "date": "2026-01-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5080",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/a4957c9ae0fb0fd8304ed858923ec436e07e6a5c"
    },
    {
      "sha": "d162de4428",
      "message": "(feat): Add TLS support for secure connections (#100)",
      "date": "2026-01-05",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/100",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/d162de44283de1b0e58178c90edf65b281066baf"
    },
    {
      "sha": "c83607e19c",
      "message": "Fix flaky PUBSUB pattern tests by making channel names deterministic (#4994)",
      "date": "2025-12-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4994",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c83607e19c3be9b36a782e3cea9466529398670b"
    },
    {
      "sha": "265b09347b",
      "message": "Adding remaining server commands, transaction commands in request_type.rs (#5079)",
      "date": "2025-12-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5079",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/265b09347b38f3de3342e16d5587d350f4433ae9"
    },
    {
      "sha": "ecf50be595",
      "message": "Add support for insecure TLS connections (#164)",
      "date": "2025-12-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/164",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ecf50be5958e51c80395e2dbe6b46f2a7862f51c"
    },
    {
      "sha": "ecf50be595",
      "message": "Add support for insecure TLS connections (#164)",
      "date": "2025-12-17",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/164",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/ecf50be5958e51c80395e2dbe6b46f2a7862f51c"
    },
    {
      "sha": "fae1488066",
      "message": "Add ACL commands in request_type.rs (#5027)",
      "date": "2025-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5027",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/fae1488066cbbe4b7121750273c2e9c2244f8009"
    },
    {
      "sha": "c1ada99b75",
      "message": "Update compatibility table with checkmarks (#5014)",
      "date": "2025-12-16",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5014",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/c1ada99b75b919e9df214a7dac421051f1d9eaee"
    },
    {
      "sha": "1aa1450ae4",
      "message": "(test): Extract common logic to `TestUtils` project (#161)",
      "date": "2025-12-15",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/161",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/1aa1450ae42c5fc46323e8817ada5b60d6d73b68"
    },
    {
      "sha": "8097a71957",
      "message": "Add links to the new GLIDE documentation site. (#5002)",
      "date": "2025-12-12",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5002",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8097a7195723ad8aa1185f7f36365a6ed8454a99"
    },
    {
      "sha": "8654ea83f5",
      "message": "Python: Add missing dependency `sniffio` (#5018)",
      "date": "2025-12-08",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5018",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8654ea83f59f3018ed02b4555c7f2493470f8212"
    },
    {
      "sha": "a6817d3d80",
      "message": "feat: Add TLS support for secure server connections (#159)",
      "date": "2025-12-08",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/159",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/a6817d3d80730b072ace6632a929943fcfbce813"
    },
    {
      "sha": "7eed47a22e",
      "message": "Cherry-picking: #5019 and #5022 from release-2.2 branch to main (#5025)",
      "date": "2025-12-04",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5025",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7eed47a22ec56fcc903b2b7df759cf56f9ec9002"
    },
    {
      "sha": "050bc2e179",
      "message": "Enabling client and connection commands in request_type.rs (#5013)",
      "date": "2025-12-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5013",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/050bc2e17948ff42e39284598b531e9789db4506"
    },
    {
      "sha": "87f8769765",
      "message": "Bump `valkey-glide` submodule (#157)",
      "date": "2025-11-28",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/157",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/87f876976551093dd391d907166c9032e5ff671a"
    },
    {
      "sha": "7951f3073f",
      "message": "Enabling cluster commands in request_type file (#5010)",
      "date": "2025-11-27",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5010",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7951f3073fbe29d39535f4ae3bdf42108c38b631"
    },
    {
      "sha": "af22b77bcd",
      "message": "Adding support for module commands (#5004)",
      "date": "2025-11-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5004",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/af22b77bcd812411d495766f0c403fccaee3de1a"
    },
    {
      "sha": "8b555e6ace",
      "message": "Add `git-secrets-scan` workflow (#4983)",
      "date": "2025-11-26",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4983",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/8b555e6aceeb04270d1047a515444bde27f24fb0"
    },
    {
      "sha": "116eb05ec7",
      "message": "Add `git-secrets-scan` workflow (#146)",
      "date": "2025-11-25",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/146",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/116eb05ec7c7d9387b27f5d25fd3084bbedd7a11"
    },
    {
      "sha": "d677f1635f",
      "message": "Core: Fix rust benchmark for unmaintained advisory (#5000)",
      "date": "2025-11-21",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/5000",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d677f1635fcd5ce3351a98fffd0c17c25b39e206"
    },
    {
      "sha": "00397f3b29",
      "message": "Add support for engine version 9.0 in README (#4968)",
      "date": "2025-11-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4968",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/00397f3b29fdca3674990d7d293dd8c55d3be3e7"
    },
    {
      "sha": "13a481747a",
      "message": "fix(go/test): Stabilize TestScriptKill by replacing sleep with polling loop (#4908)",
      "date": "2025-11-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4908",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/13a481747afeac4f720e013bc23a484bb5d4ac42"
    },
    {
      "sha": "e279f881db",
      "message": "README.md - remove extraneous whitespace (#4967)",
      "date": "2025-11-13",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4967",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e279f881db1bce8cc2ec13a21e30c6f90fdc27b6"
    },
    {
      "sha": "1308018e4f",
      "message": "refactor: Replace duplicated command flag error messages with centralized method (#136)",
      "date": "2025-11-07",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/136",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/1308018e4fd6b4da3ce27a3c7a7720868aaee0a1"
    },
    {
      "sha": "92ec81bc6b",
      "message": "CI: Increase timeout (#4943)",
      "date": "2025-11-05",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4943",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/92ec81bc6b2918981a5a0938201f552b7a76bc6f"
    },
    {
      "sha": "d4840243b6",
      "message": "Fix Test Failure - `TestScanAsync_InvalidCursorId` (#133)",
      "date": "2025-11-05",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/133",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/d4840243b67774a821ca048456d476a663ea6f4c"
    },
    {
      "sha": "d933d2fd10",
      "message": "GO: Add TLS Custom Root Certificate Support for Go Client (#4921)",
      "date": "2025-11-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4921",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d933d2fd10561f3c38f067475eeec306d9ee5964"
    },
    {
      "sha": "d933d2fd10",
      "message": "GO: Add TLS Custom Root Certificate Support for Go Client (#4921)",
      "date": "2025-11-03",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4921",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d933d2fd10561f3c38f067475eeec306d9ee5964"
    },
    {
      "sha": "22efa8c12c",
      "message": "Python: Add Custom Root Certificate Support for Python TLS Connections (#4930)",
      "date": "2025-11-01",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4930",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/22efa8c12c23dac41214cf68168a554df9796554"
    },
    {
      "sha": "6ac8b6a22c",
      "message": "tests(pubsub): deflake test_pubsub_combined_exact_and_pattern_one_client by making channel names unique per index (#4880)",
      "date": "2025-10-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4880",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6ac8b6a22cdffc49b6137306c844e9f8dc956269"
    },
    {
      "sha": "d396317e80",
      "message": "Core support for custom certs (#4909)",
      "date": "2025-10-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4909",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/d396317e805a594128f272718bb1d0524caedf30"
    },
    {
      "sha": "74e7fbf4ed",
      "message": "[DOC] Fix minor grammatical issue in README.md (#4938)",
      "date": "2025-10-30",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4938",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/74e7fbf4ed58312ea3a527d8444a4957cb8e507d"
    },
    {
      "sha": "79bed22e96",
      "message": "Stabilize flaky PUBSUB multi-client test by waiting for subscriptions (#4888)",
      "date": "2025-10-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4888",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/79bed22e96b1dc21428e963f3be08b14cd5bfc7f"
    },
    {
      "sha": "114e07618e",
      "message": "Bump submodule and fix `TestKeyCopyAsync` test (#119)",
      "date": "2025-10-28",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/119",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/114e07618e2891adc763004a3c426210c70d8676"
    },
    {
      "sha": "afe3ac34f9",
      "message": " Fix: LOLWUT Tests and Add Version 9 Support (#4907)",
      "date": "2025-10-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4907",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/afe3ac34f9bf1227e599bf5adcdce1380be96752"
    },
    {
      "sha": "afe3ac34f9",
      "message": " Fix: LOLWUT Tests and Add Version 9 Support (#4907)",
      "date": "2025-10-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4907",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/afe3ac34f9bf1227e599bf5adcdce1380be96752"
    },
    {
      "sha": "afe3ac34f9",
      "message": " Fix: LOLWUT Tests and Add Version 9 Support (#4907)",
      "date": "2025-10-24",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4907",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/afe3ac34f9bf1227e599bf5adcdce1380be96752"
    },
    {
      "sha": "52b21f8cb8",
      "message": "Fix Unit Test Lint Errors (#116)",
      "date": "2025-10-24",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/116",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/52b21f8cb80f98ff9dc8260715161946ea4e8066"
    },
    {
      "sha": "7ddb780aef",
      "message": "Python: Fix adds missing py.typed markers to python modules (#4873)",
      "date": "2025-10-10",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4873",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/7ddb780aef9a85c5379bae27f742376dc804c079"
    },
    {
      "sha": "e038dc8db1",
      "message": "Fix for CI build on MUSL (#4819)",
      "date": "2025-09-29",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4819",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e038dc8db185c944a55d48679e8fd383091c3ec1"
    },
    {
      "sha": "a511dfc0e3",
      "message": "Increase Timeouts across the board to handle resource-constrained matrix tests (#86)",
      "date": "2025-09-23",
      "repo": "valkey-glide-csharp",
      "pr_url": "https://github.com/valkey-io/valkey-glide-csharp/pull/86",
      "commit_url": "https://github.com/valkey-io/valkey-glide-csharp/commit/a511dfc0e369b00cc20a98c5ea5db92c79853f20"
    },
    {
      "sha": "73f678406d",
      "message": "README updates for 2.1 release (#4763)",
      "date": "2025-09-22",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4763",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/73f678406d4fb980022005cf623ff775ba9e2bf8"
    },
    {
      "sha": "b3f638f790",
      "message": "Util: Fix cluster manager flaky function `is_address_already_in_use()` (#4727)",
      "date": "2025-09-19",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4727",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b3f638f790449974aec24d83da7da23dce0e0a0f"
    },
    {
      "sha": "6121b7d9e5",
      "message": "Fix ORT/scancode errors (#49)",
      "date": "2025-09-19",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/49",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/6121b7d9e5057b32fcba085f2b96f32ec17fb3df"
    },
    {
      "sha": "db24ca450d",
      "message": "Resolve Rust lint issues (#4758)",
      "date": "2025-09-18",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/4758",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/db24ca450d28a0aac58741ad90a1556b087031ec"
    },
    {
      "sha": "ca014f49b2",
      "message": "Exclude protobuf generated directories from PHPCS (#47)",
      "date": "2025-09-18",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/47",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/ca014f49b27cec9d128f6f8159d74e0f712b50c2"
    },
    {
      "sha": "818d8f5b5d",
      "message": "CI: Fix test-pie CI on mac (#44)",
      "date": "2025-09-16",
      "repo": "valkey-glide-php",
      "pr_url": "https://github.com/valkey-io/valkey-glide-php/pull/44",
      "commit_url": "https://github.com/valkey-io/valkey-glide-php/commit/818d8f5b5d69321467a2c682f040a5f3c6a5827a"
    }
  ]
}

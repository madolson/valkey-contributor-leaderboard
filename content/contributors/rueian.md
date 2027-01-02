{
  "title": "rueian",
  "login": "rueian",
  "avatar_url": "https://avatars.githubusercontent.com/u/2727535?v=4",
  "score": 108,
  "commit_count": 9,
  "review_count": 99,
  "repos": [
    "valkey",
    "valkey-doc",
    "valkey-glide",
    "valkey-go",
    "valkey-operator"
  ],
  "commit_list": [
    {
      "sha": "edecf1be7a",
      "message": "perf: pipeline getNodeState to save valkey roundtrips (#195)",
      "date": "2026-05-26",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/195",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/edecf1be7aa31e62777892cb622b37306a20d7a7"
    },
    {
      "sha": "c6af7b1ba4",
      "message": "Update valkey-go's client_capa_redirect feature (#369)",
      "date": "2025-10-13",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/369",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/c6af7b1ba4faca99df13ae3e9627037543a1e6f1"
    },
    {
      "sha": "b0411b7e8b",
      "message": "Go: fix unsafe precondition violation for slice::from_raw_parts (#3351)",
      "date": "2025-03-17",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3351",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/b0411b7e8b88d127da377c4ea583509366f9524a"
    },
    {
      "sha": "e516f0b38f",
      "message": "Go: fix data race on the coreClient with `sync.Mutex` and a channel map (#3236)",
      "date": "2025-02-28",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3236",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/e516f0b38f52fda390928ab3783afdb32291377f"
    },
    {
      "sha": "6b46401130",
      "message": "Go: Fix channel passing from Go to Rust by using `runtime.Pinner` or `cgo.Handle` (#3208)",
      "date": "2025-02-25",
      "repo": "valkey-glide",
      "pr_url": "https://github.com/valkey-io/valkey-glide/pull/3208",
      "commit_url": "https://github.com/valkey-io/valkey-glide/commit/6b464011307c8c1bd3bdb645bfd6ebf2d337432a"
    },
    {
      "sha": "0a89571dcc",
      "message": "Skip logreqres on tests for the HELLO command (#1528)",
      "date": "2025-01-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1528",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0a89571dccc5ac007a9fbbda99c5e47dff615227"
    },
    {
      "sha": "dc4628d444",
      "message": "Add `availability_zone` to the HELLO command history (#1524)",
      "date": "2025-01-08",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1524",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dc4628d444cdc871b2e009b8de523451d17c795a"
    },
    {
      "sha": "5453dd4814",
      "message": "Add availability_zone to the HELLO command documentation (#208)",
      "date": "2025-01-08",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/208",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/5453dd48146e73d77bdc2c5433c14e179515a3e9"
    },
    {
      "sha": "3b52186b6a",
      "message": "Add `availability_zone` to the HELLO response (#1487)",
      "date": "2025-01-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1487",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3b52186b6a6199884edf447c52828d5ca882142f"
    }
  ],
  "review_list": [
    {
      "sha": "35cd3e359d",
      "message": "feat(cmds): add CLUSTER FLUSHSLOT and Valkey 9.x cluster and sentinel options (#279)",
      "date": "2027-01-01",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/279",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/35cd3e359d08da6a6abd1f10cdb0c21af3b1d1e1"
    },
    {
      "sha": "6563f5b634",
      "message": "test: add e2e tests for Valkey 8.0-9.2 commands and cluster-databases (#263)",
      "date": "2026-12-29",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/263",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/6563f5b6349b6799b83701400d6fc975d52987e1"
    },
    {
      "sha": "16582244c6",
      "message": "docs(valkeycompat): add go-redis to valkey-go migration guide (#260)",
      "date": "2026-12-29",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/260",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/16582244c67f16db561099ba71199e19209afdee"
    },
    {
      "sha": "9a40bcf1e7",
      "message": "fix: preserve transaction boundaries during ConnLifetime recovery (#251)",
      "date": "2026-12-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/251",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/9a40bcf1e7f8f295ed3adb9bfd188d3f618b701a"
    },
    {
      "sha": "05c0699f6b",
      "message": "docs: add security scanning and benchmarking guides (#261)",
      "date": "2026-12-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/261",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/05c0699f6b142aae6364187feada14fb6e649027"
    },
    {
      "sha": "6bd229bfe3",
      "message": "fix(om): do not write an empty hash field for versionless schemas (#258)",
      "date": "2026-12-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/258",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/6bd229bfe30babbfd8cced45bfbf6c1ba95192d5"
    },
    {
      "sha": "e697bb3e2a",
      "message": "fix: don't recycle dedicated DoMulti commands before a retry (#265)",
      "date": "2026-12-18",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/265",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/e697bb3e2aacb6f1bd90ce988ebf250a60988ae9"
    },
    {
      "sha": "eb7b0bc820",
      "message": "feat(valkeycompat): add Valkey 9.2 command APIs, ErrNoScript and XReadArgs.ID (#248)",
      "date": "2026-12-18",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/248",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/eb7b0bc8202c31872fe3923fc4c3e9391cc02e9b"
    },
    {
      "sha": "4cb42c3b36",
      "message": "fix(mux): close a wire that was dialed while the mux was closing (#249)",
      "date": "2026-12-16",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/249",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/4cb42c3b366bf4390159594207d3deb6f999acca"
    },
    {
      "sha": "7619d62bdd",
      "message": "fix: keep integer map keys in ToAny, AsStrMap and AsIntMap (#250)",
      "date": "2026-12-15",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/250",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/7619d62bdd98036fdc9f26a6717b8c061ddc376b"
    },
    {
      "sha": "8efcc58db9",
      "message": "feat(cluster): learn slot owners from MOVED replies (#209)",
      "date": "2026-12-14",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/209",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/8efcc58db98a84c3954c7ada81e91fb9ca816895"
    },
    {
      "sha": "46ecfc56e5",
      "message": "fix: apply default dial timeout and keepalive to sentinel connections (#253)",
      "date": "2026-12-14",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/253",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/46ecfc56e5b544c71f273df7d7046ea3653d7ce2"
    },
    {
      "sha": "0b92ce7688",
      "message": "feat: opt in to closing the connection on a protocol bug, and name the reply (#256)",
      "date": "2026-12-13",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/256",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/0b92ce7688335a64b28ce1d2ef050624bbcc5232"
    },
    {
      "sha": "b5a0d20736",
      "message": "feat(valkeycompat): add IFEQ setters, XAutoClaimWithDeleted and StringCmd.Scan (#244)",
      "date": "2026-12-12",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/244",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/b5a0d2073653cf5ff673176e5dc7e72e49a66626"
    },
    {
      "sha": "b5a0d20736",
      "message": "feat(valkeycompat): add IFEQ setters, XAutoClaimWithDeleted and StringCmd.Scan (#244)",
      "date": "2026-12-12",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/244",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/b5a0d2073653cf5ff673176e5dc7e72e49a66626"
    },
    {
      "sha": "f925a2764c",
      "message": "docs: refresh the benchmark comparison with go-redis and GLIDE (#237)",
      "date": "2026-12-12",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/237",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/f925a2764c93ef0b61b4459a34a2bd9944ff8e7b"
    },
    {
      "sha": "ea9d599bf2",
      "message": "test(valkeycompat): port missing go-redis specs and gate specs by server version (#243)",
      "date": "2026-12-11",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/243",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/ea9d599bf22439f6af6e6c8a276694948df75c1a"
    },
    {
      "sha": "572c49c216",
      "message": "feat(valkeyotelgcp): add a ready-made Cloud Monitoring dashboard (#245)",
      "date": "2026-12-11",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/245",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/572c49c216614c248752a5a875b48e93b9c28f4c"
    },
    {
      "sha": "37d4210032",
      "message": "fix(om): strip json tag options when parsing struct schema (#236)",
      "date": "2026-12-06",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/236",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/37d4210032247ff0a204c6377a6347002df4cfa4"
    },
    {
      "sha": "d1c0e313ce",
      "message": "fix(valkeylock): guard prefix and slot bounds in onInvalidations (#235)",
      "date": "2026-12-06",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/235",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/d1c0e313ce2914500ee2f7817151d349f3eb80e3"
    },
    {
      "sha": "684db6f4e8",
      "message": "Feature/memorystore command compatibility (#239)",
      "date": "2026-12-04",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/239",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/684db6f4e8fde13173fd91b0ad6393582e0407f4"
    },
    {
      "sha": "684db6f4e8",
      "message": "Feature/memorystore command compatibility (#239)",
      "date": "2026-12-04",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/239",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/684db6f4e8fde13173fd91b0ad6393582e0407f4"
    },
    {
      "sha": "ef5c84be86",
      "message": "chore(deps): bump the go_modules group across 2 directories with 1 update (#238)",
      "date": "2026-12-03",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/238",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/ef5c84be8641380991fa4ee672d8b8eb8c9a1d57"
    },
    {
      "sha": "9690ecc478",
      "message": "feat(valkeyotelgcp): send valkey-go telemetry to Cloud Monitoring and Cloud Trace (#225)",
      "date": "2026-12-03",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/225",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/9690ecc4787b99a448eba970033d8129ed8e91eb"
    },
    {
      "sha": "18e6b7b562",
      "message": "fix(valkeycompat): unwatch keys when the Watch callback returns (#212)",
      "date": "2026-12-03",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/212",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/18e6b7b562ee349813399b977aa5d64bb2dd222d"
    },
    {
      "sha": "93303d1b00",
      "message": "feat(valkeygcp): support other IAM identities, ACL usernames and IAM error backoff (#219)",
      "date": "2026-12-02",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/219",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/93303d1b0079b12683b4a1f0404707886a38db9b"
    },
    {
      "sha": "afd540d699",
      "message": "feat(valkeyotel): tag DoCache/DoMultiCache duration samples with db.cache.source (#218)",
      "date": "2026-12-02",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/218",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/afd540d699a7690a0a88869a254da23cd1d81ee9"
    },
    {
      "sha": "215a50d95d",
      "message": "feat(valkeygcp): add zone-aware replica reads and read-your-writes (#213)",
      "date": "2026-12-02",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/213",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/215a50d95dbce6bba2c034fdb6590d9786d8ae60"
    },
    {
      "sha": "30c92f1ea6",
      "message": "feat(valkeygcp): add Token Auth (WithTokenAuth) (#223)",
      "date": "2026-11-28",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/223",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/30c92f1ea6a35e8e11440435c0bd0eeb6a3ea678"
    },
    {
      "sha": "f06b7e13b5",
      "message": "feat(valkeygcp): back off redials to an address that just failed (#224)",
      "date": "2026-11-28",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/224",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/f06b7e13b5524f20e507d7d2fbe5448528a7b766"
    },
    {
      "sha": "1306457520",
      "message": "docs(valkeygcp): document in-transit encryption (TLS) with ClientOption.TLSConfig (#220)",
      "date": "2026-11-27",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/220",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/1306457520707d716441a51a7deb99a6d3d9f48c"
    },
    {
      "sha": "da4bbc1b82",
      "message": "fix(valkeygcp): keep the discovery endpoint refresh when other cluster settings are set (#222)",
      "date": "2026-11-23",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/222",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/da4bbc1b821bb6f11226cf79644e2a7eecb09b21"
    },
    {
      "sha": "b9aeeb1d1d",
      "message": "docs: drop the outdated Google Cloud Memorystore caching note (#230)",
      "date": "2026-11-22",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/230",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/b9aeeb1d1dd85f8089c204791c8c473e4ff82fd6"
    },
    {
      "sha": "f5c6d2b9b7",
      "message": "feat(valkeygcp): add IAM authentication for Memorystore for Valkey (#215)",
      "date": "2026-11-07",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/215",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/f5c6d2b9b7b455df510149a5d3e1a2f75bbc85a2"
    },
    {
      "sha": "a23e13016e",
      "message": "ci: compare benchmarks on every PR and chart main on gh-pages (#190)",
      "date": "2026-11-01",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/190",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/a23e13016ef029df8f7c092bf7e3202dfd5b0192"
    },
    {
      "sha": "9e20d6f07c",
      "message": "fix: send MIGRATE and CLIENT PAUSE timeouts in milliseconds (#214)",
      "date": "2026-10-31",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/214",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/9e20d6f07cf643bc94c25ebf7c39df0184e55f95"
    },
    {
      "sha": "57bab73f98",
      "message": "fix: dial every cluster conn with READONLY when SendToReplicas is set (#205)",
      "date": "2026-10-23",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/205",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/57bab73f98652c8368e47d0032ddadf02029835a"
    },
    {
      "sha": "1567f73fd2",
      "message": "Do not let distinct commands share one client-side cache entry (#210)",
      "date": "2026-10-21",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/210",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/1567f73fd2545624f4b842df904aaeaa40b349d7"
    },
    {
      "sha": "273c8faf71",
      "message": "Xnack command (#199)",
      "date": "2026-10-21",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/199",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/273c8faf71a0db145cd7b23ee6d86c485bdfa2aa"
    },
    {
      "sha": "f00eae4a1f",
      "message": "fix: stop pipe timers on closed pipes and order their construction (#206)",
      "date": "2026-10-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/206",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/f00eae4a1f26745ed2578eebd47e93af446b3734"
    },
    {
      "sha": "3ca7cfe221",
      "message": "feat(valkeycompat): add Wait and WaitAOF command compatibility (#202)",
      "date": "2026-10-18",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/202",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/3ca7cfe2213c30337fde4c9d4e83d6a6e702ba61"
    },
    {
      "sha": "48112faa28",
      "message": "Feat/structured acl api (#187)",
      "date": "2026-10-13",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/187",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/48112faa28a9ce78771918e28a6a08a1a3bdc825"
    },
    {
      "sha": "29a282ac63",
      "message": "fix: do not start the reader when the sync path fails (#203)",
      "date": "2026-10-09",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/203",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/29a282ac63013d09bc5a944e1556b8889c7993fa"
    },
    {
      "sha": "a4e5fe300a",
      "message": "valkeylimiter: add GCRA rate limiting strategy and valkeycompatrate package (#176)",
      "date": "2026-10-09",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/176",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/a4e5fe300a46ba97483de4ecd09b7e5c9ade50ef"
    },
    {
      "sha": "1d5dcf601c",
      "message": "feat: add MUnlink helper (#197)",
      "date": "2026-10-04",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/197",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/1d5dcf601c112e0a790070715c4d6b556e17789b"
    },
    {
      "sha": "b552b5c290",
      "message": "docs: add the stream methods to the valkeyhook example (#195)",
      "date": "2026-09-27",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/195",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/b552b5c2900813fc41d75e32b1234e18cdea356c"
    },
    {
      "sha": "894a46ac16",
      "message": "fix: NewClient must not return a typed-nil Client on construction errors (#192)",
      "date": "2026-09-26",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/192",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/894a46ac1605f53cdb32a62201a67804cd603542"
    },
    {
      "sha": "b7c8e2e9a5",
      "message": "emit trace attributes for cache hits (#189)",
      "date": "2026-09-26",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/189",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/b7c8e2e9a5bf4fdef66586df8a14e953df1b7efa"
    },
    {
      "sha": "a588ccc65c",
      "message": "fix(valkeyaside): the deadlock during a FLUSHDB/FLUSHALL (#185)",
      "date": "2026-09-22",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/185",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/a588ccc65c0b6ca8a68d71ddf55b1e3cfcefad79"
    },
    {
      "sha": "64ddda3b87",
      "message": "feat(cluster): add ClusterScanner helper and ClusterScanEntry (#172)",
      "date": "2026-09-22",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/172",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/64ddda3b87a417c0bd5097953287508bd25b0a53"
    },
    {
      "sha": "fb246d5773",
      "message": "feat(valkeycompat): add latency and latencyReset (#169)",
      "date": "2026-09-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/169",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/fb246d57738cc77dd44361863cd7c1b42f7077cb"
    },
    {
      "sha": "5a2430a293",
      "message": "add MSetEx compatibility (#164)",
      "date": "2026-09-18",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/164",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/5a2430a29343406fdae8f3d2e8835827b9ebf510"
    },
    {
      "sha": "4a7ba2a5fb",
      "message": "docs: fix the Receive cleanup and parse-error examples (#182)",
      "date": "2026-09-16",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/182",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/4a7ba2a5fba1d5b1b6f2f04099b8b5e5af27a4f1"
    },
    {
      "sha": "12c94e09bd",
      "message": "perf(cluster): consolidate keyless commands onto one conn on retry (#180)",
      "date": "2026-09-13",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/180",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/12c94e09bdb51eb72a7ede853827ea98a769ef24"
    },
    {
      "sha": "737e583f6b",
      "message": "feat(cluster): add opt-in PreferClusterShards to use CLUSTER SHARDS before version 8 (#181)",
      "date": "2026-09-13",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/181",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/737e583f6b71fe56ac9e1a3ef8bd188a2f0053a5"
    },
    {
      "sha": "471343adf5",
      "message": "valkeycompat: add ReplicaOf command support to adapter, pipeline (#168)",
      "date": "2026-09-12",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/168",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/471343adf5e04af19a9ca6181af258557bbe8514"
    },
    {
      "sha": "d745f13865",
      "message": "provide ser/de funcs with context and cache key (#170)",
      "date": "2026-09-12",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/170",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/d745f138653c84b6eda109f123650dcff151afef"
    },
    {
      "sha": "9b73f94f30",
      "message": "valkeycompat: add SlowLogLen support for adapter and pipeline (#167)",
      "date": "2026-09-10",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/167",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/9b73f94f30693fac4e2564e8ac06282ce4df333a"
    },
    {
      "sha": "8da691f17b",
      "message": "fix(cluster): re-pick unfinished commands between retry iterations (#151)",
      "date": "2026-09-10",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/151",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/8da691f17b2867cf977b75d340689f78f504768f"
    },
    {
      "sha": "9767656cac",
      "message": "feat(cluster): add CLUSTERSCAN command definition and builders (#171)",
      "date": "2026-09-09",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/171",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/9767656cac6436d9577d62f1aa388d4c49b4fe61"
    },
    {
      "sha": "82d8608a02",
      "message": "feat(valkeycompat): add SetFromBuffer for go-redis parity (#165)",
      "date": "2026-09-09",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/165",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/82d8608a0282a92ae14d50681e8feee809d1b26d"
    },
    {
      "sha": "92ebbc1f41",
      "message": "GetToBuffer code latest changes (#158)",
      "date": "2026-09-07",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/158",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/92ebbc1f41cb127501a2524d64591bf1063c623d"
    },
    {
      "sha": "32e48cc2ad",
      "message": "Add InfoMap compatibility in Valkey-go (#163)",
      "date": "2026-09-06",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/163",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/32e48cc2adcbdba7209798208176ba3f44460bfd"
    },
    {
      "sha": "51d0e8ceda",
      "message": "fix(cluster): close conns added to c.conns while _refresh is unlocked (#161)",
      "date": "2026-09-02",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/161",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/51d0e8ceda26e22655dadd074606b4b057adae97"
    },
    {
      "sha": "2cd21e3893",
      "message": "feat: add MSetEX helper (#156)",
      "date": "2026-08-31",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/156",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/2cd21e38937fe54c8017dd6ce29c097fde408fcb"
    },
    {
      "sha": "52f25e3b3a",
      "message": "fix(pipe): avoid nil cache panic with disabled static-TTL multi-cache (#150)",
      "date": "2026-08-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/150",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/52f25e3b3a975d5f48ce7cecc6587256d3ff5468"
    },
    {
      "sha": "068e49597a",
      "message": "feat: add Close method to valkeylimiter (#149)",
      "date": "2026-08-09",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/149",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/068e49597a62db8e0fee6570ec977cbcf13c2ba0"
    },
    {
      "sha": "a7663c3f22",
      "message": "Expose and Use Constructors for ValkeyResults rather than Unsafe Pointer Conversions (#147)",
      "date": "2026-07-15",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/147",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/a7663c3f22433b0e5b90738a2982ebd9828dcd62"
    },
    {
      "sha": "57e4802fd4",
      "message": "Add remaining commands to valkeycompatmock (#137)",
      "date": "2026-06-27",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/137",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/57e4802fd4d12263fa15fe1edef7f32477fdae6d"
    },
    {
      "sha": "0b96488863",
      "message": "Distribute # of calls to server during topology refresh (#141)",
      "date": "2026-06-16",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/141",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/0b96488863fa90c3e2d852810672babcfbb3d886"
    },
    {
      "sha": "4e9b84e47a",
      "message": "opt-in static-TTL client-side cache (skip MULTI/PTTL/EXEC, 2-cmd wire) (#143)",
      "date": "2026-06-15",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/143",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/4e9b84e47a2cf481e6402487003b4646eccf74ca"
    },
    {
      "sha": "873127484c",
      "message": "valkeycompat: fall back to `redis` struct tag for go-redis compatibility (#138)",
      "date": "2026-05-21",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/138",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/873127484c04836551183b675ac6e4ac967f97d7"
    },
    {
      "sha": "01972143af",
      "message": "docs: update SendToReplicas examples in readme (#135)",
      "date": "2026-05-13",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/135",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/01972143af5c9dc044fc67c482e2ce21f22ac228"
    },
    {
      "sha": "15edca2217",
      "message": "Pin dependencies in GitHub Workflows and dockertest.sh (#132)",
      "date": "2026-05-09",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/132",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/15edca2217bb0141b439f0fefcfbbb4f53f75b91"
    },
    {
      "sha": "a87459a484",
      "message": "Call hmset from valkeycompat hmset (#128)",
      "date": "2026-04-18",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/128",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/a87459a484e11a689974834608ed6c267d4b5a06"
    },
    {
      "sha": "df9bebbb23",
      "message": "Make Pipeliner be a Cmdable instead of CoreCmdable (#126)",
      "date": "2026-04-11",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/126",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/df9bebbb2393a15bfe1f8da77a170eaa66f296fe"
    },
    {
      "sha": "227a6ba72f",
      "message": "Unify CacheCompat to use value receivers. (#120)",
      "date": "2026-03-08",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/120",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/227a6ba72ff619a454f1a7a85de6f3cc9a871b82"
    },
    {
      "sha": "833625daaf",
      "message": "fix: #111 #112 (#116)",
      "date": "2026-03-03",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/116",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/833625daafb092a1d617eb63b37951e14bfc93f0"
    },
    {
      "sha": "410437b7a8",
      "message": "feat(otel): Reduce cache hit/miss allocs (#117)",
      "date": "2026-02-26",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/117",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/410437b7a84fad672d5b0cf1716e260c40a26a51"
    },
    {
      "sha": "5fb014b365",
      "message": "style(gofix): Apply `go fix` (#115)",
      "date": "2026-02-22",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/115",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/5fb014b365197576961ac353727b41fd685d359b"
    },
    {
      "sha": "cd4d3d3466",
      "message": "feat(otel): Optimize metrics recording (#110)",
      "date": "2026-02-20",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/110",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/cd4d3d34664fd0456fd1b500e0b78097c7460e21"
    },
    {
      "sha": "96d12e3429",
      "message": "fix: race condition in Lua script SHA-1 loading (#108)",
      "date": "2026-02-02",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/108",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/96d12e3429ec743da635b175dba7a97d049ccdf1"
    },
    {
      "sha": "77aa0ab14c",
      "message": "feat: add ability to get AZ from an INFO command (#105)",
      "date": "2026-01-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/105",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/77aa0ab14c9481474f17e4a12e896b785c2b9911"
    },
    {
      "sha": "05f746de79",
      "message": "fix: valkeycompat NewAdapter sets maxp incorrectly (#102)",
      "date": "2025-12-31",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/102",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/05f746de793ffe435ba165f0feaae3141592d334"
    },
    {
      "sha": "d8b00ff9ee",
      "message": "Set `server.*` attrs in more cases (#95)",
      "date": "2025-12-19",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/95",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/d8b00ff9ee0a256d24612323746a66878f36ac71"
    },
    {
      "sha": "427e84058d",
      "message": "feat: Add MaxMovedRedirections option to prevent infinite redirect loops (#92)",
      "date": "2025-12-03",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/92",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/427e84058df04c8fa4f1da5739616b35b4b0aed0"
    },
    {
      "sha": "05bd542b17",
      "message": "Add atomic slot migration commands for Valkey 9.0 (#88)",
      "date": "2025-11-13",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/88",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/05bd542b17f33e2e813d8dc4b68678baf2c1e141"
    },
    {
      "sha": "b219bd1ace",
      "message": "Valkeyotel cache key pattern (#87)",
      "date": "2025-11-13",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/87",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/b219bd1acee4e13d1e413fd023b02d7f08d87fee"
    },
    {
      "sha": "183878e224",
      "message": "feat : add all Valkey 8.1/9.0 filters to CLIENT LIST and Client KILL (#83)",
      "date": "2025-10-04",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/83",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/183878e224665f20b85f8d0ad3d684ad6172cb45"
    },
    {
      "sha": "65c2a6a53a",
      "message": "feat: client capa redirect (#82)",
      "date": "2025-10-01",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/82",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/65c2a6a53a5fff0822f469b5e8cc6dacc143632f"
    },
    {
      "sha": "38ea07007f",
      "message": "fix redirections that happen for cmds with InitSlot (#80)",
      "date": "2025-09-24",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/80",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/38ea07007f052324423dbd19eb3c559d8110a281"
    },
    {
      "sha": "d4865cbdee",
      "message": "Support new DELIFEQ command #67 (#70)",
      "date": "2025-08-25",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/70",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/d4865cbdee31fe21eaebf5b567ee7aa3e8a60836"
    },
    {
      "sha": "0386cc0245",
      "message": "Update README.md to reflect algorithm used (#64)",
      "date": "2025-08-10",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/64",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/0386cc02456ee57c070f5da133acfd1a42191d01"
    },
    {
      "sha": "39c6d451c5",
      "message": "fix(pipeline): clear placeholder pipeline error after execution (#61)",
      "date": "2025-07-28",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/61",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/39c6d451c54fc107f6d670aeda8796af5f67d4bd"
    },
    {
      "sha": "021a1bafa8",
      "message": "Return a singleClient instance even when Dial fails if ForceSingleClient is true (#58)",
      "date": "2025-07-10",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/58",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/021a1bafa87cbc3928705ed1e962aedc121631e3"
    },
    {
      "sha": "bb44796393",
      "message": "docs: update valkeylock comment (#57)",
      "date": "2025-07-04",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/57",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/bb44796393dda0da3c5abd6d8a8d241adbd65cfb"
    },
    {
      "sha": "14a7de54d6",
      "message": "Spelling (#53)",
      "date": "2025-06-12",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/53",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/14a7de54d6daa157cc00115f621325186311ae42"
    },
    {
      "sha": "f68a678f7c",
      "message": "Ensure deterministic routing in _pickMulti and _pickMultiCache (#52)",
      "date": "2025-06-10",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/52",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/f68a678f7c413b13e6579e3ec30e554bf2cb224b"
    },
    {
      "sha": "6f8a56c05f",
      "message": "feat: update commands.json to forbid cross slots (#41)",
      "date": "2025-04-12",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/41",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/6f8a56c05fabe87c612f465eed97dccfbd74a274"
    },
    {
      "sha": "0afe1a355e",
      "message": "add linters go vet and staticcheck",
      "date": "2024-05-07",
      "repo": "valkey-go",
      "pr_url": "https://github.com/valkey-io/valkey-go/pull/7",
      "commit_url": "https://github.com/valkey-io/valkey-go/commit/0afe1a355e9eee0c850449286ad82918d8c39c61"
    }
  ]
}

{
  "title": "KarthikSubbarao",
  "login": "KarthikSubbarao",
  "avatar_url": "https://avatars.githubusercontent.com/u/104098378?v=4",
  "score": 359,
  "commit_count": 145,
  "review_count": 214,
  "repos": [
    "valkey",
    "valkey-bloom",
    "valkey-doc",
    "valkey-io.github.io",
    "valkey-json",
    "valkey-large-object",
    "valkey-rfc",
    "valkey-search",
    "valkey-test-framework",
    "valkeymodule-rs"
  ],
  "commit_list": [
    {
      "sha": "b46349f90e",
      "message": "Update blog author for vlo blog (#811)",
      "date": "2026-12-01",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/811",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/b46349f90eba8ecf946202488c88b099ea071298"
    },
    {
      "sha": "c94ef79394",
      "message": "Add blog post: Introducing the Valkey Large Object Module (#783)",
      "date": "2026-11-29",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/783",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/c94ef793944edf358bdd7cbaf6e449867f4e5068"
    },
    {
      "sha": "53c3b77867",
      "message": "Add a retry hint to the disk staging exhaustion error (#212)",
      "date": "2026-11-16",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/212",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/53c3b77867c178ff787eee7deacfcbe50c5cad60"
    },
    {
      "sha": "92e5b46b6d",
      "message": "Shard the per-object maps so a rehash never stalls the server (#206)",
      "date": "2026-11-16",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/206",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/92e5b46b6d1d2d87bd8867c9531155c511db11ed"
    },
    {
      "sha": "b881c95a3e",
      "message": "Cap the streaming window for DRAM-cache GETs and Dram-mode SETs (#211)",
      "date": "2026-11-13",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/211",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/b881c95a3e9a3e9e06cca51ca1dfddb91c9fe0b0"
    },
    {
      "sha": "4197c14bc7",
      "message": "Count object files that spill out of their inode in INFO disk (#209)",
      "date": "2026-11-12",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/209",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/4197c14bc74817d77139fd4fc8850773b1e5a812"
    },
    {
      "sha": "5b8bb1a9f1",
      "message": "Give each evicting SET its own victims, claimed by size in one hold (#202)",
      "date": "2026-11-12",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/202",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/5b8bb1a9f19abed6dc8a0bf97a922f351ffc8cb8"
    },
    {
      "sha": "6a5781c115",
      "message": "Delete evicted keys by name from a key hint in the file header (#194)",
      "date": "2026-11-11",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/194",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/6a5781c115bfa5c34fbe6762982f2a0b4552a26f"
    },
    {
      "sha": "1c03d49eb2",
      "message": "Pick eviction candidates afresh when concurrent writes take them (#201)",
      "date": "2026-11-11",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/201",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/1c03d49eb21acc069acd6c528ee75f13fd0db231"
    },
    {
      "sha": "3d8261a4e2",
      "message": "Track each evicted key's state; scan only for keys left to the scan (#199)",
      "date": "2026-11-11",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/199",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/3d8261a4e27a01edfb05d5fe59603ee4b143106d"
    },
    {
      "sha": "2fddd44b41",
      "message": "Charge each object file its inode and metadata blocks (#196)",
      "date": "2026-11-11",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/196",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/2fddd44b418898b159423e892863bf541610c4ee"
    },
    {
      "sha": "736d919862",
      "message": "Charge disk usage in the filesystem's allocation unit (#190)",
      "date": "2026-11-10",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/190",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/736d9198623df3f249f1f318ec60443d26e75dbc"
    },
    {
      "sha": "60f47f74bb",
      "message": "Move the object file header into an xattr (#191)",
      "date": "2026-11-10",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/191",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/60f47f74bb7a0ef6347c1fcaada726b2a6e5365e"
    },
    {
      "sha": "e24d33e917",
      "message": "Build against dma-libfabric 0.1.1 (#193)",
      "date": "2026-11-10",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/193",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/e24d33e9170155f77b19b1fe4ae68f8391e1fc44"
    },
    {
      "sha": "e2392d78af",
      "message": "Raise fabric-max-in-flight, worker-threads and reaper-poll-ms defaults (#195)",
      "date": "2026-11-10",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/195",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/e2392d78af448f1c81c9e80bc65cc7a5c9efbab3"
    },
    {
      "sha": "a6c3f0f4b9",
      "message": "Drain in-progress promotions before the DRAM ring rebuild (#185)",
      "date": "2026-11-09",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/185",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/a6c3f0f4b9ee070ee067091ce0e35639855d730e"
    },
    {
      "sha": "9199a888e6",
      "message": "Shard disk-dir into subdirectories by OID (disk-dir-shards, default 1024) (#187)",
      "date": "2026-11-09",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/187",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/9199a888e6a17d9aabe037e2d8b526c751745fd3"
    },
    {
      "sha": "02127314ac",
      "message": "Keep the evicted-key reaper up with eviction; default 2 CRC threads (#189)",
      "date": "2026-11-09",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/189",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/02127314ac1f7e62dc69599608164981c102db97"
    },
    {
      "sha": "0bd55836cf",
      "message": "Preallocate Tiered SET object files with fallocate (#183)",
      "date": "2026-11-09",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/183",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/0bd55836cf37a377e8084179d1f64d66188e31e1"
    },
    {
      "sha": "0c1bcf36d7",
      "message": "Making TCP commands async and client blocking (#182)",
      "date": "2026-11-05",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/182",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/0c1bcf36d7add2f53343817ee8950e6193999194"
    },
    {
      "sha": "267d3d60fb",
      "message": "Default libfabric FI_HMEM to host memory only (#179)",
      "date": "2026-11-04",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/179",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/267d3d60fbd95034d7b85f6af4fd07fe9cb91fc4"
    },
    {
      "sha": "3700e1aa9d",
      "message": "Use Valkey contributors license and valkey-io repository URL (#181)",
      "date": "2026-11-04",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/181",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/3700e1aa9da272484ed65ea6a4cb1d1433055540"
    },
    {
      "sha": "7023c05f2c",
      "message": "Updating chunksize default and max (#180)",
      "date": "2026-11-04",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/180",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/7023c05f2c4bde20dd171049d2dab7088854971a"
    },
    {
      "sha": "b84a4d8748",
      "message": "fix TCP GET chunk order on disk reads (#178)",
      "date": "2026-11-04",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/178",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/b84a4d874829c5d22f7a2918d4dded526dd58657"
    },
    {
      "sha": "3a68261e4d",
      "message": "Grow the DRAM pool off the main thread; SETs wait for the grow (#172)",
      "date": "2026-11-04",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/172",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/3a68261e4d06e0847f345ae34a8c1a1197f15567"
    },
    {
      "sha": "6f17bbbf6f",
      "message": "Commit async SETs on the selected db; reject BLOB GET/SET in MULTI and scripts (#175)",
      "date": "2026-11-03",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/175",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/6f17bbbf6fb29bdcfd49c59d64e7dcddb80b4c19"
    },
    {
      "sha": "17d5fe59cd",
      "message": "Register string configs as ValkeyGILGuard<ValkeyString> (#151)",
      "date": "2026-11-02",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/151",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/17d5fe59cda703de382e2c54ea8b80e5376849c3"
    },
    {
      "sha": "0bc30140fc",
      "message": "feat(eviction): evict by maxmemory-policy from LRU eviction candidates in both modes (#128)",
      "date": "2026-10-21",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/128",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/0bc30140fc29a89b044287d6ff843f49cbc01efc"
    },
    {
      "sha": "23b6e314a7",
      "message": "Report RDMA-registered segments per pool in INFO (#141)",
      "date": "2026-10-20",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/141",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/23b6e314a72625e1512e25fc59ff7465d7d68e18"
    },
    {
      "sha": "76670cfe2a",
      "message": "do not count module fds in client range (#127)",
      "date": "2026-10-20",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/127",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/76670cfe2a0824e93a99599bbd183e0c0200729a"
    },
    {
      "sha": "258c407eb0",
      "message": "Shrinking DRAM Mode + Reclaim List Global + Reclaim cron (#111)",
      "date": "2026-10-08",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/111",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/258c407eb0a84a6ed07db40e58668b4dc9f581a2"
    },
    {
      "sha": "7f342d18b3",
      "message": "rename ValkeyLargeObj to valkey-large-object (#109)",
      "date": "2026-10-05",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/109",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/7f342d18b3d23be8272bc1c42ae556a5c18d7732"
    },
    {
      "sha": "eded434e79",
      "message": "Scaling Pt3 - Per Segment Pool Uring Engine and IoVecs Table (#105)",
      "date": "2026-10-02",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/105",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/eded434e79a05703307fff3fb2dcb004fa4f3302"
    },
    {
      "sha": "ab1f020f58",
      "message": "Scaling Part2 (#103)",
      "date": "2026-09-30",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/103",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/ab1f020f58baa1658c1d98626bbe91c2d49129ed"
    },
    {
      "sha": "00f397e2a9",
      "message": "Refactor engine.rs into a single driver for streamread and streamwrite (#93)",
      "date": "2026-09-25",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/93",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/00f397e2a98a0f8bbd822117d03539c3848aa9d4"
    },
    {
      "sha": "27ae59f7cc",
      "message": "refactor(alloc): drop redundant get_allocated_span precheck (#85)",
      "date": "2026-09-19",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/85",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/27ae59f7cc840ea484006eda1ec27029d77d9028"
    },
    {
      "sha": "a2fb0f5bce",
      "message": "Scaling (#75)",
      "date": "2026-09-17",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/75",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/a2fb0f5bce115740e70824d3d0a7ff677bdbc22b"
    },
    {
      "sha": "6225ee7c37",
      "message": "Add VM_ScanKeyRawBorrowed to allow scanning keys without allocating (#4403)",
      "date": "2026-09-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4403",
      "commit_url": "https://github.com/valkey-io/valkey/commit/6225ee7c37ca099a84510bd8b3982efc3603f09e"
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
      "sha": "58dd2b6557",
      "message": "docs: add STORAGE_DESIGN.md (#46)",
      "date": "2026-09-11",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/46",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/58dd2b6557020654204001127982360af17d01d6"
    },
    {
      "sha": "cb6a16e7f1",
      "message": "followup - correctness & hardening (#52)",
      "date": "2026-09-03",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/52",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/cb6a16e7f11d3bf5d7c354e750b69be15dc2acdf"
    },
    {
      "sha": "43c20dbeb6",
      "message": "Critical fixes and handling (#49)",
      "date": "2026-09-01",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/49",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/43c20dbeb664dd470b476926e9168462bbc34435"
    },
    {
      "sha": "6b38b943fe",
      "message": "Refactor to follow Storage Design: Segment, Pools ontop of Segment, DRAM Layer, NVME Layer, routing engine, Tiering (#48)",
      "date": "2026-08-28",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/48",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/6b38b943fe99b9f84adfde05f7b38cc01123c479"
    },
    {
      "sha": "bf7fd367ba",
      "message": "Add DMA command syntax doc + Using Option 2 for now - Per-Request rkey and HELLO pinned to one client efa addr (#6)",
      "date": "2026-08-25",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/6",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/bf7fd367ba22b1797c8da9f1ea9fab20d6fdf1d1"
    },
    {
      "sha": "16163e443b",
      "message": "Add CI pipeline (fmt, clippy, build, unit + integ tests, ASAN), direct-io config, unit tests, and fix UAF in unblock_client (#3)",
      "date": "2026-08-18",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/3",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/16163e443b568d479ca918a5fe49dc8bc1c81161"
    },
    {
      "sha": "53ae957fd7",
      "message": "feat: overload protection - 2 mechanisms to prevent an ever growing query queue  (#1276)",
      "date": "2026-07-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1276",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/53ae957fd739beb409b90571efba135fc353cbca"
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
      "sha": "5a63e8269b",
      "message": "Reset search.search-result-background-cleanup back to true (#1203)",
      "date": "2026-07-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1203",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5a63e8269b8fd3b0fb98c47a150a7bab5f45e299"
    },
    {
      "sha": "5c07b8b530",
      "message": "Async Index Schema Destruction (#1202)",
      "date": "2026-07-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1202",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5c07b8b5301228214be7f0989ecaa2e83c4f3340"
    },
    {
      "sha": "be614f3b91",
      "message": "Avoid ref counting in Text iterators + Postings ContainsFields short circuit (#1044)",
      "date": "2026-06-14",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1044",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/be614f3b916deb9601f1d7a3dbad26073bd9ccff"
    },
    {
      "sha": "8c260dba83",
      "message": "Support Borrowed InternedString Ptr to avoid ref counting  (#1043)",
      "date": "2026-06-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1043",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8c260dba836ecc4a5f6ce1bf19f5b12c7dad96d5"
    },
    {
      "sha": "b4bdc1535b",
      "message": "Optimize content fetch: eliminate double key open, use HashGet for specific field access (#1045)",
      "date": "2026-06-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1045",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b4bdc1535bf4fd0d9215a1dcb5d88bc610526e5a"
    },
    {
      "sha": "7cb0d02c41",
      "message": "Use protobuf Arena for fanout response deserialization (#1040)",
      "date": "2026-05-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1040",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7cb0d02c41a03f48d0c6dd2ffc8e955bbd77ae18"
    },
    {
      "sha": "da3872fc8b",
      "message": "Fix Reader Thread Scaling Bottlenecks due to PausePoint Mutex (#1037)",
      "date": "2026-05-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1037",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/da3872fc8b93b345831ca00a3c4d3022f8a3fe45"
    },
    {
      "sha": "a2bb4f6dbd",
      "message": "Allow python integ tests to be run with integration/run.sh (#1006)",
      "date": "2026-05-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1006",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a2bb4f6dbd4b6de8c881b466581861d2a9d63a21"
    },
    {
      "sha": "dcef762386",
      "message": "Ensure fixed ordering in the serialization of the fields. This matters for Text (#1003)",
      "date": "2026-05-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1003",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/dcef7623867681b9a88df5ddbc6fe8e784091217"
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
      "sha": "cabb67073e",
      "message": "docker update test (#1007)",
      "date": "2026-05-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1007",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cabb67073e3806054dfe838376c351a2d07d7ae8"
    },
    {
      "sha": "ef1f0a1276",
      "message": "Rename utility-worker to util-worker to adhere to 15 char name limit in linux (#1002)",
      "date": "2026-04-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1002",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ef1f0a127609ada313f0eddb88be22482770b33b"
    },
    {
      "sha": "523e19a984",
      "message": "Prevalidate in BF.LOAD (#89)",
      "date": "2026-04-23",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/89",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/523e19a98426d32dab7097ae46ddaa891148fb10"
    },
    {
      "sha": "348bd9f656",
      "message": "Add more validation in the RDB Load and BF.LOAD paths (#88)",
      "date": "2026-04-15",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/88",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/348bd9f6560a4ca9ef6b129a5826e7eda43c7dfc"
    },
    {
      "sha": "0b51c5595e",
      "message": "Add memory reservation based on mutation queue (#934)",
      "date": "2026-03-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/934",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0b51c5595eaa1698bfe3424a1dfbc5314340c9b9"
    },
    {
      "sha": "de0bb244db",
      "message": "Slot Ownership check (#921)",
      "date": "2026-03-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/921",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/de0bb244db58519bda3f4f6ed638512934f0f280"
    },
    {
      "sha": "fd86fa1ad5",
      "message": "Valkey Search Now Delivers Expanded, Rich Search and Aggregations (#466)",
      "date": "2026-03-17",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/466",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/fd86fa1ad5c3765a542d13ac07caf551b2fb1b67"
    },
    {
      "sha": "4293fddfde",
      "message": "Mark ft info metrics as Dev configs (#913)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/913",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4293fddfdeb5899ae8b6fee9a8002638e3d3aad7"
    },
    {
      "sha": "e7b9d6359e",
      "message": "Change search.hide-user-data-from-log config to Dev and remove total_indexing_time (unimplemented metric) (#911)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/911",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e7b9d6359e8834d2ca812bc954bc56724e34dfa5"
    },
    {
      "sha": "2cf5844ae6",
      "message": "Update to oom flags on search commands and fix error propagation in coordinator / iscancelled cases (#901)",
      "date": "2026-03-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/901",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2cf5844ae6fc4d1e272c4d6861621075f2cb1271"
    },
    {
      "sha": "125b077a3f",
      "message": "Merge pull request #892 from bandalgomsu/gh-729",
      "date": "2026-03-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/892",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/125b077a3f0080dd85d83f5b00984a9f90351951"
    },
    {
      "sha": "f8bb344afc",
      "message": "update snowball compilation check to see if lto_supported (#887)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/887",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f8bb344afcca2e70f744d462c1561e41b83c5d02"
    },
    {
      "sha": "c6f5ec55ee",
      "message": "Make the build of snowball stemmer use optimal compile flags (#826)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/826",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c6f5ec55eed46ab0f6af68a63ec944006e6101e6"
    },
    {
      "sha": "92645864c9",
      "message": "Add 10k tag filter test and Change prefiltering-threshold-ratio and text-rax-target-mutex-pool-size to Dev configs (#875)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/875",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/92645864c998e8bf49a9c95a952be17f31fb73b7"
    },
    {
      "sha": "ee6c9c5fe0",
      "message": "Refactor Lexer::Tokenize / Stem / Normalize - reduce string allocations (#853)",
      "date": "2026-03-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/853",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ee6c9c5fe0a0252dc2653293280a6925fa30e616"
    },
    {
      "sha": "ed4dcc5e59",
      "message": "Remove incomplete metrics and incomplete NestedMemoryScope usage (#856)",
      "date": "2026-03-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/856",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ed4dcc5e59a55a82c0d755fdf2cef020daf5b7c3"
    },
    {
      "sha": "8b208870b5",
      "message": "Add fanout-data-uniformity config (#763)",
      "date": "2026-03-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/763",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8b208870b5892956b318b77a51d799d8fe2c4bcf"
    },
    {
      "sha": "5a3fc51d62",
      "message": "Support GetSerializationRange in Aggregation (#846)",
      "date": "2026-03-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/846",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5a3fc51d62f3c1612013bf533880d98d436327f4"
    },
    {
      "sha": "81b7c80ac5",
      "message": "Fix crash due to lazy expiration in the middle of Search commands (#831)",
      "date": "2026-03-02",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/831",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/81b7c80ac5a2d630b671e80993b03b898a4cfbe6"
    },
    {
      "sha": "35643b20b3",
      "message": "Bump to rc2 (#828)",
      "date": "2026-02-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/828",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/35643b20b38a4bce31ec49f9b3da08c364e31bdf"
    },
    {
      "sha": "246f564ddd",
      "message": "Using \"Min Heap\" approach for TermIterator (#813)",
      "date": "2026-02-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/813",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/246f564ddd980059e70ec6b5e4beee6cd96281cf"
    },
    {
      "sha": "da45def0df",
      "message": "Address unsolved text path in PreFilter Evaluators (#799)",
      "date": "2026-02-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/799",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/da45def0df50c92c3d4be2958c39737fea33dda9"
    },
    {
      "sha": "a68614b6e3",
      "message": "Set ModuleOptions to Handle IO Errors (#82)",
      "date": "2026-02-23",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/82",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/a68614b6e3845777d383b3a513cedcc08b3b7ccd"
    },
    {
      "sha": "f837b9ef07",
      "message": "Valkey-Search 1.2 Doc updates (#797)",
      "date": "2026-02-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/797",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f837b9ef07cd2ce9334ddd03a19bf5a861221bef"
    },
    {
      "sha": "63eeaf926d",
      "message": "Remove an allocation which is not needed in text search (#796)",
      "date": "2026-02-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/796",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/63eeaf926da160c4941d58e3c335a1c3bdc20844"
    },
    {
      "sha": "69f77c1ddc",
      "message": "valkey 1.2-rc1 doc update follow ups (#412)",
      "date": "2026-02-19",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/412",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/69f77c1ddcb5a8c369782fef7c85c1d31eb83b96"
    },
    {
      "sha": "f31b235ba6",
      "message": "update README.md (#791)",
      "date": "2026-02-19",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/791",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f31b235ba6b5a8c44b2a4665512f8d093246666d"
    },
    {
      "sha": "ffdec7e08c",
      "message": "Bump version to module 1.2 and add check for GetMinVersion (#790)",
      "date": "2026-02-19",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/790",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ffdec7e08cab37dd0b901ed53d753f987b1dc5de"
    },
    {
      "sha": "aa4832d46b",
      "message": "Add THIRD_PARTY_LICENSES file (#747)",
      "date": "2026-02-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/747",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/aa4832d46b7bc724eea88a289e2b9efd80da315e"
    },
    {
      "sha": "f6d08509ee",
      "message": "Add VERBATIM to FT AGGREGATE (#772)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/772",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f6d08509eeac4159a40f6cddf17c576e674ed68a"
    },
    {
      "sha": "311be1eb39",
      "message": "Use consistent + performant casefolding logic in both query/ingestion (#746)",
      "date": "2026-02-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/746",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/311be1eb3908aae362b893a1a6b6f4c1a7c8a41f"
    },
    {
      "sha": "960d136f73",
      "message": "Solving Text Negation by using a Universal Set + Filtering (#735)",
      "date": "2026-02-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/735",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/960d136f7316df42d654680821476ce47886827e"
    },
    {
      "sha": "6508617716",
      "message": "Add FT.AGGREGATE tests for pure non vector queries (#710)",
      "date": "2026-02-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/710",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/65086177164e5c9486976a52d09f733cb4d4b80d"
    },
    {
      "sha": "703331414e",
      "message": "Undo the renaming of an existing config (#708)",
      "date": "2026-02-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/708",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/703331414e7f201ef08a98ea21d9caca9c16d817"
    },
    {
      "sha": "cd722c45b8",
      "message": "Fix OOM Handling for SearchBased ReadOnly commands (#685)",
      "date": "2026-02-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/685",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cd722c45b87261243f655e53be26d91dd10a423f"
    },
    {
      "sha": "13bea40e93",
      "message": "Solving text completely in entries fetcher (#669)",
      "date": "2026-02-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/669",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/13bea40e932248cc5ffbabb4a7974d190b968a02"
    },
    {
      "sha": "f90b05072f",
      "message": "Optimize non nested pure text composed and queries by skipping pre filtering (#638)",
      "date": "2026-01-29",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/638",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f90b05072f9fe4a0a8f164bd09a84930b92e3c01"
    },
    {
      "sha": "85ba2606cd",
      "message": "Update deduplication check to check Tag existence (#634)",
      "date": "2026-01-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/634",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/85ba2606cd3d2b42d70b7f985d034f92c6c66112"
    },
    {
      "sha": "5a1f3ab617",
      "message": "Optimize all proximity queries and pure OR queries (#624)",
      "date": "2026-01-23",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/624",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5a1f3ab6170c05821d3ae15e05ed83f57ea6b162"
    },
    {
      "sha": "143f2c61eb",
      "message": "Add SeekForwardPosition API to TextIterator interface and all the derived iterators (#620)",
      "date": "2026-01-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/620",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/143f2c61eb3220f402821e6e67757c6c05c4b562"
    },
    {
      "sha": "5a230b259b",
      "message": "Eliminate redundant mainthread filter invokations (#611)",
      "date": "2026-01-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/611",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5a230b259b7a75e83c2b840f9c04dccfb52c8c5f"
    },
    {
      "sha": "543e97ac89",
      "message": "Add optimization for pure exact phrase queries by avoiding the filtering step and finishing the search in entries fetcher (#604)",
      "date": "2026-01-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/604",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/543e97ac89a34cf02256723c21ab5271246af64d"
    },
    {
      "sha": "96ad1caada",
      "message": "Fix build warnings (#600)",
      "date": "2026-01-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/600",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/96ad1caada2e3cc7473b44dd8b2b3adb0cab1067"
    },
    {
      "sha": "0f93607599",
      "message": "Update QueryOperations to be sent via protobuf allowing remote nodes to benefit from optimizations (#597)",
      "date": "2026-01-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/597",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0f936075990030da950c862e91d5e4a7894d8fec"
    },
    {
      "sha": "ce6d869619",
      "message": "DCO Third-Party Remediation for Multiple Authors",
      "date": "2026-01-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/594",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ce6d8696190b6e77745c23dfc0c47e0604e53a50"
    },
    {
      "sha": "64cf5c5eae",
      "message": "Merge pull request #593 from KarthikSubbarao/fulltext",
      "date": "2026-01-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/593",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/64cf5c5eaec847d7c772485c1f855f021d6b783b"
    },
    {
      "sha": "2879267e68",
      "message": "Optimize non positional Composed AND by not creating term iterators in filtering steps (#589)",
      "date": "2026-01-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/589",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2879267e68d923583ab973e4964845aac0db246f"
    },
    {
      "sha": "f93eb6b450",
      "message": "Switch from deque of neighbors to vector (#583)",
      "date": "2026-01-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/583",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f93eb6b4507f832e05b4d2f3986c106baa7d7bc7"
    },
    {
      "sha": "7e758ca2fa",
      "message": "Add max-term-expansion config for fulltext queries: prefix, suffix, fuzzy (#584)",
      "date": "2026-01-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/584",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7e758ca2faa8691830c1f85683b7bde889de3db6"
    },
    {
      "sha": "f073d91156",
      "message": "skip prefilter + optimize perkeyindex usage + skip key dedup if no OR (#581)",
      "date": "2026-01-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/581",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f073d91156cc00954e9efd9cd6c08cf5e6de00c5"
    },
    {
      "sha": "f31c52efb7",
      "message": "Implement background search neighbor deque limiting optimization  (#537)",
      "date": "2025-12-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/537",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f31c52efb747f172df118dc47a3ebc7bdad0c155"
    },
    {
      "sha": "1c99312846",
      "message": "Add general utility thread pool for \"execute later at low priority\" routines and schedule Search Result deletions on this  (#542)",
      "date": "2025-12-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/542",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1c993128468c2df312d8f571b4ab6c0979f521dc"
    },
    {
      "sha": "6706ea2688",
      "message": "Limit and Nocontent support for non vector queries (#522)",
      "date": "2025-12-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/522",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6706ea2688c6f56138f702a5d495ef2d45eab907"
    },
    {
      "sha": "9f970360cc",
      "message": "OR Proximity Iterator + Update to Inorder and Slop & violation based advancement algorithm (#501)",
      "date": "2025-12-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/501",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9f970360ccb3fbdd711acf1c76bba000d10cc396"
    },
    {
      "sha": "6e75416f2e",
      "message": "Optimize term_iterator usage when positional checks are not needed (#506)",
      "date": "2025-11-28",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/506",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6e75416f2e729eb04121e793067bf82ef28fa31c"
    },
    {
      "sha": "2604515fb1",
      "message": "Field Alignment in proximity searches based on (1) query field identifiers (2) search terms positional state (#502)",
      "date": "2025-11-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/502",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2604515fb1211c077fea3c8317d413915b57c3fd"
    },
    {
      "sha": "cbc869db65",
      "message": "Merge pull request #491 from KarthikSubbarao/ftmerge",
      "date": "2025-11-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/491",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cbc869db65eaff9b731e64b005aa20ba1344ac11"
    },
    {
      "sha": "6ed1d09fd5",
      "message": "Merge remote-tracking branch 'upstream/main' into ftmerge",
      "date": "2025-11-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/490",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6ed1d09fd5fa4ef958ac115cd79d94c9e551bb52"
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
      "sha": "4af1cfe9c6",
      "message": "Fix check in Composed AND Predicate (#484)",
      "date": "2025-11-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/484",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4af1cfe9c655fa62bcf26d7622961e0aa69532e5"
    },
    {
      "sha": "9bbcc986b3",
      "message": "Update the fieldmask assignment for suffix predicates + Populate identifiers for CME Text predicate deserialization (#468)",
      "date": "2025-11-14",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/468",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9bbcc986b3dd71fff5afa4a92c6e0a1ce33240bc"
    },
    {
      "sha": "95cd5947a7",
      "message": "Update unordered handling and add tests for proximity where inorder=false (#472)",
      "date": "2025-11-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/472",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/95cd5947a750fd358e6d358ed1a790cd4cfc67e2"
    },
    {
      "sha": "8b3f970f84",
      "message": "CME support for text search: Add Text predicates to protobuf, support serialization/deserialization (#461)",
      "date": "2025-11-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/461",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8b3f970f84552a48ad80110316e7b925b1d575a8"
    },
    {
      "sha": "a73aa8be38",
      "message": "Query Processing Improvements (#438)",
      "date": "2025-11-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/438",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a73aa8be3814c8f66037ec75340106aab3ea634c"
    },
    {
      "sha": "64df382e00",
      "message": "Text Search Interface with support for Term and Proximity (AND) operations (#391)",
      "date": "2025-10-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/391",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/64df382e00e60fd174bdf1923d6fcd30b412aef3"
    },
    {
      "sha": "6437813182",
      "message": "Merge pull request #398 from KarthikSubbarao/ftsmerge",
      "date": "2025-10-02",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/398",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/643781318269239187c58d7d44ec0cf4f62ce429"
    },
    {
      "sha": "56a01b0277",
      "message": "Fulltext query parsing + search logic base setup + Prefix Wildcard Search (#338)",
      "date": "2025-08-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/338",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/56a01b02771054b81cef3136865446b7c6648533"
    },
    {
      "sha": "8b53ed55a1",
      "message": "Reject queries when no valid pre-filter and no vector filter is provided (#283)",
      "date": "2025-08-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/283",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8b53ed55a179ffb076f30cdfd03a4e63ef859eb5"
    },
    {
      "sha": "0ddeb1d7c4",
      "message": "Merge pull request #273 from KarthikSubbarao/fulltext",
      "date": "2025-08-02",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/273",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0ddeb1d7c44ba194e7658305a7c9a99754b2eeca"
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
      "sha": "9bfb5c812a",
      "message": "Run testing and fmt check related GitHub actions on fulltext branch (#233)",
      "date": "2025-07-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/233",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9bfb5c812a9b2fe3ea43274ea7f3e8e3015c53b2"
    },
    {
      "sha": "553db36def",
      "message": "Add query string bytes limit using a module config (#222)",
      "date": "2025-07-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/222",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/553db36defcaa7918871c3e7a7044b025e122712"
    },
    {
      "sha": "28462b09b8",
      "message": "Limit FT.SEARCH query string parsing recursive depth by a module config (#182)",
      "date": "2025-07-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/182",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/28462b09b84ddad24890e7c3cd81d396654597e3"
    },
    {
      "sha": "928935b5ad",
      "message": "Merge pull request #2 from KarthikSubbarao/unstable",
      "date": "2025-06-18",
      "repo": "valkey-test-framework",
      "pr_url": "https://github.com/valkey-io/valkey-test-framework/pull/2",
      "commit_url": "https://github.com/valkey-io/valkey-test-framework/commit/928935b5adbdd71c2e48e2e7a93fc7073f30a984"
    },
    {
      "sha": "e9ef0b9637",
      "message": "Update GEOSEARCH and GEOSEARCHSTORE commands with BYPOLYGON option documentation (#284)",
      "date": "2025-06-14",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/284",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/e9ef0b963721cfd5c54fe6c5c371ffc58ed1db87"
    },
    {
      "sha": "ff7135836b",
      "message": "Update GEOSEARCH and GEOSEARCHSTORE history documentation for the BYPOLYGON option (#2142)",
      "date": "2025-05-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2142",
      "commit_url": "https://github.com/valkey-io/valkey/commit/ff7135836b5d9ccaa19d5dbaf2a0b0325755c8b4"
    },
    {
      "sha": "cf5c5f570c",
      "message": "Support BYPOLYGON option for GEOSEARCH (#1809)",
      "date": "2025-05-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1809",
      "commit_url": "https://github.com/valkey-io/valkey/commit/cf5c5f570cf8240ef86a43ec3cdd9a9aee8e7b29"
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
      "sha": "2d765dd74b",
      "message": "'Introducing Bloom Filters for Valkey' Blog (#229)",
      "date": "2025-04-08",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/229",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/2d765dd74b3fca41355e8e8376a9b5bc73cdb92f"
    },
    {
      "sha": "148930ed71",
      "message": "Cleaning up usage of valkey-test-framework (#57)",
      "date": "2025-03-31",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/59",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/148930ed71ea4ffc8d4b88ff035f6f56b4ca656f"
    },
    {
      "sha": "d23399a418",
      "message": "Update development script's tests use module extensions from different platforms + Define default/unstable version, stage + add placeholder release notes (#52)",
      "date": "2025-03-21",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/52",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/d23399a41803d97770fbbd462e56bc3f79c2a0e4"
    },
    {
      "sha": "99e2dc9e74",
      "message": "Add support for MustObeyClient Module API (#1582)",
      "date": "2025-02-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/1582",
      "commit_url": "https://github.com/valkey-io/valkey/commit/99e2dc9e746ff1d733af922694ca0212769351de"
    },
    {
      "sha": "f5aa39e60d",
      "message": "Add Integration Testing for correctness of scaling and non scaling filters and other core functionality validation (#15)",
      "date": "2024-10-15",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/15",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/f5aa39e60d9f7bf63786dcf1c175c8a044ce1659"
    },
    {
      "sha": "145f9b285e",
      "message": "Merge pull request #5 from zackcam/unstable",
      "date": "2024-09-19",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/5",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/145f9b285eb3e61284872fbf30b4dd3cb290072e"
    },
    {
      "sha": "6d0a4b60c2",
      "message": "Merge pull request #3 from KarthikSubbarao/unstable",
      "date": "2024-09-18",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/3",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/6d0a4b60c284922db0633b7efe5c8006c07b9cee"
    },
    {
      "sha": "c2e2cb4d1e",
      "message": "BloomFilter Module support for Valkey RFC (#4)",
      "date": "2024-08-27",
      "repo": "valkey-rfc",
      "pr_url": "https://github.com/valkey-io/valkey-rfc/pull/4",
      "commit_url": "https://github.com/valkey-io/valkey-rfc/commit/c2e2cb4d1e1378d37bac5ef5c6b2cb87beb7d383"
    },
    {
      "sha": "418901dec4",
      "message": "Limit tracking custom errors (e.g. from LUA) while allowing non custom errors to be tracked normally (#500)",
      "date": "2024-07-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/500",
      "commit_url": "https://github.com/valkey-io/valkey/commit/418901dec4e824c9d165f3437196ba803d3984ab"
    },
    {
      "sha": "fa01a29365",
      "message": "Allow Module authentication to succeed when cluster is down (#693)",
      "date": "2024-07-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/693",
      "commit_url": "https://github.com/valkey-io/valkey/commit/fa01a293659b25bbf6fd396299dd24f3f5deb6b8"
    }
  ],
  "review_list": [
    {
      "sha": "f4c2573fc9",
      "message": "Move documentation from valkey-doc into docs/ (#225)",
      "date": "2026-12-15",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/225",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/f4c2573fc9454f249f946a20059b2eb49a147ce2"
    },
    {
      "sha": "e5358570e7",
      "message": "Opt in to forkless save on Valkey 9.2 (#129)",
      "date": "2026-12-07",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/129",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/e5358570e7e870c0b8d8337ccf7a7d5eb592978c"
    },
    {
      "sha": "1cfb0e7093",
      "message": "Place the Large object menu section after Search (#553)",
      "date": "2026-11-30",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/225",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/1cfb0e7093abe2a12fbf2ee3631338faff2247ca"
    },
    {
      "sha": "e8e4f1d1b5",
      "message": "Fix clippy::needless_bool in BloomObject::validate_size (#128)",
      "date": "2026-11-18",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/128",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/e8e4f1d1b562e645d05c653884e92fb36bb13635"
    },
    {
      "sha": "085aeb9512",
      "message": "Making PR's run unstable and latest only, adding a daily job for all versions (#101)",
      "date": "2026-11-18",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/101",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/085aeb95128d4f70a32ce98bd098104e4ef3a260"
    },
    {
      "sha": "ae6c68e1ac",
      "message": "Add Valkey 9.2 compatibility and forkless module support (#259)",
      "date": "2026-11-17",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/259",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/ae6c68e1ac2a82cd4ed3056b9f271107f01efc60"
    },
    {
      "sha": "5f10fa111d",
      "message": "docs: use the retry hint and drop stale enum case notes (#219)",
      "date": "2026-11-16",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/219",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/5f10fa111dd6f891ebdbe945acb5569f57515176"
    },
    {
      "sha": "c4c6bf5012",
      "message": "docs: add getting started and command reference (#197)",
      "date": "2026-11-16",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/197",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/c4c6bf5012be90f80e0b89dcb10f1f6b3defbf9d"
    },
    {
      "sha": "417d328137",
      "message": "Adding path hash keytype and future proofing for future (#258)",
      "date": "2026-11-16",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/258",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/417d32813717d40fb5c900c0b93b0455d57ae262"
    },
    {
      "sha": "417d328137",
      "message": "Adding path hash keytype and future proofing for future (#258)",
      "date": "2026-11-16",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/258",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/417d32813717d40fb5c900c0b93b0455d57ae262"
    },
    {
      "sha": "0db7fae31d",
      "message": "Reject any BLOB.RDMA_HELLO that has more than one arg (#210)",
      "date": "2026-11-13",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/210",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/0db7fae31dfc17f62513d724f81ac849a1bfea1a"
    },
    {
      "sha": "88064eccf5",
      "message": "Read disk-dir from a OnceLock instead of locking and copying it (#205)",
      "date": "2026-11-13",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/205",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/88064eccf5193e28839397634e969e12ad63eb2d"
    },
    {
      "sha": "42024a7e89",
      "message": "Changing needed hits to be 1 for promotion (#208)",
      "date": "2026-11-12",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/208",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/42024a7e89e06b2cb5838791eb8d424f28844118"
    },
    {
      "sha": "40463abdcc",
      "message": "Take the server lock for the Dram expand check; require segment-size >= 2 * chunk-size (#204)",
      "date": "2026-11-12",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/204",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/40463abdcc6506c605a7475b12d314fbd8acba9e"
    },
    {
      "sha": "08bef56c4f",
      "message": "Module side HELLO sockaddr check (#184)",
      "date": "2026-11-10",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/184",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/08bef56c4fb6db46363ac9a15699baffb031c797"
    },
    {
      "sha": "58fcaae64b",
      "message": "Rename blob-decay-time config to lfu-decay-minutes (#173)",
      "date": "2026-11-03",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/173",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/58fcaae64b47a246d4faf6b41de7a924306a332d"
    },
    {
      "sha": "e266648d7f",
      "message": "use dma-libfabric crates.io release (#162)",
      "date": "2026-11-03",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/162",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/e266648d7fc25299b8918c93e564d82cd0d8ff6a"
    },
    {
      "sha": "7d3f7427c5",
      "message": "Retune reaper defaults to keep reclaim up inside a 2ms stall (#177)",
      "date": "2026-11-03",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/177",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/7d3f7427c5e75b3e5d77177720385c6e90ed91d4"
    },
    {
      "sha": "a9444163b2",
      "message": "Add a config for disabling large object commands (#149)",
      "date": "2026-10-22",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/149",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/a9444163b2b2c3238a063eb391610def2d1554c7"
    },
    {
      "sha": "9f53e63c7b",
      "message": "Cap EFA-registered memory with max-rdma-registered-bytes (#155)",
      "date": "2026-10-22",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/155",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/9f53e63c7bf23b0cc2e47679f8b8a9aeae3db843"
    },
    {
      "sha": "9493cfb780",
      "message": "Remove unnecessary copy for TCP set on DRAM mode (#143)",
      "date": "2026-10-20",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/143",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/9493cfb7804155234c18d112638298d6df220161"
    },
    {
      "sha": "a0c58a24d4",
      "message": "update dma-libfabric for old rdma-core (#148)",
      "date": "2026-10-20",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/148",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/a0c58a24d469ed68a1b53f547b1b799551aa12b9"
    },
    {
      "sha": "723149b56a",
      "message": "Locking improvements, switch from mutex to RWLock (#126)",
      "date": "2026-10-20",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/126",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/723149b56a3a244394f1ca79d322d4e9c9dd66f4"
    },
    {
      "sha": "7288b44097",
      "message": "add optional crc arg for BLOB.RDMA_SET (#131)",
      "date": "2026-10-15",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/131",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/7288b440975e440a25ffc67c7eef28de0e13fbc1"
    },
    {
      "sha": "cdcc8a5449",
      "message": "Error message and command syntax updates (#115)",
      "date": "2026-10-15",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/115",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/cdcc8a544928258237f4288cca9c2ac8508d7595"
    },
    {
      "sha": "d16ec07f73",
      "message": "Flaky test fixes (#134)",
      "date": "2026-10-15",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/134",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/d16ec07f7320ce85565cb5965375165404f580b5"
    },
    {
      "sha": "3e47b79cfe",
      "message": "Replace read/write with readv/writev for older kernal version compatibility (#133)",
      "date": "2026-10-15",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/133",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/3e47b79cfe18e65ff6a6c33bb0ce23665e7beda0"
    },
    {
      "sha": "95ae02dc0d",
      "message": "Add BlockedClient::measure_time_start and measure_time_end (#252)",
      "date": "2026-10-15",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/252",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/95ae02dc0d419ed009ef0836617e143ba0007ccc"
    },
    {
      "sha": "71d4d3e7c6",
      "message": "config updates (#118)",
      "date": "2026-10-13",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/118",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/71d4d3e7c6a5e7be9d28160893933dbe96fe184f"
    },
    {
      "sha": "da69d13c81",
      "message": "split HELLO/SET/GET commands into TCP/RDMA (#121)",
      "date": "2026-10-13",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/121",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/da69d13c8173cfed83a055be1a442183ad0e3ded"
    },
    {
      "sha": "0320276c78",
      "message": "Remove the stored iovec table from SegmentPool (#119)",
      "date": "2026-10-12",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/119",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/0320276c78a018a26a1782bdb38b02b542d49a01"
    },
    {
      "sha": "a073b2552c",
      "message": "Fixing copy bug, adding largeobj ACL category (#112)",
      "date": "2026-10-09",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/112",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/a073b2552c49d91fecd9f0726d2f808ce7c347b9"
    },
    {
      "sha": "9ef6914ced",
      "message": "drain remaining EFA futures on failure (#117)",
      "date": "2026-10-09",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/117",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/9ef6914ceda7a806c7135ff0428e8e924c206fe8"
    },
    {
      "sha": "d1e3317700",
      "message": "Adding Keyspace notifications for set and update. Renaming LO to BLOB (#108)",
      "date": "2026-10-05",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/108",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/d1e3317700e5bc7bb3e386e0c0ec58d1d2d92f8a"
    },
    {
      "sha": "45e5fd1951",
      "message": "add support for multi address EFA in command syntax (#102)",
      "date": "2026-10-02",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/102",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/45e5fd1951ec2bb9c184dac28893d332cc88efc1"
    },
    {
      "sha": "47bb6c56fa",
      "message": "add max-object-size config and guardrails (#78)",
      "date": "2026-10-01",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/78",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/47bb6c56faad264285ac5892d54087bba5e47ffc"
    },
    {
      "sha": "af4cfe9d3a",
      "message": "add missing segment expansion logic in EFA DRAM SET path (#100)",
      "date": "2026-09-29",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/100",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/af4cfe9d3a7f3d9b1e6372e3654f21a1f164281d"
    },
    {
      "sha": "0e1bc33035",
      "message": "Various small scoring changes (#1400)",
      "date": "2026-09-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1400",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0e1bc3303578a198c62a9ec86f5c94e0e2c9eb08"
    },
    {
      "sha": "de5a710f32",
      "message": "Removing use of deprecated method to use teardown_method (#16)",
      "date": "2026-09-24",
      "repo": "valkey-test-framework",
      "pr_url": "https://github.com/valkey-io/valkey-test-framework/pull/16",
      "commit_url": "https://github.com/valkey-io/valkey-test-framework/commit/de5a710f323e0cd156e25dae616df64e6439d699"
    },
    {
      "sha": "998648c0c8",
      "message": "Adding lo.info as a command this returns length, crc and where the object is (#92)",
      "date": "2026-09-23",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/92",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/998648c0c8fe0fbc7db73cb2032c2004997a136f"
    },
    {
      "sha": "d4765e12d0",
      "message": "note syntax resolution (#86)",
      "date": "2026-09-22",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/86",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/d4765e12d0542b832ca9844c6daba95e9bc050b3"
    },
    {
      "sha": "4668af3709",
      "message": "start fabric servers (#81)",
      "date": "2026-09-17",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/81",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/4668af3709fcef1f12764542f597d4c7ee719af0"
    },
    {
      "sha": "bf2e6fc726",
      "message": "Fix SORTBY with NOCONTENT returning unsorted results (#1215) (#1217)",
      "date": "2026-09-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1217",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/bf2e6fc7268a599205af9cb248c059dd7bff6157"
    },
    {
      "sha": "a450bf9c80",
      "message": "Avoid main-thread deadlock when draining the multi/exec queue during a fork (#1292)",
      "date": "2026-09-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1292",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a450bf9c806ba1c86da5e88dfc31b504c1688b0d"
    },
    {
      "sha": "cd64cff510",
      "message": "Triage board: include only reviewers GitHub lists on the PR (#1369)",
      "date": "2026-09-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1369",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cd64cff510961684e941f4aaec3e8c64e656f463"
    },
    {
      "sha": "c8601e0d7f",
      "message": "Follow-ups from #1268 (the PR search benchmark workflow) (#1317)",
      "date": "2026-09-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1317",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c8601e0d7ffeee431dd86e814683130fea652333"
    },
    {
      "sha": "d8dd200c2c",
      "message": "fix: save ccache only on push to prevent cross-workflow eviction (#1116)",
      "date": "2026-09-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1116",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d8dd200c2ce07e78dba0a8b9c69cb1bffe94dbd9"
    },
    {
      "sha": "ced4b320ba",
      "message": "add largeobj data type callbacks (#41)",
      "date": "2026-09-01",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/41",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/ced4b320ba49a883a67279c84da17f07d9e61550"
    },
    {
      "sha": "7f8760f171",
      "message": "Clean up NVMe object files on teardown and startup (#43)",
      "date": "2026-08-29",
      "repo": "valkey-large-object",
      "pr_url": "https://github.com/valkey-io/valkey-large-object/pull/43",
      "commit_url": "https://github.com/valkey-io/valkey-large-object/commit/7f8760f171082efdbe1d044db06ac67f2b6d0200"
    },
    {
      "sha": "2432e1e4f0",
      "message": "Add PR-triggered search benchmark comparison workflow (#1268)",
      "date": "2026-08-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1268",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2432e1e4f08cf8ddc60c707df37515be941c0bd3"
    },
    {
      "sha": "8fc3bbdc02",
      "message": "Lower per-field info definition log from WARNING to DEBUG (#1281)",
      "date": "2026-08-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1281",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8fc3bbdc02fd8e2a8e92381d415e95d09753bbf2"
    },
    {
      "sha": "459878064f",
      "message": "Fix duplicate label handling (#1283)",
      "date": "2026-08-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1283",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/459878064ffe58796293379a51558354e80fcb1e"
    },
    {
      "sha": "7a7b945386",
      "message": "Fix up test_skip_index_load.py (#1172)",
      "date": "2026-08-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1172",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7a7b94538620c6da7205bc2a39d9043ab5f6f3d7"
    },
    {
      "sha": "9ab369980f",
      "message": "Match bloom memory tracking by small over count of bytes after a defrag operation (#110)",
      "date": "2026-07-23",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/110",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/9ab369980fca9f8cf711839f8ff60953eb479940"
    },
    {
      "sha": "fa920966a6",
      "message": "Allow FT._debug to use when client is admin (#914)",
      "date": "2026-06-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/914",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fa920966a6868beee1c4b83affc8c9f5042e7157"
    },
    {
      "sha": "66bbdce0c1",
      "message": "Fix compatibility test suite (#1009)",
      "date": "2026-05-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1009",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/66bbdce0c16c2991e0a26258f2c3f8f497684b7c"
    },
    {
      "sha": "2dc8e1f6a2",
      "message": "Add SCORE_FIELD support and SCORE range validation to FT.CREATE (#1008)",
      "date": "2026-05-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1008",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2dc8e1f6a273f945e54828731c59a8db68983481"
    },
    {
      "sha": "712a1d7eea",
      "message": "remove 'validate_scale_to' check in replica (#94)",
      "date": "2026-05-21",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/94",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/712a1d7eeaceba3a9f954c9eb5b222b74a4fdcd7"
    },
    {
      "sha": "1b85d1acce",
      "message": "Fix RunByMain shutdown leak by draining pending one-shots (#1029)",
      "date": "2026-05-14",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/1029",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1b85d1acce5ece7a0b1e1f5a766cb3148659173b"
    },
    {
      "sha": "70b8c2025c",
      "message": "Fix timefmt causes OOM on empty input, Issue: #962 (#963)",
      "date": "2026-05-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/963",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/70b8c2025c0fe255a3ce64a01e1f92668898e5e2"
    },
    {
      "sha": "f1db9edb2e",
      "message": "Fix FT.SEARCH bare wildcard execution (#960)",
      "date": "2026-04-30",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/960",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f1db9edb2e4c1abd81b9ceb0bc203839dd55fe5b"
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
      "sha": "c6c1558fe0",
      "message": "Moving metric increment to very end of decode (#93)",
      "date": "2026-04-26",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/93",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/c6c1558fe045cfd291a032da075fd087a995b9a3"
    },
    {
      "sha": "fc06556484",
      "message": "Adding validation on tightening_ratio and fp_rate for load (#91)",
      "date": "2026-04-23",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/91",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/fc0655648412d79c69239430863ec4eceee21935"
    },
    {
      "sha": "8a897673d8",
      "message": "Fixing bug in bloom defrag, adding digest checks to integration test, create new unit test that catches before mentioned bug (#92)",
      "date": "2026-04-23",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/92",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/8a897673d8f2004e71193ec1d7613e6c8b574b64"
    },
    {
      "sha": "8a897673d8",
      "message": "Fixing bug in bloom defrag, adding digest checks to integration test, create new unit test that catches before mentioned bug (#92)",
      "date": "2026-04-23",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/92",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/8a897673d8f2004e71193ec1d7613e6c8b574b64"
    },
    {
      "sha": "deab7ef9e6",
      "message": "Fix crash on empty FT.AGGREGATE expressions (#966)",
      "date": "2026-04-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/966",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/deab7ef9e6b3dc71c14650d4b31b048263f37289"
    },
    {
      "sha": "8606eb0739",
      "message": "Fix replica crash on partial-success BF.MADD/BF.INSERT replication (#86)",
      "date": "2026-04-17",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/86",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/8606eb07395f299c409567d28533b9457f376309"
    },
    {
      "sha": "541453bb03",
      "message": "Fix heap-use-after-free in PausePoint during server shutdown for mult\u2026 (#958)",
      "date": "2026-04-09",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/958",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/541453bb03204f4dc95f58c00203b61ec45ce4e2"
    },
    {
      "sha": "923430d2ef",
      "message": "Fix dropindex while blocked queries crash (#956)",
      "date": "2026-04-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/956",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/923430d2efc261f5052ba0a07ba76306d37f2a53"
    },
    {
      "sha": "daf685e52a",
      "message": "Wait for cluster topology map refresh (#952)",
      "date": "2026-04-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/952",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/daf685e52a426bd7c740df559985e2623e933775"
    },
    {
      "sha": "277940b3a9",
      "message": "Add check for cluster_slots_complete check in test_fanout_low_utilization_fanout (#951)",
      "date": "2026-04-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/951",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/277940b3a96df437c9a8f1bc6d842f93d646ac03"
    },
    {
      "sha": "f23c3269d0",
      "message": "Deflake test_fulltext_inflight_blocking_with_pausepoint (#950)",
      "date": "2026-04-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/950",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/f23c3269d048f1c57a90298fc0bac60f2e54e77a"
    },
    {
      "sha": "da472e234b",
      "message": "Fix Boolean config type mismatch (#943)",
      "date": "2026-04-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/943",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/da472e234b6e610e6391b0554b0c8390d8ab2ab8"
    },
    {
      "sha": "849fb5ac0e",
      "message": "Fix read ordering in _replication_lag() (#944)",
      "date": "2026-04-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/944",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/849fb5ac0e85c5a8bde266c01602b3d5e7b1340c"
    },
    {
      "sha": "dcc1214f1c",
      "message": "Shorten grpc timeout (#939)",
      "date": "2026-04-01",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/939",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/dcc1214f1cf3f251fc3a67096c87cf195193663a"
    },
    {
      "sha": "6362bc1b08",
      "message": "Fix RDB load memory leak (#941)",
      "date": "2026-03-31",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/941",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6362bc1b08c4a607130f4f1a9f50e815928d7a06"
    },
    {
      "sha": "7f15015b72",
      "message": "minor update to test_multidb_slot_migration_CME (#935)",
      "date": "2026-03-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/935",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7f15015b72a0a2c2ae7a3d37b592b8014ef53863"
    },
    {
      "sha": "d1bf811586",
      "message": "Adding yield during mutation queue drainage for save and restore (#930)",
      "date": "2026-03-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/930",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d1bf811586c5ab71ecffccc96d57e4aa3b1934a2"
    },
    {
      "sha": "2c45f4413f",
      "message": "deflake test_multidb_slot_migration_CME (#927)",
      "date": "2026-03-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/927",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2c45f4413fc1978bb91d6895f37b247a3563ec3c"
    },
    {
      "sha": "eff3d337c4",
      "message": "adding the commented out tests (#827)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/827",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/eff3d337c421d03660eaebc93f353d439f75674c"
    },
    {
      "sha": "4fb4b5fee5",
      "message": "Reducing mutation queue growth during restore (#871)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/871",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4fb4b5fee53dda03aee90917e9f7b30d5c7dd3f7"
    },
    {
      "sha": "a2d6da8924",
      "message": "Fix RDB Load String Memory Leak (#912)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/912",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a2d6da8924134a28eb62c3f32d66d3274949281e"
    },
    {
      "sha": "d427588a27",
      "message": "Remove reduandant dropindex test (#910)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/910",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d427588a270dfc7907ccdd562ed057b53711806f"
    },
    {
      "sha": "c4fb75f926",
      "message": "[DOCUMENTATION] Application Metrics Cleanup (#905)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/905",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c4fb75f92613f6fe39dc30d997a5eac5a39d83ef"
    },
    {
      "sha": "b9325e8331",
      "message": "Add history entries for text indexing and search support in v1.2.0 (#909)",
      "date": "2026-03-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/909",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b9325e8331293effe8430e8588d022a5d9efd5f2"
    },
    {
      "sha": "7e9d0d6ea3",
      "message": "Search module - Audit log messages (#873)",
      "date": "2026-03-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/873",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7e9d0d6ea3d8acd3bcce39dd77243f44126cb7a0"
    },
    {
      "sha": "ea3bfdcbb4",
      "message": "Add validation to reject attribute aliases containing {}[]:;$ (#906)",
      "date": "2026-03-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/906",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ea3bfdcbb46282fc9634e4a8f939e3b21acbc5a7"
    },
    {
      "sha": "1045bb0e07",
      "message": "Implement configuration for TAG wildcard minimum prefix length (#896)",
      "date": "2026-03-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/896",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/1045bb0e074ae80366641dfacc1bcf4013f1352f"
    },
    {
      "sha": "968964ff77",
      "message": "fix return error for too-short wildcard prefixes",
      "date": "2026-03-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/892",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/968964ff776da9706c45de447d3c4e458f60137f"
    },
    {
      "sha": "8cc37f6da2",
      "message": "Drop indexes on test teardown (#811)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/811",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8cc37f6da2dcf973504ec0b8885d3831a71c3663"
    },
    {
      "sha": "e87e5767fd",
      "message": "Fix Limit of 64 text indexes isn't detected at creation time (#885)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/885",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e87e5767fdc1ff56d13049ef97cd115c4e806cfd"
    },
    {
      "sha": "c2a46b4bec",
      "message": "Simplify text size estimation for non-vector queries (#878)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/878",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c2a46b4becf965ba58d6809bde23b1f250a705e8"
    },
    {
      "sha": "44fb9193b5",
      "message": "test: add comprehensive timeout coverage for all search execution paths (#822)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/822",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/44fb9193b52ea3468d27f704890c48d683856be0"
    },
    {
      "sha": "ce3baefd2c",
      "message": "Use vector for storing stem variants (#874)",
      "date": "2026-03-10",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/874",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ce3baefd2c0033b19babcc77ea92fac01e33eaa0"
    },
    {
      "sha": "7c138ea161",
      "message": "Remove upper bound check for stemmed_length (#862)",
      "date": "2026-03-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/862",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7c138ea16138a33c4fe803dad45d8f67f31a0fdb"
    },
    {
      "sha": "7d674fcfa0",
      "message": "Index locking optimization during ingestion. (#843)",
      "date": "2026-03-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/843",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7d674fcfa0474a4d2b6a913ecd8b5aba2584411e"
    },
    {
      "sha": "9effed130f",
      "message": "Add config to limit keys from pre-content fetching phase (#821)",
      "date": "2026-03-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/821",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9effed130fb28be47c0d13ffc49db7383d181843"
    },
    {
      "sha": "7f260912a2",
      "message": "Benchmark configs update for ingestion scenarios (#849)",
      "date": "2026-03-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/849",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7f260912a29c5b81e9eae6d0dea48bfcda484197"
    },
    {
      "sha": "6ea37b0dc5",
      "message": "Multi DB tests in CME/CMD for FT.SEARCH (#726)",
      "date": "2026-03-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/726",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6ea37b0dc50f704958bc230d8d6253417e21495c"
    },
    {
      "sha": "a2354e47ea",
      "message": "Improve text.cc locking (#845)",
      "date": "2026-03-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/845",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a2354e47ea119eab8c0e319bef06900591ae65e0"
    },
    {
      "sha": "e1423d0147",
      "message": "tests for non-utf-8 and sanity multilang tests + negate comprehensive test (#815)",
      "date": "2026-03-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/815",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e1423d0147e032df74920e8f1391c0e55e155030"
    },
    {
      "sha": "4e59140e12",
      "message": "Small follow-ups",
      "date": "2026-02-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/830",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4e59140e123461e90ac27507d9cca6ac502187d6"
    },
    {
      "sha": "c903fc43e5",
      "message": "Text Size Estimation (#824)",
      "date": "2026-02-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/824",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c903fc43e520306069ed85d5976c34a4494ed78d"
    },
    {
      "sha": "ba2265deea",
      "message": "Fix mutation sequence number timing bug (#793)",
      "date": "2026-02-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/793",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ba2265deeaf2342773782882a44449edf6e18fa3"
    },
    {
      "sha": "9f51bded96",
      "message": "Test loading RDB to v1.0.0 search (#805)",
      "date": "2026-02-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/805",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9f51bded96d062f6ec295f06d5b66ee7cc99cbef"
    },
    {
      "sha": "9f51bded96",
      "message": "Test loading RDB to v1.0.0 search (#805)",
      "date": "2026-02-25",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/805",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/9f51bded96d062f6ec295f06d5b66ee7cc99cbef"
    },
    {
      "sha": "358b848b14",
      "message": "Sanitize module logging: DEBUG logs (#810)",
      "date": "2026-02-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/810",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/358b848b1465c5d45c031cdee46f67b8de05a789"
    },
    {
      "sha": "0ec2792634",
      "message": "Fix unexpected vk-search flag in RDB after dropped all indexs (#785)",
      "date": "2026-02-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/785",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/0ec2792634ab277f09c569e7851aa22d29b709d3"
    },
    {
      "sha": "a876eed5fa",
      "message": "Fix a memory leak bug in search.cc (#786)",
      "date": "2026-02-19",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/786",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a876eed5fa3546abfbcc146c8461330de8e200c8"
    },
    {
      "sha": "bf70d73275",
      "message": "Enhance overview description, correct aggregation (#782)",
      "date": "2026-02-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/782",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/bf70d73275929820152ce97f5f447febd800bfdc"
    },
    {
      "sha": "be0f584a54",
      "message": "Sanitize module logging  (#728)",
      "date": "2026-02-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/728",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/be0f584a547399af164937275cef66882e703800"
    },
    {
      "sha": "8b04556b71",
      "message": "Fix for handling trailing punctuations in query (#764)",
      "date": "2026-02-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/764",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8b04556b7189189d947788025df86858473492da"
    },
    {
      "sha": "154b80cfc4",
      "message": "Restructure Content Fetching to match key blocking semantics (#742)",
      "date": "2026-02-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/742",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/154b80cfc448cbbda2a31c1757f00e9168f0db93"
    },
    {
      "sha": "6c47e4276d",
      "message": "Fix config name and add check for duplicate config names (#776)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/776",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/6c47e4276d4520b02296cd59378e42f9813fb10b"
    },
    {
      "sha": "36fb378551",
      "message": "FT.AGGREGATE complex query test (#756)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/756",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/36fb378551b5665a50ded188577b6dbb67425d57"
    },
    {
      "sha": "419c5d3e58",
      "message": "Change default RDB version to 2 (#775)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/775",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/419c5d3e5802a059b8cce3cb62436ba96d28366e"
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
      "sha": "ff60845fc7",
      "message": "Quick fix for unwanted concurrency on index_key_info_ (#774)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/774",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ff60845fc72721fc089e99348134fc85f8ade2bc"
    },
    {
      "sha": "2e0ed17af3",
      "message": "Command documentation. (#695)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/695",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2e0ed17af34db906c9fbd1ff0aa9de574b628f8b"
    },
    {
      "sha": "df2edfda90",
      "message": "app metric review changes (#754)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/754",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/df2edfda902297a08abf494f2047c1adae2ca648"
    },
    {
      "sha": "a906ddceb0",
      "message": "Add attribute data to FT.INFO PRIMARY and CLUSTER mode (#744)",
      "date": "2026-02-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/744",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a906ddceb0ff21314192dacb2342e792ea9ea216"
    },
    {
      "sha": "26f0b9c9ce",
      "message": "removing run on every push to main (#752)",
      "date": "2026-02-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/752",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/26f0b9c9ce4d24f957bc83cf00ab49ea06a26443"
    },
    {
      "sha": "ff145d2e24",
      "message": "Implement single slot indexes (resolves #141) (#598)",
      "date": "2026-02-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/598",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ff145d2e242f2835539213ffab89b545d7422314"
    },
    {
      "sha": "05abf60480",
      "message": "[FEATURE] Implement SKIPINITIALSCAN option on FT.CREATE command (#644)",
      "date": "2026-02-15",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/644",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/05abf60480f70db411ad9381fff02295de9fed56"
    },
    {
      "sha": "fa3ae057cf",
      "message": "Raise limit on number of attributes. Correct misnamed max-vector-attribute (#667)",
      "date": "2026-02-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/667",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fa3ae057cfe1fe1837a2e23885ebfa142d4ac621"
    },
    {
      "sha": "fa3ae057cf",
      "message": "Raise limit on number of attributes. Correct misnamed max-vector-attribute (#667)",
      "date": "2026-02-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/667",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fa3ae057cfe1fe1837a2e23885ebfa142d4ac621"
    },
    {
      "sha": "b383d752f4",
      "message": "Make fanout async threshold configurable (#749)",
      "date": "2026-02-13",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/749",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b383d752f4657688fe3771ee2867584956d71ba6"
    },
    {
      "sha": "da4e28f2d7",
      "message": "Hybrid vector text query integration test (#711)",
      "date": "2026-02-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/711",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/da4e28f2d76101febb3e4a6209f8c9c7c748c780"
    },
    {
      "sha": "e015fa8742",
      "message": "Implement SLOP and INORDER in FT.AGGREGATE (#722)",
      "date": "2026-02-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/722",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/e015fa8742d01f9e3f49b23c954c6a65eeaba75d"
    },
    {
      "sha": "444fb186b7",
      "message": "Increase default for allowed number of indexes to 1000 (#639)",
      "date": "2026-02-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/639",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/444fb186b7174489b81479aaa41c8324ff4d0725"
    },
    {
      "sha": "cff18a5a02",
      "message": "Endurance Testing - adding more search functionality testing. (#671)",
      "date": "2026-02-11",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/671",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/cff18a5a0256c7c5b3ee6bd50a42841f5c0599c4"
    },
    {
      "sha": "aa8261ef06",
      "message": "Implement WEIGHT text field option, require a 1.0 value (#707)",
      "date": "2026-02-06",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/707",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/aa8261ef06081ac8f6444ebf75eb427bdcbf51ea"
    },
    {
      "sha": "a1b3769334",
      "message": "Fix misleading error message when query string is error or not support. (#670)",
      "date": "2026-02-05",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/670",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a1b3769334d6b9d00ec74ba14aee450ce3853a40"
    },
    {
      "sha": "06ea5f2a11",
      "message": "Add fulltext metrics to info (#630)",
      "date": "2026-02-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/630",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/06ea5f2a110d5b02b3a46daaddc8b170dc3c15d5"
    },
    {
      "sha": "06ea5f2a11",
      "message": "Add fulltext metrics to info (#630)",
      "date": "2026-02-04",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/630",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/06ea5f2a110d5b02b3a46daaddc8b170dc3c15d5"
    },
    {
      "sha": "2d9a3b5393",
      "message": "Fix ordering of neighbors in CME (#631)",
      "date": "2026-01-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/631",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/2d9a3b5393eb411b2c743eac14d030bd176e045f"
    },
    {
      "sha": "ffd4bf08d1",
      "message": "Refactoring SendReply block (#610)",
      "date": "2026-01-22",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/610",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/ffd4bf08d11a0394ecd809402f30bc98f184e0df"
    },
    {
      "sha": "3f11e51a37",
      "message": "Implement backslash escape character handling (#616)",
      "date": "2026-01-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/616",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/3f11e51a37ebc23cdc6abc97df614a803f1e2dc8"
    },
    {
      "sha": "9b774acd55",
      "message": "Fix typo in bf.info.json from 'TIGHTENTING' to 'TIGHTENING' (#79)",
      "date": "2026-01-12",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/79",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/9b774acd5563d0b78e188bc4d4013afb4ba09cef"
    },
    {
      "sha": "9b774acd55",
      "message": "Fix typo in bf.info.json from 'TIGHTENTING' to 'TIGHTENING' (#79)",
      "date": "2026-01-12",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/79",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/9b774acd5563d0b78e188bc4d4013afb4ba09cef"
    },
    {
      "sha": "097c2a4522",
      "message": "Fix AOF rewrite and restore BF tests (#81)",
      "date": "2026-01-05",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/81",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/097c2a452211a419e8a31549cbd4ea6d788a3a28"
    },
    {
      "sha": "df918dd23b",
      "message": "Fix delete bug (#556)",
      "date": "2025-12-23",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/556",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/df918dd23b7f209beb2d5be57539663052cc15aa"
    },
    {
      "sha": "d9998e8ce7",
      "message": "update build.sh to ensure POSIX compliance for dash shell (#73)",
      "date": "2025-12-16",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/73",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/d9998e8ce7236bbffe35f8ac24591eb620057997"
    },
    {
      "sha": "148c86d2b5",
      "message": "Update README to fix 8.0 build and update build.sh to support 9.0 (#76)",
      "date": "2025-12-16",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/76",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/148c86d2b595857ac05001e59f1886f394b35aa3"
    },
    {
      "sha": "c98e8da4ba",
      "message": "AND / OR Predicate n-ary support (#450)",
      "date": "2025-12-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/450",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c98e8da4ba2def6f973e991c945e0246291027c1"
    },
    {
      "sha": "7602f6295f",
      "message": "Fix unit test failing on query limits (#488)",
      "date": "2025-11-21",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/488",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/7602f6295fac6e988b2cf635efd3a0d1a8411792"
    },
    {
      "sha": "8a043969b5",
      "message": "Merge branch 'main' into fulltext",
      "date": "2025-11-20",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/486",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/8a043969b527f56b64ba17f563aba5f9d1653496"
    },
    {
      "sha": "3c3a1966ec",
      "message": "Perform data cleanup during RDB load on successful version/signature validation (#2600)",
      "date": "2025-11-19",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/2600",
      "commit_url": "https://github.com/valkey-io/valkey/commit/3c3a1966ec8fd32fb1cbffee4329a01528caf83a"
    },
    {
      "sha": "d42f07a68b",
      "message": "Predicate evaluator changes for text predicates (#442)",
      "date": "2025-11-18",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/442",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d42f07a68b415dfe67f234f6f5adcb941c967296"
    },
    {
      "sha": "b9ddc9c81b",
      "message": "Fix bad merge on compatibility",
      "date": "2025-11-12",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/486",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/b9ddc9c81bc01f0561e8a3360f8261568edbad08"
    },
    {
      "sha": "20b98ab6fb",
      "message": "FT.SEARCH basic params added (#433)",
      "date": "2025-11-03",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/433",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/20b98ab6fb6ed66ce2cb45fe01bebe3582421a97"
    },
    {
      "sha": "b5e641f5d0",
      "message": "Fix error on invalid_null_arguments (#213)",
      "date": "2025-10-27",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/213",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/b5e641f5d008df82a21028de1383b50776899c3d"
    },
    {
      "sha": "4be4f56802",
      "message": "Adding retry to fanout base class (#337)",
      "date": "2025-09-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/337",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4be4f56802bc776e8bae60a78ebba5a22f5f020f"
    },
    {
      "sha": "4be4f56802",
      "message": "Adding retry to fanout base class (#337)",
      "date": "2025-09-26",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/337",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/4be4f56802bc776e8bae60a78ebba5a22f5f020f"
    },
    {
      "sha": "d3c87b5ce3",
      "message": "tag casesentive updated to be key-value pair (#395)",
      "date": "2025-09-24",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/395",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/d3c87b5ce35520e02a2e95d2bb4943a873626c5b"
    },
    {
      "sha": "5bf18013e3",
      "message": "Lexical Ordering for Keys in Postings KeyIterator (#392)",
      "date": "2025-09-17",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/392",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/5bf18013e3d78680ff5fab2501e1c913e8a97b85"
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
      "sha": "eeb78bdb88",
      "message": "Merge pull request #355 from BCathcart/fulltext",
      "date": "2025-08-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/355",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/eeb78bdb88706fdbcb2de21944bad3f084549d30"
    },
    {
      "sha": "fc70f30780",
      "message": "Implement lexical scanner (#342)",
      "date": "2025-08-27",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/342",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/fc70f307801c4b79f12a2a8ba166d339f2c11efe"
    },
    {
      "sha": "29358e7218",
      "message": "Update issue templates to add documentation error",
      "date": "2025-08-16",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/334",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/29358e7218c8538df37bf11daef3f5bb22eebcdf"
    },
    {
      "sha": "57ce5897ce",
      "message": "Adapt Tests to Allow External Server Connections  (#7)",
      "date": "2025-08-12",
      "repo": "valkey-test-framework",
      "pr_url": "https://github.com/valkey-io/valkey-test-framework/pull/7",
      "commit_url": "https://github.com/valkey-io/valkey-test-framework/commit/57ce5897cee9f23f7cd23c36ba77712033604ca0"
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
      "sha": "c25d9ec391",
      "message": "Bridge some gaps in ingestion pipeline (#292)",
      "date": "2025-08-08",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/292",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/c25d9ec391395f8219f8a9ed4945ea814eaa983f"
    },
    {
      "sha": "a68b760695",
      "message": "Updated parsing and protobuff population with a clean git push (#251)",
      "date": "2025-08-07",
      "repo": "valkey-search",
      "pr_url": "https://github.com/valkey-io/valkey-search/pull/251",
      "commit_url": "https://github.com/valkey-io/valkey-search/commit/a68b76069563a47ff07692fbd5e587302adbc7a4"
    },
    {
      "sha": "450fde8c00",
      "message": "BLOOM trigger for Valkey Extension Automation (#65)",
      "date": "2025-08-05",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/65",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/450fde8c009ba731b5e0ad9e9f2bfe9adbc27c5d"
    },
    {
      "sha": "b4cf1b077d",
      "message": "Spelling (#5)",
      "date": "2025-07-30",
      "repo": "valkey-test-framework",
      "pr_url": "https://github.com/valkey-io/valkey-test-framework/pull/5",
      "commit_url": "https://github.com/valkey-io/valkey-test-framework/commit/b4cf1b077d50b658d67df176170ee4fdccf03ea0"
    },
    {
      "sha": "125d8f3ef6",
      "message": "Creating a getting started guide for bloom (#310)",
      "date": "2025-07-16",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/310",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/125d8f3ef696cd729947090c3671f96489a5b6cd"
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
      "sha": "223d780d23",
      "message": "Spelling (#68)",
      "date": "2025-06-19",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/68",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/223d780d23b76e7ddfadf800471a1d9b191bca3f"
    },
    {
      "sha": "bf60c40e3d",
      "message": "Adding clean option for build script and fixing current clippy issues (#67)",
      "date": "2025-06-13",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/67",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/bf60c40e3df671723869bb47516800cc9eb17d8b"
    },
    {
      "sha": "5b95585c83",
      "message": "Removing failing on clippy errors in github ci (#66)",
      "date": "2025-06-10",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/66",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/5b95585c83fc734957e7e3f204fa031c658cefcc"
    },
    {
      "sha": "427feec828",
      "message": "updated get_client_ip to return ValkeyResult (#199)",
      "date": "2025-04-21",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/199",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/427feec828f10d345109d2cc2a8205dda773f76a"
    },
    {
      "sha": "937ab52319",
      "message": "Add custom auth callback support (#186)",
      "date": "2025-04-17",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/186",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/937ab523199de117435037dd2db89f5926526bb8"
    },
    {
      "sha": "2478337f92",
      "message": "added an event handler for server_shutdown event  (#196)",
      "date": "2025-04-15",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/196",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/2478337f92b7e42a5cb039185a8c6453720a6f36"
    },
    {
      "sha": "ffe13aa5ea",
      "message": "added key event handler support (#187)",
      "date": "2025-04-14",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/187",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/ffe13aa5ea8d4a9da8034a19eea63b0416972793"
    },
    {
      "sha": "ff4a50d1fd",
      "message": "introduced a new optional valkey_module! preload (#191)",
      "date": "2025-04-03",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/191",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/ff4a50d1fdc3226ac67d08705a08e0406036fa38"
    },
    {
      "sha": "9c13637bb9",
      "message": "Adding bloom command meta data, bloom group and bloom data type documentaion (#233)",
      "date": "2025-04-02",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/233",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/9c13637bb9dd908cf71382a662f88cf9b5ffd0e0"
    },
    {
      "sha": "9c13637bb9",
      "message": "Adding bloom command meta data, bloom group and bloom data type documentaion (#233)",
      "date": "2025-04-02",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/233",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/9c13637bb9dd908cf71382a662f88cf9b5ffd0e0"
    },
    {
      "sha": "4ee988109b",
      "message": "Adding functionality for the bloom module to have its commands displayed on the Valkey website (#212)",
      "date": "2025-04-02",
      "repo": "valkey-io.github.io",
      "pr_url": "https://github.com/valkey-io/valkey-io.github.io/pull/212",
      "commit_url": "https://github.com/valkey-io/valkey-io.github.io/commit/4ee988109b30dc1422d1ce2a21cfe9296c3add5b"
    },
    {
      "sha": "c97e0c6da0",
      "message": "Adding Bloom command JSON files (#47)",
      "date": "2025-03-29",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/47",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/c97e0c6da096318eb14b70aa872d3ed748e571a4"
    },
    {
      "sha": "d6b8763bcc",
      "message": "Updating build script and github workflow to get test framework from github and removing it locally (#56)",
      "date": "2025-03-29",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/56",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/d6b8763bcc79537d9752cb21a501357dba69c382"
    },
    {
      "sha": "9d403c4c77",
      "message": "Adding a quick start guide for bloom (#54)",
      "date": "2025-03-28",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/54",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/9d403c4c7746ceac8dec69326409746b53984d83"
    },
    {
      "sha": "f7ce6af5f4",
      "message": "Making it so all servers are torn down correctly",
      "date": "2025-03-28",
      "repo": "valkey-test-framework",
      "pr_url": "https://github.com/valkey-io/valkey-test-framework/pull/1",
      "commit_url": "https://github.com/valkey-io/valkey-test-framework/commit/f7ce6af5f49779b7dcd8b8a03c761656ae05387f"
    },
    {
      "sha": "60513c7bb1",
      "message": "Removing unnecessary code form valkey_test_case (#51)",
      "date": "2025-03-27",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/51",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/60513c7bb1a3a053feeb4b6f20cb39d204723fcd"
    },
    {
      "sha": "70facf92ce",
      "message": "implementing filter (#188)",
      "date": "2025-03-26",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/188",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/70facf92ce42cfd747be1bc83cb57704de770b97"
    },
    {
      "sha": "70facf92ce",
      "message": "implementing filter (#188)",
      "date": "2025-03-26",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/188",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/70facf92ce42cfd747be1bc83cb57704de770b97"
    },
    {
      "sha": "f59906da13",
      "message": "Change unstable version to six digit max.:999999 (#50)",
      "date": "2025-03-24",
      "repo": "valkey-json",
      "pr_url": "https://github.com/valkey-io/valkey-json/pull/50",
      "commit_url": "https://github.com/valkey-io/valkey-json/commit/f59906da1369c0f5aa377d620bc751b962b95b28"
    },
    {
      "sha": "e308fedf1b",
      "message": "Adding tightening ratio to bf.info. Making BF.BLOOM-EXPANSION also (#50)",
      "date": "2025-03-12",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/50",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/e308fedf1b0fc9217fd377b173578c7d84675302"
    },
    {
      "sha": "12fa9358a3",
      "message": "Adding usage of must_obey_client in wrapper to improve performace (#45)",
      "date": "2025-03-11",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/45",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/12fa9358a30a91172f6af6a9859239e86c2042b6"
    },
    {
      "sha": "e94a2e7779",
      "message": "Making it so github workflows can see if we have memory leaks as well as (#49)",
      "date": "2025-03-10",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/49",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/e94a2e77792dfdf0f21f2293f0af961ecf51d4ab"
    },
    {
      "sha": "1e6c23bf3c",
      "message": "Add server version validation during module loading (#48)",
      "date": "2025-03-10",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/48",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/1e6c23bf3c69969722f3093c43f002516d6f462e"
    },
    {
      "sha": "99c9ad312b",
      "message": "Fixing memory leak for ValkeyGILGuard<ValkeyString> CONFIG GET/SET (#181)",
      "date": "2025-03-07",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/181",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/99c9ad312b4a248172543a1170572fef4b7d34a9"
    },
    {
      "sha": "99c9ad312b",
      "message": "Fixing memory leak for ValkeyGILGuard<ValkeyString> CONFIG GET/SET (#181)",
      "date": "2025-03-07",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/181",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/99c9ad312b4a248172543a1170572fef4b7d34a9"
    },
    {
      "sha": "2ca076c5e5",
      "message": "Making inital commit for adding defrag wrappers (#154)",
      "date": "2025-03-07",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/154",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/2ca076c5e52e55f28ae84ddf9e95356786b4c9fb"
    },
    {
      "sha": "8077d5874e",
      "message": "Code cleanup: removing unused dependencies in tests, removing digest (#44)",
      "date": "2025-02-03",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/44",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/8077d5874e945bb8cb1dd6ab9b908b99e0d76d2d"
    },
    {
      "sha": "56f631f742",
      "message": "Fixing capacity calcualtion and adding a unit test to make sure capacity caluclation matches actual capacity (#43)",
      "date": "2025-01-30",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/43",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/56f631f74266e2338716316a8c8f27eb43c51179"
    },
    {
      "sha": "14ad3d053d",
      "message": "Adding optional arg to BF.INSERT to allow users to check if their bloom filter can reach the desired size (#41)",
      "date": "2025-01-30",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/41",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/14ad3d053daa695984383bfc37723f9e98f7237e"
    },
    {
      "sha": "20efd95873",
      "message": "Add dump and restore test (#42)",
      "date": "2025-01-27",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/42",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/20efd958738b0a321413d61427af50be4b1030ae"
    },
    {
      "sha": "591ab10bcc",
      "message": "Adding a bloom command keyspace test (#40)",
      "date": "2025-01-17",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/40",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/591ab10bcc7c6eb722a67dec4143736db42aba61"
    },
    {
      "sha": "1c949fb2a7",
      "message": "Add test for loading rdb onto non-bloom cluster (#36)",
      "date": "2025-01-03",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/36",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/1c949fb2a73a7f899c898928c60a4aca8f7fa037"
    },
    {
      "sha": "3589d30755",
      "message": "Adding bloom defrag hits and misses to info, added check these metrics get incremented in defrag test (#33)",
      "date": "2024-12-13",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/33",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/3589d30755eedc829fe2902e9dde053a3e092e04"
    },
    {
      "sha": "a5ec8dea6e",
      "message": "Adding bloom acl category to commands. Added tests to check that the commands contain the correct acl categories (#29)",
      "date": "2024-12-10",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/29",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/a5ec8dea6efc7fb3a585fe6faaf2d3467dfc66e1"
    },
    {
      "sha": "d8a05083c9",
      "message": "Updating defragmentation to defrag both bloomfiltertype and bloomfiler structs (#24)",
      "date": "2024-12-10",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/24",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/d8a05083c92a69cee9fef1e40af7bb8c4f14789f"
    },
    {
      "sha": "67855050db",
      "message": "feat(digest): Digest wrappers (#102)",
      "date": "2024-12-10",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/102",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/67855050dba6ff21f179b5389ebbda8e1c119265"
    },
    {
      "sha": "eaa218fda8",
      "message": "Adding a wrong type error message when performing a bloom operation on a non bloom key (#30)",
      "date": "2024-12-06",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/30",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/eaa218fda810808aa0030be8a9ef0a2ab88a88ab"
    },
    {
      "sha": "f10a4e5512",
      "message": "Add tightening_ratio support in BloomFilterType structure (#26)",
      "date": "2024-12-06",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/26",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/f10a4e5512d87661746366b4d83bb21be8d1b552"
    },
    {
      "sha": "5ff3a8d7ff",
      "message": "Merge pull request #143 from hahnandrew/fix/mismatched-types",
      "date": "2024-12-06",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/143",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/5ff3a8d7ff1948caa0ba1e77f3a318230caff6a7"
    },
    {
      "sha": "34d6fb086c",
      "message": "Updating how we create BloomFilter from rdb loads and upgrading bloomfilter dependency to version 3.0 (#23)",
      "date": "2024-12-04",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/23",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/34d6fb086c60c08063fa6c988b26080d700c3bfc"
    },
    {
      "sha": "34d6fb086c",
      "message": "Updating how we create BloomFilter from rdb loads and upgrading bloomfilter dependency to version 3.0 (#23)",
      "date": "2024-12-04",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/23",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/34d6fb086c60c08063fa6c988b26080d700c3bfc"
    },
    {
      "sha": "86251442e0",
      "message": "(fix): alias type parameters to support multi architecture builds",
      "date": "2024-12-01",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/143",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/86251442e01ba9c12b1b11d3a5ff83b3012685ba"
    },
    {
      "sha": "0a2bf02678",
      "message": "Merge pull request #120 from zackcam/main",
      "date": "2024-11-05",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/120",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/0a2bf026783583d02fd0aeae605d1705cd970103"
    },
    {
      "sha": "3229636189",
      "message": "Adding capabilty for creating custom ACL categories as well as setting custom and existing ACL categories. Added feature flags to acl categories and including a new 8.0 feature flag",
      "date": "2024-11-04",
      "repo": "valkeymodule-rs",
      "pr_url": "https://github.com/valkey-io/valkeymodule-rs/pull/120",
      "commit_url": "https://github.com/valkey-io/valkeymodule-rs/commit/32296361898a6b3e5eaea3fd420416625776d6a9"
    },
    {
      "sha": "dee8a7eebd",
      "message": "Adding github workflow for building, running format checks, unit tests, integration tests and ASAN testing",
      "date": "2024-09-19",
      "repo": "valkey-bloom",
      "pr_url": "https://github.com/valkey-io/valkey-bloom/pull/5",
      "commit_url": "https://github.com/valkey-io/valkey-bloom/commit/dee8a7eebd51fd2a64d40aa3c62743a9c730128e"
    }
  ]
}

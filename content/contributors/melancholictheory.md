{
  "title": "melancholictheory",
  "login": "melancholictheory",
  "avatar_url": "https://avatars.githubusercontent.com/u/61789920?v=4",
  "score": 33,
  "commit_count": 32,
  "review_count": 1,
  "repos": [
    "valkey",
    "valkey-doc",
    "valkey-operator"
  ],
  "commit_list": [
    {
      "sha": "c95c3f3fc9",
      "message": "fix(acl): handle unresolvable user password Secrets per user (#870)",
      "date": "2026-12-18",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/870",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/c95c3f3fc9edf7c919e5a0b54c002a3d99d0a07a"
    },
    {
      "sha": "d208a41243",
      "message": "fix(cluster): wait for replica sync before rolling next replica or primary (#854)",
      "date": "2026-12-16",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/854",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/d208a412431f5265c3965eeb9ae1576c98d76bd3"
    },
    {
      "sha": "c001d7321b",
      "message": "fix(cluster): prevent ghost masters during rolls and bump epoch via CLUSTER BUMPEPOCH (#816)",
      "date": "2026-12-15",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/816",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/c001d7321bda744ea059dd6170fd413c2663f695"
    },
    {
      "sha": "db49e2d9a4",
      "message": "fix: attach and sync scale-out replicas before migrating slots (#745)",
      "date": "2026-12-07",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/745",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/db49e2d9a4e6aa7a768be44c205c9da77fe5e2c6"
    },
    {
      "sha": "7c23336890",
      "message": "fix: wait for confirmed peers before assigning slots and merge split partitions (#747)",
      "date": "2026-12-04",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/747",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/7c23336890bc927dbc89c23c7f12649eac8e0d3b"
    },
    {
      "sha": "b1afc34226",
      "message": "feat: fail each shard back to its node-index 0 member (#617)",
      "date": "2026-11-30",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/617",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/b1afc34226599f3d3e33ff242c0bad6beedf9da4"
    },
    {
      "sha": "b38585b6df",
      "message": "fix: set a live config key back to its default when it leaves spec.config (#539)",
      "date": "2026-11-30",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/539",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/b38585b6df27d63f74bdb77992de266b77cc04aa"
    },
    {
      "sha": "009e06b416",
      "message": "fix: handle empty ACL passwords (#643)",
      "date": "2026-11-24",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/643",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/009e06b41685001f1429b98617e82e36a332385f"
    },
    {
      "sha": "a1034088b4",
      "message": "fix: wait for PodReady before marking the cluster ready (#687)",
      "date": "2026-11-23",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/687",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/a1034088b4a3f8ad4973672d38940aad07b01626"
    },
    {
      "sha": "13c5441aac",
      "message": "feat: pause reconciliation with the valkey.io/pause-reconciliation annotation (#564)",
      "date": "2026-11-13",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/564",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/13c5441aac0a04f585ce0bb3f5840ea4b72a1c19"
    },
    {
      "sha": "909160898b",
      "message": "Require default image flags (#551)",
      "date": "2026-11-11",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/551",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/909160898b13f16d64151782c48a843c35d68f9d"
    },
    {
      "sha": "3efc4f0016",
      "message": "fix: start a crashed primary over as a new node when it has a replica (#537)",
      "date": "2026-11-11",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/537",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/3efc4f00168a129df43cddabf1adb4d811554724"
    },
    {
      "sha": "dfe3824a9e",
      "message": "fix: keep reconciling the cluster when a user password Secret cannot be read (#502)",
      "date": "2026-11-11",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/502",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/dfe3824a9ecb33b59942cd0e53be0c8187fb3778"
    },
    {
      "sha": "0d9dd1ab69",
      "message": "Document that ACL DIGEST covers roles (#535)",
      "date": "2026-11-06",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/535",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/0d9dd1ab697df05125d46eee949f705965244cc6"
    },
    {
      "sha": "430e109347",
      "message": "docs: example NetworkPolicy for a ValkeyCluster and the flows it needs (#454)",
      "date": "2026-11-03",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/454",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/430e109347e950dd78eedcb347db2b6531da5965"
    },
    {
      "sha": "c0a5b1fa14",
      "message": "fix: rebalance slots onto a shard whose primary was drained but kept its replica (#550)",
      "date": "2026-10-30",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/550",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/c0a5b1fa14dcff216baf7facbbb6a4d29bf53638"
    },
    {
      "sha": "2642741016",
      "message": "fix: probe a superseded pod at its current IP before replacing it (#538)",
      "date": "2026-10-22",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/538",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/2642741016eb3b99cabb2ebacb46785774fc06e8"
    },
    {
      "sha": "3461ac1a71",
      "message": "fix: reject a ValkeyCluster name its StatefulSets cannot carry (#496)",
      "date": "2026-10-22",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/496",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/3461ac1a71072c31795c858cbe693e45e36c13b2"
    },
    {
      "sha": "8f67ab1368",
      "message": "Include roles in ACL DIGEST (#4694)",
      "date": "2026-10-14",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4694",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8f67ab13683d6d31cde5925948df68dab0835651"
    },
    {
      "sha": "1eee90a967",
      "message": "fix: say in the status when a primary's roll is waiting for a synced replica (#483)",
      "date": "2026-10-08",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/483",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/1eee90a967584fb810288b07a394e57fc2bc29e3"
    },
    {
      "sha": "01892dd7e4",
      "message": "fix: ask the peers, not the node, whether a cluster member is failing (#442)",
      "date": "2026-09-24",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/442",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/01892dd7e4bddf60e04aba199d1b7115b118fae6"
    },
    {
      "sha": "0357c3156c",
      "message": "fix: replace a pod its StatefulSet can no longer replace (#410)",
      "date": "2026-09-23",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/410",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/0357c3156c4683bcb03122830185f70e6192ebf3"
    },
    {
      "sha": "e23ccb31db",
      "message": "Add ACL DIGEST command (#4446)",
      "date": "2026-08-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4446",
      "commit_url": "https://github.com/valkey-io/valkey/commit/e23ccb31db50b7e26c667901eca5966b462f9ff9"
    },
    {
      "sha": "c862e802e6",
      "message": "Document the ACL DIGEST command (#469)",
      "date": "2026-08-31",
      "repo": "valkey-doc",
      "pr_url": "https://github.com/valkey-io/valkey-doc/pull/469",
      "commit_url": "https://github.com/valkey-io/valkey-doc/commit/c862e802e6fc417e570a6b3ae5e230cb53d51870"
    },
    {
      "sha": "e299a9adf3",
      "message": "fix: surface a failed ACL apply on the cluster status (#400)",
      "date": "2026-08-26",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/400",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/e299a9adf350535e466827d7f609c910bf20572b"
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
      "sha": "c33988f583",
      "message": "feat: gate ACLApplied on an ACL revision user so permission edits are honest (#382)",
      "date": "2026-08-18",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/382",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/c33988f58364d6850380cabd926871d5f39d6c45"
    },
    {
      "sha": "79866214ad",
      "message": "test(e2e): assert cluster teardown against the cluster the spec deletes (#379)",
      "date": "2026-08-18",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/379",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/79866214ad3affee9f6867e4760514848ccd739f"
    },
    {
      "sha": "eb1d4672da",
      "message": "feat: apply ACL changes live without rolling pods (#319)",
      "date": "2026-08-10",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/319",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/eb1d4672dae0725cff7df43461743b6856358e3f"
    },
    {
      "sha": "252ff4f450",
      "message": "feat: configurable terminationGracePeriodSeconds for graceful failover (#271)",
      "date": "2026-07-10",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/271",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/252ff4f45035d8ddd9445911147d3d60ee07b7ec"
    },
    {
      "sha": "21dd262717",
      "message": "feat: inject shutdown-on-sigterm failover by default (#268)",
      "date": "2026-06-23",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/268",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/21dd262717e51d28f647d49ead4a73d4185768be"
    },
    {
      "sha": "4cfb2d60e6",
      "message": "feat: fail over to the highest-offset replica (#249)",
      "date": "2026-06-19",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/249",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/4cfb2d60e66adfff2a6ad95f3fbe4bf3ce8dcda4"
    }
  ],
  "review_list": [
    {
      "sha": "d8fef4a59e",
      "message": "(feat) version gating initial support  (#307)",
      "date": "2026-09-04",
      "repo": "valkey-operator",
      "pr_url": "https://github.com/valkey-io/valkey-operator/pull/307",
      "commit_url": "https://github.com/valkey-io/valkey-operator/commit/d8fef4a59e2cc69632538d31f2b63447d06df28c"
    }
  ]
}

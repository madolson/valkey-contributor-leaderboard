{
  "title": "quanyeyang",
  "login": "quanyeyang",
  "avatar_url": "https://avatars.githubusercontent.com/u/155656201?v=4",
  "score": 33,
  "commit_count": 23,
  "review_count": 10,
  "repos": [
    "libvalkey",
    "valkey",
    "valkey-review-bot"
  ],
  "commit_list": [
    {
      "sha": "5db0f23a87",
      "message": "Fix idle IO thread restart after scaling back to one thread (#5227)",
      "date": "2026-12-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5227",
      "commit_url": "https://github.com/valkey-io/valkey/commit/5db0f23a878ddd0fadc5b3fb2771a562303f484b"
    },
    {
      "sha": "2b08b68386",
      "message": "Propagate consumers created by empty XREADGROUP, XCLAIM and XAUTOCLAIM (#4961)",
      "date": "2026-12-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4961",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2b08b683860aee598eecb814e7d6b10ab44c68c7"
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
      "sha": "ac364d1f51",
      "message": "Label PRs when the bot marks them ready for human review",
      "date": "2026-12-03",
      "repo": "valkey-review-bot",
      "pr_url": "https://github.com/valkey-io/valkey-review-bot/pull/68",
      "commit_url": "https://github.com/valkey-io/valkey-review-bot/commit/ac364d1f511b92f10264ecf01de5ab688f0171ed"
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
      "sha": "255018c000",
      "message": "Fix module blocking of RESP3 Pub/Sub clients (#4863)",
      "date": "2026-10-27",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4863",
      "commit_url": "https://github.com/valkey-io/valkey/commit/255018c000bebdfbaf033a6c7031977ae20e9e5b"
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
      "sha": "2fce936b3f",
      "message": "Skip raw TSC when the kernel clocksource is not tsc (#4707)",
      "date": "2026-10-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4707",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2fce936b3f934e879cd2dce20d263191eef07cb5"
    },
    {
      "sha": "3284afd3c1",
      "message": "Report pending SO_ERROR when non-blocking recv returns EAGAIN (#360)",
      "date": "2026-09-25",
      "repo": "libvalkey",
      "pr_url": "https://github.com/valkey-io/libvalkey/pull/360",
      "commit_url": "https://github.com/valkey-io/libvalkey/commit/3284afd3c1e4fbfd58d4ffb9a74d25126f018a35"
    },
    {
      "sha": "06d35aca65",
      "message": "tests/rdma: isolate RXE from host RDMA devices (#4593)",
      "date": "2026-09-15",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4593",
      "commit_url": "https://github.com/valkey-io/valkey/commit/06d35aca655f80e07d12585fc3ce110ccdeb5321"
    },
    {
      "sha": "12f9331312",
      "message": "tests/rdma: improve diagnostics for sporadic connection failures (#4586)",
      "date": "2026-09-01",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4586",
      "commit_url": "https://github.com/valkey-io/valkey/commit/12f93313122599abab5d97340afa3ad965d37760"
    },
    {
      "sha": "75215a56cb",
      "message": "Fix RDMA UAF: connection freed inside callHandler (#4534)",
      "date": "2026-08-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4534",
      "commit_url": "https://github.com/valkey-io/valkey/commit/75215a56cb9fbf1b8aeb20a596204b0cda7929af"
    },
    {
      "sha": "7536bee63b",
      "message": "Fix flaky multi-part AOF manifest tests (#4491)",
      "date": "2026-08-20",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4491",
      "commit_url": "https://github.com/valkey-io/valkey/commit/7536bee63bb7e6cdd531b9832bbd2ede91878224"
    },
    {
      "sha": "1e7a8f3105",
      "message": "Skip IO-thread read-done followup unless update_state sync-invokes handlers (#4401)",
      "date": "2026-08-13",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4401",
      "commit_url": "https://github.com/valkey-io/valkey/commit/1e7a8f3105eefa85bf43c7361dbe9bc87b5327bd"
    },
    {
      "sha": "8abd07fff2",
      "message": "Fix slow-clocksource check for HW monotonic clock and non-x86 advisories (#4272)",
      "date": "2026-08-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4272",
      "commit_url": "https://github.com/valkey-io/valkey/commit/8abd07fff268f70f3bf676fad929d687d632968f"
    },
    {
      "sha": "2fa20454ab",
      "message": "Fix re-entry into processPendingCommandAndInputBuffer on blocked clients (#4376)",
      "date": "2026-08-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4376",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2fa20454ab71638b6388812383b2fa6e993db66d"
    },
    {
      "sha": "dad4b1e662",
      "message": "Fix frozen monotonic clock on unsynchronised TSC hosts (#4346)",
      "date": "2026-08-10",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4346",
      "commit_url": "https://github.com/valkey-io/valkey/commit/dad4b1e662c220a2ee8acfe329959a3bacd1e7c9"
    },
    {
      "sha": "b2fb0e13f5",
      "message": "Fix/ready key blocked client uaf (#4212)",
      "date": "2026-08-07",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4212",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b2fb0e13f5b4c8c2fb63dcfc2c37a067a0d6d20b"
    },
    {
      "sha": "2dfee30cf5",
      "message": "tests/rdma: add valkey-benchmark --rdma stress for RDMA + IO threads (#4025)",
      "date": "2026-08-06",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4025",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2dfee30cf542115ab22411afc0533119c94902e9"
    },
    {
      "sha": "eb5a7857e6",
      "message": "Fix RDMA + IO threads re-entrancy and busy-loop via connection postpone masks (#3611)",
      "date": "2026-08-05",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/3611",
      "commit_url": "https://github.com/valkey-io/valkey/commit/eb5a7857e6f31158d7fbdd454eca70f7581b4243"
    },
    {
      "sha": "b349fe2821",
      "message": "Prevent double-free of the module timer when the callback stops it (#4211)",
      "date": "2026-08-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4211",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b349fe2821e3998534b1454c1b64a478daf8c6b7"
    },
    {
      "sha": "af321c4dfd",
      "message": "Fix RESP3 push frame torn apart on self-publish with copy avoidance (#4253)",
      "date": "2026-08-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4253",
      "commit_url": "https://github.com/valkey-io/valkey/commit/af321c4dfd1b49f53a15cd12a1b28a843f414def"
    },
    {
      "sha": "f4dc3ca09e",
      "message": "Check and reject invalid slot import job names during RDB load (#4210)",
      "date": "2026-07-21",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4210",
      "commit_url": "https://github.com/valkey-io/valkey/commit/f4dc3ca09eb650c2fe14060090a41c524eca803f"
    }
  ],
  "review_list": [
    {
      "sha": "b3ee39a73a",
      "message": "Fix RDMA resource destruction order to prevent CQ and fd leaks (#6180)",
      "date": "2026-12-31",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/6180",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b3ee39a73ae90932debdf7e9f09ef1e5e9132993"
    },
    {
      "sha": "af9a8f9144",
      "message": "Fix outdated RDMA startup options and config name in RDMA.md (#6163)",
      "date": "2026-12-29",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/6163",
      "commit_url": "https://github.com/valkey-io/valkey/commit/af9a8f9144a27e81f0d37445ba4ed0e4427d0ab9"
    },
    {
      "sha": "b72ba78bf2",
      "message": "Move prepareClientToWrite out of loop for HMGET command (#4831)",
      "date": "2026-12-12",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4831",
      "commit_url": "https://github.com/valkey-io/valkey/commit/b72ba78bf2a949655531e973d587b07e94a77969"
    },
    {
      "sha": "864ec42c53",
      "message": "Fix sentinel hello epoch test when run after other units (#5712)",
      "date": "2026-12-03",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5712",
      "commit_url": "https://github.com/valkey-io/valkey/commit/864ec42c532a65c0c816b4524add8bc6d12df834"
    },
    {
      "sha": "0be4771957",
      "message": "Skip unblocked clients in processPendingCommandAndInputBuffer (#5438)",
      "date": "2026-11-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5438",
      "commit_url": "https://github.com/valkey-io/valkey/commit/0be4771957c2ead967bc05657893d2beae5d92a8"
    },
    {
      "sha": "339d8610e1",
      "message": "Don't free the client that is executing a command when a blocked client's re-executed command evicts clients (#5435)",
      "date": "2026-11-17",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/5435",
      "commit_url": "https://github.com/valkey-io/valkey/commit/339d8610e1192ab1c02be1b1af7d6c57916d9747"
    },
    {
      "sha": "2552339180",
      "message": "Expire stale Sentinel primary-down reports before quorum checks (#4913)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4913",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2552339180c60d22b5255fdb38a6b8166c9fed04"
    },
    {
      "sha": "2552339180",
      "message": "Expire stale Sentinel primary-down reports before quorum checks (#4913)",
      "date": "2026-11-11",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4913",
      "commit_url": "https://github.com/valkey-io/valkey/commit/2552339180c60d22b5255fdb38a6b8166c9fed04"
    },
    {
      "sha": "382a134959",
      "message": "Rewrite ready-key UAF fix with rotation-based iteration (#4472)",
      "date": "2026-08-25",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4472",
      "commit_url": "https://github.com/valkey-io/valkey/commit/382a134959b7a437df9b56133624f2cc1408768e"
    },
    {
      "sha": "36aca4bfb8",
      "message": "Skip IO-thread write-done client re-lookup unless update_state sync-invokes handlers (#4440)",
      "date": "2026-08-18",
      "repo": "valkey",
      "pr_url": "https://github.com/valkey-io/valkey/pull/4440",
      "commit_url": "https://github.com/valkey-io/valkey/commit/36aca4bfb8a359b558ee9ec352f42c168b2992af"
    }
  ]
}

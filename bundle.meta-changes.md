With the release of `core` version `8.0.0`, we changed the contents of `bundle.meta`.

For each of the below, a find-and-replace will get you up and running.

| Old Key      | New Key              |
| ------------ | -------------------- |
| `frontend`   | `isLoadingSample`    |
| `test_poll`  | `isTestingAuth`      |
| `first_poll` | `isPopulatingDedupe` |
| `limit`      | `limit` (no change)  |
| `page`       | `page` (no change)   |
| `hydrate`    | removed              |

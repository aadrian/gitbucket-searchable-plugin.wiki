Places where the plugin handles something on its own today, with what to check: whether GitBucket already offers
it, whether it could, and what would change in the plugin. Working notes, open for discussion.

The places in the code carry a comment tag (`CORE-GAP(move)` or `CORE-GAP(infra)`), so they are easy to find:

```
grep -rn CORE-GAP src
```

Paths are relative to `src/main/scala/io/github/aadrian/searchable/`, except `Plugin.scala` (`src/main/scala/`)
and the templates (`src/main/twirl/io/github/aadrian/searchable/`).

## API keys

The search API returns GitBucket's issue objects plus a few keys API clients use.

| Topic | In the plugin | Today | To check |
|---|---|---|---|
| `GET /api/v3/meta` | `controller/MetaApiController.scala` | Command-line clients ask it for the server version before a search; the plugin answers with a fixed version. | An answer from GitBucket with its own version; the plugin's route would then go. |
| `node_id` on issues and users | `controller/SearchableApiController.scala` (`nodeId`) | Adds an opaque, stable `node_id`, which command-line clients use as the object's id. | `node_id` in GitBucket's API objects. |
| `labels_url`, `events_url` | `controller/SearchableApiController.scala` | Adds both keys to the issue items. | Both keys in GitBucket's issue JSON. |
| Empty keys as `null` | `controller/SearchableApiController.scala` (`NullableKeys`) | Sends `assignee` and `milestone` as `null` when empty. | The same in GitBucket's issue JSON. |
| `id` of API issues | (none) | `id` is `0` in API issue objects, in GitBucket's issues API as in the search items. | Whether clients that key issues by `id` are affected. |

## Plugin API

| Topic | In the plugin | Today | To check |
|---|---|---|---|
| Change notifications | `index/IndexHooks.scala` | Hooks report pushes, new issues, pull requests and comments. Title and text edits, labels, assignees, milestones and wiki edits come from a periodic check and from the database. | Hooks for these changes. |
| Periodic check | `index/Indexer.scala` (`check`) | Every 10 minutes and at startup, reads the issues and wikis changed since the last check. | With hooks for all changes, only at startup. |
| Labels, assignees, milestones | `search/IssueSearchQuery.scala` (`DatabaseFilter`), `search/IssueDbFilters.scala` | Read from the database at every search. | Indexing them, once hooks report their changes. |
| Timing of hooks | `index/IndexWorker.scala` | Hooks run inside the request's transaction; the plugin waits 2 seconds before reading the item. | A hook after the commit. |
| Loading API issues | `search/IssueItems.scala` | Builds the issue objects of a result page in a few queries, following GitBucket's own assembly. | A batch variant in GitBucket that plugins can call. |
| Close date and merged flag | `index/Indexer.scala` (`CloseActions`) | Derived from the comment actions (`close`, `close_comment`, `merge`). | Columns or a helper for both. |
| Date columns in plugin queries | `index/Indexer.scala`, `search/IssueItems.scala` (`utilDates`) | With the usual Slick imports, Slick's `java.sql.Date` type takes precedence over GitBucket's `java.util.Date` one; one line brings it back. | A note in the plugin documentation, or imports that avoid it. |
| Providing search | `Plugin.scala` (controllers) | Plugin routes for `/search` and `/:owner/:repository/search` answer first and hand back what they don't answer. | A search extension point. |
| Header search box | `Plugin.scala` (`javaScripts`) | A small script sets the placeholder to "Search". | A setting or hook for the placeholder. |
| Notes on search pages | `controller/SearchableRepositoryController.scala` (`withStaleNote`) | Adds its note (results from an older index during a rebuild) after the search form. | A slot for plugin content in the search templates. |
| Paging in search templates | `controller/SearchableRepositoryController.scala` (`fillPage`) | GitBucket's templates page through a complete list; the plugin passes a full-length list with only the current page filled. | Templates that take one page and the total. |
| CSRF token in plugin forms | `admin.scala.html` (`csrfField`) | Reads the token from the session. | A form helper for plugins. |

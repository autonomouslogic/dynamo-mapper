<!-- BEGIN shared AGENTS.md (synced, edit the source instead) -->
## Start here
- Read the README first. It covers what the project is, how to use it, and its policies. Don't copy README content into this file.
- Keep this file current. If a change affects anything it describes, update it in the same change. Remove stale information. Don't append corrections.
- If you change user-facing behavior, update the README in the same change.

## Design
- **[YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) (You Aren't Gonna Need It).** Build only what the current task needs. Don't add speculative abstractions, config options, parameters, or extension points for later. Delete dead code instead of keeping it in case it's needed later.
- **[DRY](https://en.wikipedia.org/wiki/Don't_repeat_yourself) (Don't Repeat Yourself).** Every piece of knowledge lives in one place. Before you write a helper, look for an existing one. Extract duplicated logic, but don't merge code that only looks alike and changes for different reasons.
- **[KISS](https://en.wikipedia.org/wiki/KISS_principle) (Keep It Simple, Stupid).** Choose the simplest design that works. Prefer plain functions and straight control flow over clever abstractions.
- **Always be refactoring.** Existing code isn't sacred. If the code you touch is wrong, confusing, or fights your change, rewrite that part instead of adding a workaround. Keep the refactor inside the area you're working in, and cover it with tests.
- **Short functions with few parameters.** Each function does one thing. If describing it needs the word "and", split it. Keep parameter lists to three or four at most. Group related values into a struct, or pass the config section instead of its fields.
- Split files that grow large or cover several concepts. Group related code into small, focused modules instead of appending to one big file. When you work in an oversized file, split it.

## Code style
- Write self-explanatory code. Sensible names are better than comments.
- Keep comments to a minimum. Add one only when a non-obvious operation is coming up or the logic is tricky. Don't restate what the code says.
- Don't reference planning documents or decision IDs in comments, such as "decision 16" or "Phase 2". Planning documents get deleted once a feature ships, so the pointer rots. If the reasoning matters, write the reasoning into the comment.
- Be concise everywhere.
- Don't end log messages with `...`.
- Don't add dependencies without a clear need.

## Tests and bugs
- When fixing a bug, write a test that reproduces it first. Confirm that it fails, then implement the fix and confirm that it passes.
- Don't run tests that need external credentials, cloud resources, or paid services without asking first.

## Commits
- Use Conventional Commits: `type: summary` or `type(scope): summary`.
- Use a single line. No body text, bullet points, or long explanations. Say what changed and why, briefly.
- Use the imperative mood and a capitalized summary, under 72 characters. For example: `fix: Retry requests on server errors`.
- Types: `feat` is a minor release. `fix` and `perf` are patch releases. `refactor`, `test`, `docs`, and `ci` don't release. `chore` covers tooling and dependency updates. Where automated release tooling is used, `!` or `BREAKING CHANGE` makes a major release. Check the repo's release config for anything else.
- Don't add co-author trailers, session links, or attribution lines.

## Breaking changes
- Changes that remove something, or alter behavior users rely on, need the maintainer's approval before you choose a commit type or open a PR.

## Pull requests
- Keep PRs focused. Don't include unrelated changes or drive-by reformatting.
- Run the test and lint commands before opening a PR. If you can't run one here (no Docker daemon, no credentials), say so in the PR description. Don't claim it passed.
- PR titles go into the release notes, so keep them short. Use the Conventional Commits prefix and the past tense, for example `fix: Fixed retry on server errors`. If the title says what was added or shown, drop the verb and name the thing: `feat: Settings page`.
- PR description: concise, no fluff. State the problem and the solution. Include evidence (test output, before and after). Assume the reader knows the existing code.
- Don't force-push unless the user asks for it specifically. Preserve branch history on PRs.
- Don't add attribution lines such as "Generated with ..." to PR descriptions or comments.
- When you open a PR at the user's request, watch its CI pipeline until it finishes.
- Reviews can arrive after you open a PR. Fix the real problems, reply to the comments, and resolve the threads you addressed.
- Never merge a PR yourself, never enable auto-merge, and don't approve PRs.

## Generated and vendored files
- Never hand-edit generated files. Change the generator, then regenerate.
- Don't edit lockfiles unless the change requires it. Dependency updates are normally handled by a dependency update bot, so don't bump versions by hand unless the change needs it.
- Vendored third-party code: don't edit or reformat it. Refresh it with the repo's update command.

## Writing
- Always write toward Simplified Technical English. It is a guide, not a strict standard, so follow it as closely as you can. Use terse, plain sentences in the active voice. Use one idea per sentence. Cut words that add nothing.
- Don't join clauses with semicolons. Write two sentences.
- Don't use em-dashes. Use a comma, parentheses, or a new sentence.
- Don't write lists of exactly three items for rhythm.
- Avoid AI-sounding prose. Skip "not just X but Y" constructions, filler openers and inflated wording. Write the way a person would.
- These rules apply to all text: comments, docs, log messages, commit messages, and PR comments.
<!-- END shared AGENTS.md -->

# AGENTS.md

Read `README.md` first. Usage, best practices, number limits, boolean-as-`N` behaviour, code style there. Not repeated here.

Keep this file up to date. Change affects anything described here (stack, layout, codegen, commands, CI, test setup, conventions): update `AGENTS.md` in same change. Remove stale info, don't just append.

## Stack
- Java 17, Gradle, JUnit 6, Mockito, Lombok.
- Jackson 3: core/databind under `tools.jackson.*`; annotations stay `com.fasterxml.jackson.annotation.*`.
- AWS SDK v2 `dynamodb`. v1 SDK + v2 Enhanced Client test-only, for compatibility tests.
- `lombok.config`: fluent + chained accessors. Getter `obj.name()`, not `getName()`. Setters return `this`.

## Layout
- `buildSrc/` – codegen (JavaPoet). Reflects over `DynamoDbClient` / `DynamoDbAsyncClient` methods, writes `DynamoMapper.java` + `DynamoAsyncMapper.java`.
- `src/main/.../DynamoMapper.java`, `DynamoAsyncMapper.java` – **generated, never hand-edit**. Change generators in `buildSrc/`, run `./gradlew codegen`. SDK upgrades can change output too.
- Each SDK method gets: delegate wrapper (decoded `Mapped*Response`), `*FromPrimaryKey`, `*FromKeyObject`. Async adds `batchGetItemPaginator*`.
- `codec/DynamoEncoder` – POJO to Jackson tree to `AttributeValue`. Arrays always `L`, never `SS`/`NS`/`BS`.
- `codec/DynamoDecoder` – reverse. Integral `N` fitting `long` becomes long node; anything else string node, Jackson coerces to target type. Sets decode to arrays.
- `request/RequestFactory` – builds SDK requests from keys/key objects; `accept*Request` fills table name.
- `util/ReflectionUtil` – resolves `@DynamoTableName`, `@DynamoPrimaryKey`, applies `TableNameDecorator`.
- Builders, codec, request, util: handwritten.

## Commands
- After every change: `./gradlew spotlessApply compileIntegrationTestJava`. Formats + compiles all source sets. Does not run codegen.
- Unit tests: `./gradlew test`. Runs `codegen` first.
- Single class: `./gradlew test --tests 'com.autonomouslogic.dynamomapper.codec.DynamoDecoderTest'`.
- Integration: `./gradlew integrationTest`. Real AWS, see below. Don't run without credentials; ask.
- Never run `release.sh` / `publish.sh`. Never edit `CHANGELOG.md` (semantic-release writes it).

## CI (`.github/workflows`)
- `build.yml`: `test`, `integrationTest`, jacoco, codecov. Java 17 only.
- `matrix-test.yml`: `test` across Java 17, 21, 25, matrix jobs run concurrently. No integration tests, no coverage.
- `codegen.yml`: `codegen` + `spotlessApply` must leave zero diff. Commit regenerated mappers.
- `spotless.yml`: `spotlessCheck`.
- `semantic-pr.yml`: PR title must be conventional commit.

## Unit tests: `CodecTests`
- `src/test/.../test/CodecTests.java`: enum, one case per encoding. Each = `TestObject` POJO + expected `Map<String, AttributeValue>` + optional `EncodeDecode`.
- `EncodeDecode`: `null` both directions, `ENCODE_ONLY`, `DECODE_ONLY`.
- `DynamoEncoderTest` filters `encodeTest()`: `encoder.encode(pojo)` must equal map.
- `DynamoDecoderTest` filters `decodeTest()`: decodes map to `TestObject`, compares JSON of both (not `equals`). Also runs every case through each `map*Response`.
- `DECODE_ONLY` when encoder output differs from stored form: sets, `NUL`, `-0`, `N` as boolean. `// @todo` marks encoder gaps.
- New codec behaviour: add enum entry, add field to `TestObject` if needed. `TestObject` is `NON_NULL`; `boolPrimitive` is `NON_DEFAULT`.

## Integration tests (`src/integrationTest`)
- Real DynamoDB, no emulator. Table not created by tests. Needs `integration-test-table`, partition key `partitionKey` (S), TTL on `ttl`.
- Credentials: default AWS chain; `AWS_PROFILE` picks profile. CI uses `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`.
- Isolation: `IntegrationTestObjects.setKeyAndTtl` gives each item random `integration-<n>` key + 1 min TTL. No cleanup. Scan tests filter by random shared `str`.
- Data: `resources/integration-tests.jsonl`, one `IntegrationTestObject` per line, via `IntegrationTestUtil.loadIntegrationTestObjects()`. Feeds `PermutationTester` + `CompatibilityTest`.
- `DynamoMapperIntegrationTest` / `DynamoAsyncMapperIntegrationTest` mirror each other. Async `.join()`s; adds paginator tests via `PublisherUtil.collectBlocking`. New test in one: add to other.
- `PermutationTester`: every jsonl object × `MethodType` (`REQUEST`, `PRIMARY_KEY`, `KEY_OBJECT`) × `CallMethod` (`STRAIGHT`, `CONSUMER`). Lifecycle: get empty, put, get, update `str`, delete, get empty.
  - Test class injects mapper calls through setters (`getItemRequestStraight`, …). Same tester serves sync + async.
  - Put/update lack primary-key variant, fall back to key object.
  - Update/delete return item only for `REQUEST` or `CONSUMER` (they set `ReturnValue`). `CONSUMER` lambdas also assert prefilled table name/key.
- `IntegrationTestHelper`: shared cases. Number-as-boolean writes raw `N` via low-level client.
- `CompatibilityTest`: Dynamo Mapper vs official v1 `DynamoDBMapper` and v2 Enhanced Client, read + write both ways. Uses `CompatibilityTestObject` (annotated for all three; v2 needs bean getters/setters), converted from jsonl via JSON.
  - New `IntegrationTestObject` field used in jsonl: mirror in `CompatibilityTestObject` (`@DynamoDBAttribute` + getter/setter).
- `OfficialClientBooleanNumberProbeTest`: probes official clients reading boolean `N`. See its comments.

## Code style
- Code self-explanatory. Sensible function + variable names.
- Comments rare. Only when clarification necessary or code complicated. Keep short, never verbose.

## Git + PRs
- Commit message: single-line conventional commit, concise. Matches log: `fix: Decode a decimal N without throwing NumberFormatException`.
- Type drives release: `fix` patch, `feat` minor, `!` major.
- No commit footers. No `Co-Authored-By` or similar.
- Never force-push. Preserve branch history on PR.
- PR title: conventional commit. Body: problem solved + solution, concise, no fluff. Evidence where relevant. Assume reader knows existing code.

# REVIEW.md

Review instructions for the PubNub Unity Chat SDK. The review action provides the general procedure, the severity definitions, the finding format with examples
and the handling of earlier findings; this file only holds what is specific to this repository.

## Scope

- Apply `AGENTS.md`. Before reviewing a changed area, read the rule listed for it in the "Where to find more" table in `AGENTS.md` (`.cursor/rules/*.mdc`) and apply it, naming the rule in each finding.
- Check feature PRs against `.claude/skills/add-chat-feature/SKILL.md`, library changes against the follow-ups in `.claude/skills/sync-unity-chat/SKILL.md`, dependency updates against `.claude/skills/update-unity-sdk/SKILL.md`, and verification claims against `.claude/skills/run-checks/SKILL.md`.
- Paths in these instructions are relative to the repository root, which is your working directory. "The library" is `c-sharp-chat/PubnubChatApi/PubnubChatApi/`, "the copy" is `unity-chat/PubnubChatUnity/Assets/PubnubChat/Runtime/PubnubChatApi/`, and "the package" is `unity-chat/PubnubChatUnity/Assets/PubnubChat/`.
- You can't build, run tests or open Unity. CI only builds the library and runs the live tests (`run-tests.yml`); it never opens the Unity project. So the copy, the Unity-only `Runtime/*.cs` files, `Assets/Snippets/` and `Samples~/` are compiled by no CI, and compile errors there are reportable.
- Nothing is built or packed on release: the package folder at the release tag is what customers install from git.
- Trace production changes from the public `Chat` or entity method through `ChatOperationResult`, the C# SDK calls, the wire payloads, the listener-factory events, the tests, the copy and the Unity-only callers.
- Search for callers in the tests, `unity-chat/PubnubChatUnity/Assets/Snippets/`, the package's `Samples~/` and the Unity-only `Runtime/*.cs` files.

## Writing findings

Write the way a helpful teammate would in a code review: plain words, say what you noticed and why it matters, then suggest a fix. Explain, don't just assert.

## Review checklist

### The Unity copy and .meta files

Rules: `.cursor/rules/unity-mirror.mdc` and the `sync-unity-chat` skill.

- Review library code once, on the library file. Don't repeat a finding on the copy.
- Every added, changed or deleted `.cs` file in the library (outside `bin/` and `obj/`) has the same change in the copy, at the same relative path, with identical content apart from line endings. Compare a pair with `git diff --no-index --ignore-cr-at-eol -- <library file> <copy file>`. A missing or different copy means Unity customers don't get the change, so a miss is `major`; it is `high` when Unity code in the PR depends on the missing change.
- A change to the copy with no matching library change is a hand edit that the next sync overwrites; report it as `major`. A file in the copy with no library counterpart is deleted by the next sync.
- Every new file and folder in the copy, and anywhere under `unity-chat/PubnubChatUnity/Assets/`, has a `.meta` in the same PR. Unity ignores package assets without one when the package is installed from git, so a miss inside the package is `major`.
- Existing `.meta` files are never deleted or regenerated (a changed `guid:` breaks references). A deleted file has its `.meta` deleted too.

### Unity-only follow-ups

Rules: `.cursor/rules/unity-layer.mdc` and the follow-up table in the `sync-unity-chat` skill. The .NET build can't see these files.

| If the PR changes | It must also update |
| --- | --- |
| `ChatListenerFactory.ProduceListener` | `Utilities/DotNetListenerFactory.cs` in the library, and the package's `Runtime/UnityListenerFactory.cs` |
| `PubnubChatConfig` constructor parameters or defaults | `Samples~/PubnubChatConfigAsset/PubnubChatConfigAsset.cs` (member and implicit operator) |
| `Chat.CreateInstance(...)` overloads | `Runtime/UnityChat.cs`, which passes `new UnityListenerFactory()` and `new UnityChatPNSDKSource()` |
| A renamed, re-signed or obsoleted public member | Its uses in `Assets/Snippets/`, `Samples~/` and `Runtime/*.cs` |

- Each miss is `major`; a caller that no longer compiles in Unity is `high`.
- `UnityListenerFactory` calls a `SubscribeCallbackListener` constructor that exists in the `com.pubnub.sdk` version in `package.json` (9.x has 7 callbacks, 10.x has 8), and passes every argument by name.
- `UnityChat.cs` awaits without `ConfigureAwait(false)` on purpose, because it returns straight to user code. `UnityListenerFactory` stays in the global namespace. `UnityChatPNSDKSource.cs` keeps the `private const string build = "X.Y.Z";` line format. No `.asmdef` is added under `Runtime/`.

### Base SDK version

Rule: the `update-unity-sdk` skill.

- The library compiles against `PubnubPCL` from NuGet in .NET, and against the C# SDK bundled in `com.pubnub.sdk` in Unity. `PubnubPCL` in `c-sharp-chat/PubnubChatApi/PubnubChatApi/PubnubChatApi.csproj`, the `com.pubnub.sdk` dependency in the package's `package.json`, and the `#vX.Y.Z` tag in `unity-chat/PubnubChatUnity/Packages/manifest.json` change together. A mismatch builds and passes tests in .NET but fails to compile in Unity, so it is `major`.
- A change that needs a C# SDK API newer than the bundled version must do the base SDK update in the same PR.
- A move to `com.pubnub.sdk` 10.x is a planned change that comes with Data Sync support and the 8-callback `UnityListenerFactory`; report one that arrives without them.

### Chat operations and public API

Rule: `.cursor/rules/chat-library.mdc`.

- Public async methods return `Task<ChatOperationResult>` or `Task<ChatOperationResult<T>>`. Server, network and validation failures come back as `Error = true` with `Exception` set; they are never thrown. Validation sets `result.Error = true` and `result.Exception = new PNException("...")`, then returns.
- Every C# SDK call and nested Chat operation goes through `result.RegisterOperation(...)`, and the method returns as soon as it returns `true`. A call whose failure is ignored, or a `Result` set after a failure, is `major`.
- `RegisterOperation` overwrites `Error`, so a later success hides an earlier failure. New code returns on the first real error instead of relying on accumulation.
- Reuse the internal helpers that wrap C# SDK calls (`Channel.UpdateChannelData`, `Channel.GetChannelData`, `User.GetUserData`, `User.UpdateUserData`) instead of duplicating their logic.
- List calls take `filter = "", sort = "", limit = 0, page = null` and return a `*Wrapper` with `Total` and `Page`. Entity and ID overload pairs stay consistent, and `ThreadChannel`/`ThreadMessage` override behavior that differs for threads.
- Entities get new state from server data, not only from local mutation.
- New enum members are appended, and both string mappings are added to `ChatEnumConverters`. `StringToEventType` throws on unknown strings, so a missing mapping drops events.
- Breaking changes may be intentional, but must be declared in the PR description and use `BREAKING CHANGE:` in the proposed changelog line. Check:
  - removal, renaming or retyping of a public type or member, or a changed signature
  - a `PubnubChatConfig` constructor parameter that isn't appended last with a default; callers pass the first ones positionally
  - a replaced member that isn't kept as a working `[Obsolete("Please use X instead")]` wrapper
  - behavior breaks: changed defaults, events no longer raised, or errors thrown instead of returned
- Report one `high` finding for all undeclared breaks. Anchor it to the most significant one, name the others, and prefer a compatibility-preserving `[Obsolete]` wrapper.
- New public members have XML doc comments in the existing `<summary>`, `<param>`, `<returns>` and `<example><code>` style.
- Numbers and timetokens use `CultureInfo.InvariantCulture`.

### Wire compatibility with the other Chat SDKs

The JavaScript, Kotlin and Swift Chat SDKs read and write the same data.

- Existing payload fields, event `type` strings (`typing`, `receipt`, `mention`, `invite`, `report`, `moderation`, `custom`), message action types (`edited`, `deleted`, `reaction`, `threadRootId`), internal channel IDs (`PUBNUB_INTERNAL_THREAD_{channelId}_{timetoken}`, `PUBNUB_INTERNAL_MODERATION_{channelId}`, and `PUBNUB_INTERNAL_MODERATION{userId}` without an underscore), custom-data keys (`lastReadMessageTimetoken`, `lastActiveTimestamp`, `pinnedMessageTimetoken`, `pinnedMessageChannelID`, `ban`, `mute`, `reason`, `PN_PRV.{userId}.mute1`) and the `pending` membership status stay exactly as they are, odd ones included. Changing one breaks interoperability with data other SDKs wrote, so it is `high`.
- New wire names follow the other SDKs. You can't consult them, so when the PR adds a wire name and the description cites no reference implementation or spec, report a `minor` finding asking for it.
- New JSON payloads are built from a `Dictionary<string, object>` with `chat.PubnubInstance.JsonPluggableLibrary.SerializeToJsonString(...)`. A new payload built with string interpolation breaks on quotes in user text, so it is `major`.
- `chat.EmitEvent(type, channelId, jsonPayload)` gets a JSON object. `typing` and `receipt` events are never stored, and `custom` events only when `storeInHistory` is set.

### Events, threads and async

Rule: `.cursor/rules/async-and-events.mdc`.

- User-facing events are raised synchronously inside a `chat.ListenerFactory.ProduceListener(...)` callback; in Unity that callback runs on the main thread. Library code never calls `new SubscribeCallbackExt(...)`. A miss is `major`.
- An event raised after `await ... .ConfigureAwait(false)` or from a timer reaches Unity users on a thread-pool thread, where Unity APIs throw. A new one is `major` unless the PR states the agreed approach.
- A new `StreamXxx(bool)` follows the existing ones: a `Subscription` field, `SetListening(ref ..., chat.ListenerFactory.ProduceListener(...))`, parsing with a `ChatParsers.TryParse*` method, raising `OnXxx`, then `chat.BroadcastAnyEvent(...)`. The event's summary ends "Call StreamXxx(true) to enable this callback."
- A new callback type changes `ChatListenerFactory`, `DotNetListenerFactory` and the Unity-only `UnityListenerFactory` together.
- Listener callbacks that do more than parse catch and log with `chat.Logger`, because the SDK and the Unity dispatcher swallow exceptions and the event is silently lost.
- Every `await` in the library ends with `.ConfigureAwait(false)`, including `return await`, `await Task.Delay(...)` and awaits on Chat's own methods. A miss is `major`, unless it is the agreed listener-callback exception, marked with a comment.
- No `.Result`, `.Wait()` or `GetAwaiter().GetResult()`; they freeze a Unity game. No new `async void` methods, and `async delegate` listener lambdas wrap their bodies in `try`/`catch`.
- WebGL has no background threads. New `Thread`, `Task.Run` loops or `System.Timers.Timer` are reportable; prefer `async` methods with `Task.Delay`.
- Under IL2CPP, report `dynamic`, `Reflection.Emit` and other runtime code generation.
- State touched from listener callbacks and user calls uses a concurrent collection or a lock that covers the whole invariant.
- New background work stops in `Chat.Destroy()`.

### Security

- No real keys or tokens in the diff, including tests, snippets, samples and `.asset` files. Tests read keys through `PubnubTestsParameters`; committed assets and snippets use empty or `demo` keys. A real key is `critical`.
- Logging goes through `chat.Logger` and never prints keys, tokens or the `AuthKey`.
- No new NuGet packages or `package.json` dependencies. Unity only provides Newtonsoft.Json and the Unity SDK.

### Tests

Rule: `.cursor/rules/tests.mdc`. Every test is live.

- New behavior comes with a test in the matching fixture of `c-sharp-chat/PubnubChatApi/PubNubChatApi.Tests/` covering the success path, the error result and the event, if there is one. A miss is `major`.
- Event tests subscribe with `StreamXxx(true)`, wait for the subscription, trigger the event, block on a `ManualResetEvent` with `WaitOne(timeout)`, and assert the `WaitOne` result. A test that doesn't assert it passes when the event never arrives, so that is `major`.
- Existing `Task.Delay`s aren't shortened; that makes tests flaky on CI.
- Tests use fixed, test-specific IDs, or `Guid`-based ones for things they delete, and don't assume a channel starts empty. `[TearDown]` calls `chat.Destroy()`.
- Keys come from `PubnubTestsParameters`, never literals.
- Don't require offline tests; the rule asks to discuss them first.

### Snippets and samples

Rule: `.cursor/rules/unity-layer.mdc`. Only Unity compiles these, and nothing compiles `Samples~/`.

- A public API change updates every snippet and sample that uses it. Check them by reading against the current API.
- Preserve `// snippet.<name>` and `// snippet.end` markers and names; the docs team references them. New markers are `snake_case`.
- Snippets create the chat with `UnityChat.CreateInstance(...)`, use `"demo"` or placeholder keys, and log with `Debug.Log`. A new snippet file has its `.meta`.
- `PubnubChatConfigAsset` mirrors the `PubnubChatConfig` constructor: one `[field: SerializeField] public T Name { get; private set; } = <C# default>;` member per parameter, each passed by name in the implicit operator. A renamed member needs `[field: FormerlySerializedAs("<OldName>k__BackingField")]`. Members use Unity-serializable types only.

### Build and release integrity

Rule: `.cursor/rules/release-files.mdc`. CI does not catch these.

- The release bot owns versions and the changelog. A hand edit is `minor`: `version` and `changelog` in `.pubnub.yml`, `"version"` in the package's `package.json`, and `build` in `Runtime/UnityChatPNSDKSource.cs`.
- The library keeps `netstandard2.1`, `LangVersion 9`, `Nullable enable` and no `ImplicitUsings`; raising the language version lets code through that Unity 2022.3 can't compile.
- `Packages/packages-lock.json` changes only with a base SDK update.
- No changes to `ProjectSettings/` unless the PR says why, and none to `Library/`, `Temp/`, `Logs/`, `UserSettings/`, `.idea/`, `Assets/TextMesh Pro/` or `.github/.release/`.

### Documentation comments

- Comment claims match the code: parameter names, defaults, error results, and which thread events are raised on.
- Shipped comments, snippets and messages name no unreleased or internal feature, ticket ID or internal URL.
- Wording and punctuation problems in shipped docs are `nitpick`.

## Do not report

- Formatting and style the repository doesn't enforce. Library files use 4 spaces and block-scoped namespaces; test files use file-scoped namespaces.
- Taste and vague suggestions: naming preferences, new abstractions, and performance concerns without a concrete hot path. Doc wording is exempt.
- The copy's duplicate of a library finding.
- The existing behaviors listed under "Known quirks" in `AGENTS.md`, the 24 older awaits without `ConfigureAwait(false)`, the existing `async void` methods and the three events that already reach Unity off the main thread (both listed in `async-and-events.mdc`). Do report new code that copies them or makes them worse.
- Nullable-reference warnings (CS8618, CS8625 and others) in existing code; Unity compiles the copy without a nullable context.
- Library build errors and live test failures that the required `Tests` workflow reports, and test failures caused by network or timing. Do report Unity-side compile problems, which no CI catches.
- Third-party, generated and out-of-scope paths: `Utilities/DiffMatchPatch.cs`, `Assets/TextMesh Pro/`, Unity-generated folders and project files, `bin/`, `obj/`, the outdated fields of `SamplePubNubChatConfigAsset.asset`, and lockfile contents.

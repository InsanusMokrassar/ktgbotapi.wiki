Long polling is a technology of getting updates for cases you do not have some dedicated server or you have no opportunity to receive updates via [webhooks](webhooks). More about this you can read in [wiki](https://en.wikipedia.org/wiki/Push_technology#Long_polling).

## Related topics

* [Updates filters](updates-filters)

## Long polling in this library

There are several ways to include work with long polling:

* With `RequestsExecutor#longPolling` (Recommended way)
* With `RequestsExecutor#startGettingOfUpdatesByLongPolling` (Deprecated)
* With `RequestsExecutor#startGettingFlowsUpdatesByLongPolling` (Deprecated)
* By yourself with `GetUpdates` request or `RequestsExecutor#getUpdates` extension

### longPolling

`longPolling` is a simple way to start getting updates and work with bot:

```kotlin
val bot = telegramBot(token)
bot.longPolling(
  textMessages().subscribe(scope) { // here "scope" is a CoroutineScope
    println(it) // will be printed each update from chats with messages
  }
)
```

### startGettingOfUpdatesByLongPolling

The main aim of `startGettingOfUpdatesByLongPolling` extension was to provide more simple way to get updates in automatic mode:

```kotlin
val bot = telegramBot(token)
bot.startGettingOfUpdatesByLongPolling(
  {
    println(it) // will be printed each update from chats with messages
  }
)
```

The other way is to use the most basic `startGettingOfUpdatesByLongPolling` extension:

```kotlin
val bot = telegramBot(token)
bot.startGettingOfUpdatesByLongPolling {
  println(it) // will be printed each update
}
```

The most problem here is the it is very low-level way and you should filter messages by yourself with extracting from updates. In case if you want to use more simple way, you are welcome to [startGettingFlowsUpdatesByLongPolling](#startGettingFlowsUpdatesByLongPolling) topic.

### startGettingFlowsUpdatesByLongPolling

Currently it is the most comfortable and easy way to get updates. Example analog for previous chapter:

```kotlin
val bot = telegramBot(token)
val scope = CoroutineScope(Dispatchers.Default)
bot.startGettingFlowsUpdatesByLongPolling {
  messageFlow.onEach {
    println(it)
  }.launchIn(scope)
}
```

<c><div class="callout info"><div>**Filtering of messages**</div>More info about filtering and working with `FlowsUpdatesFilter` you can get on page with [Updates filters](updates-filters#FlowsUpdatesFilter)</div></c>

## See also

* [Webhooks](webhooks)
* [Updates filters](updates-filters)
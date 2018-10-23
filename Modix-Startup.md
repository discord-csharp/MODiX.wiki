Below is a rundown of `~/Modix/ModixBot.cs`, where startup occurs. This is after the call to `await new ModixBot(config).Run();` in `Program.cs` - which itself is after we set up and inject the configuration.

The first thing that happens after we create a new `DiscordSocketClient` is setting up the dependency map. We add all the relevant services in the `Install()` function, as well as add event hooks for things like Discord.Net logging and global events we keep track of.

Some services are grouped - you may see calls like
```csharp
_map.AddModixCore()
    .AddModixModeration()
    .AddModixPromotions();
```
This is mostly for code clarity - you can see the specific services registered by these methods in `Modix.Services`. If you are adding a new service, you may find it best to add it to one of these groups, to the miscellaneous services within `Install()`, or in a new group entirely.

After setting up dependencies, we build the web host for the HTTP API. Due to limitations in ASP.NET Core's IoC implementation, we actually pass our services on to the web server, build the container there, and use that throughout the application. In this way, we can ensure proper scoping and sharing of services that are shared across both Web and Discord frontends.

```csharp
_host = ModixWebServer.BuildWebHost(_map, _config);
_scope = _host.Services.CreateScope();
```
We then do a manual initialization of our database, to ensure that any pending migrations are applied right away (and errors are thrown before anything runs properly).
```csharp
scope.ServiceProvider.GetRequiredService<ModixContext>()
    .Database.Migrate();
```

Our last little bit of initialization is for our Behavior system - these are different aspects of the bot that need to listen for events, but aren't necessarily commands. Things like automatic invite removal, attachment blacklists, user tracking, etc. 

If you're writing a feature that will make the most sense as a behavior, simply have it implement IBehavior and register it as explained above - the rest will be handled for you. See the existing implementations for examples.
```csharp
_hooks.ServiceProvider = _scope.ServiceProvider;

foreach (var behavior in _scope.ServiceProvider.GetServices<IBehavior>())
    await behavior.StartAsync();
```

Finally, we actually log in, and start an infinite task with `Task.Delay(-1)` to make sure we aren't killed prematurely. We also add a temporary hook to the Ready event, which is removed after the first time it's executed. This starts the web server, and sets the bot's status - it's temporary because we don't want to start the server more than once if Ready fires again, which may happen in the event of a reconnect.

```csharp
await _client.SetGameAsync("https://mod.gg/");
await _host.StartAsync();
_client.Ready -= StartWebserver;
```
After that, the only other thing that `ModixBot.cs` handles is, well, handling commands. Each command gets its own scope within the context of the DI container, and if it errors, we use our slightly friendly event handler to inform the user.

Your frontend code should prefer to provide friendly errors to the user, rather than let exceptions bubble up from the service layer for optimal UX.
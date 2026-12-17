# OrionBloox: guides for Roblox developers

## Field notes for adult creators (18+)

- **Testing a reward button?** [Trace five requests over 2.6 seconds](claimreward-timing.md) and run a local exercise without a purchase.
- **Choosing a Studio plugin?** [Compare a tycoon loop with server checks](studio-plugin-choice.md), including when to skip both.

- **Before you keep a plugin:** [Compare two saves and spot duplicate objects](https://gist.github.com/contactsnormal-sys/af7571c208f3ab082f99b2dc04d065ad). Includes a review sheet you can copy.
- **Before you change a map:** [Find out why testers walked past the workshop](https://gist.github.com/contactsnormal-sys/8aa6c10efc5774a75e1c412dd2964b23). Practice reading first-minute playtest results with fictional data.

## Check your RemoteEvents on the server: a starter against spam and bad arguments

If your tycoon or simulator hands out cash or rewards through a RemoteEvent, remember that the client can fire that event as often as it likes, with any arguments. Roblox's own guidance is to treat everything that arrives from the client as untrusted and to decide on the server.

### The idea in three rules

1. **Rate-limit each player.** Ignore calls that come faster than your game needs.
2. **Check every argument.** Type, range, and whether the thing it names really exists in your server data.
3. **Refuse quietly.** On a bad call, do nothing and keep the decision on the server.

### A minimal server-side pattern

```lua
-- ServerScriptService: minimal guard pattern
local last = {}
ClaimReward.OnServerEvent:Connect(function(player, rewardId)
    local now = os.clock()
    if last[player] and now - last[player] < 1 then return end -- rate limit
    last[player] = now
    if typeof(rewardId) ~= "string" or not Rewards[rewardId] then return end -- argument check
    -- grant the reward here, from server data only
end)

game:GetService("Players").PlayerRemoving:Connect(function(player)
    last[player] = nil -- clean up
end)
```

This shows the principle. It is not the plugin's code.

### Remote Guard Pro (Studio plugin)

Remote Guard Pro installs this kind of starter for you, for RemoteEvents and RemoteFunctions:

- examples of rate limits, argument checks and refusal replies;
- Ping and ClaimReward samples;
- setup notes for a blank test place.

**Limits.** The installer adds scripts to your place, so Studio asks for your permission first. It is a starting utility for tycoon, simulator, shop or reward prototypes, not a complete solution, and it does not guarantee that your experience cannot be misused. It does not include real product IDs, hidden remote code, third-party assets, or any promise of revenue.

A video preview is on the store page. Price shown on the Creator Store: 9.99 USD.

**[See Remote Guard Pro on the Creator Store](https://create.roblox.com/store/asset/119401384282335)**. In Studio: Toolbox → Creator Store → Plugins, search *RemoteEvent security*.

---

Published by OrionBloox, 16 December 2026. OrionBloox is an independent creator and is not affiliated with or endorsed by Roblox Corporation. Roblox and Roblox Studio are trademarks of Roblox Corporation.

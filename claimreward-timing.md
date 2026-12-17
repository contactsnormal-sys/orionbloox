# Two clicks, one reward? Trace the next 2.6 seconds

For adult Roblox Studio creators (18+) · [OrionBloox guides](README.md)

A player taps **Claim**, double-clicks and then comes back a few seconds later. How many rewards should they get? If this is a one-time welcome gift, the answer is **one**. A one-second cooldown alone can still let two claims through.

## Predict the last row

Use one player, one known reward (`welcome`) and a clock that starts at zero. These are illustrative inputs for the [short server example](README.md#a-minimal-server-side-pattern). They are not timings measured inside the paid plugin.

| Time | Reward ID | What the sample checks do |
| --- | --- | --- |
| 0.0 s | welcome | Pass. The game still needs to check eligibility. |
| 0.2 s | welcome | Stop. Only 0.2 seconds have elapsed. |
| 1.5 s | missing | Stop. The ID is unknown. This attempt starts the timer again. |
| 2.0 s | welcome | Stop. Only 0.5 seconds since the unknown ID. |
| 2.6 s | welcome | Pass again. The timer cannot tell that a gift was already claimed. |

**Why the fourth row matters.** The sample updates the timestamp before checking the ID. A rejected ID can delay the next valid request. The rapid second click does not restart the timer.

## Try it locally, without installing anything

In a blank, unpublished Studio place, paste this self-contained Luau exercise into the Command Bar. It prints decisions using fictional times. It creates no objects, contacts no service and issues no rewards.

```lua
local lastAttempt = nil
local claimed = false
local function check(t, id)
    if lastAttempt and t - lastAttempt < 1 then return "wait" end
    lastAttempt = t
    if id ~= "welcome" then return "unknown" end
    if claimed then return "already claimed" end
    claimed = true
    return "eligible"
end

for _, row in ipairs({{0, "welcome"}, {0.2, "welcome"}, {1.5, "missing"},
                       {2, "welcome"}, {2.6, "welcome"}}) do
    print(row[1], check(row[1], row[2]))
end
```

Expect **eligible → wait → unknown → wait → already claimed**. The extra `claimed` flag changes the last decision. Try changing 2.0 to 2.5. At exactly one second the cooldown allows the check, so “already claimed” moves up one row.

The flag lasts for this exercise only. In a real experience the server needs per-player, per-reward eligibility and a reliable record across sessions. This exercise does not implement saving or simultaneous claims.

## When would the plugin help?

[Open Remote Guard Pro on the Roblox Creator Store](https://create.roblox.com/store/asset/119401384282335). Check **@OrionBloox**, then read the Ping and ClaimReward description. If you want example server checks for RemoteEvents and RemoteFunctions, the installer adds starter scripts with your permission. If you only need the timing exercise, keep the free example above. You still own the payout and save logic.

OrionBloox publishes this guide and sells the plugin. Independent of Roblox.

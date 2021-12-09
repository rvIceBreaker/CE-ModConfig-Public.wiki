## The `VerifyCaller` Node

Because the ModConfig interface is publicly available, its possible that arbitrary calls to the `Apply Mod ... Settings` events can be made.

`Verify Caller` checks that the `Calling Object` is not null and is a protected ModConfig object.

It is **NOT** recommended to apply any settings changes if the `Calling Object` is null or not verified with the `Verify Caller` node, but you _can_ change this behavior if you feel it is necessary.
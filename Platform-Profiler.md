WIP

The design of the PlatformProfiler struct is not final yet and keeps evolving until it gets to the final vision. It's a simple way to profile functions and the implementation can be platform specific (this part is still to improve).

In Unity it wraps BeginSample and EndSample making them less dangerous, although nowadays alternatives exist like 
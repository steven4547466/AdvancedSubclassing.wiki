As of 1.3.0, AdvancedSubclassing provides 2 events plugins can hook into (they work the same as exiled events).

ReceivingSubclass is fired before a player obtains a subclass and is cancelable via the IsAllowed boolean.

ReceivedSubclass is fired after a player obtains a subclass. After this is fired, it is safe to assume all functions of the class have been executed.
`Object` instances exist on the engine's side. These all have the potential to own a daemon:

    std::unique_ptr<LockableEntityThread> daemon;

This pointer is not guaranteed to own anything for an arbitrary object: only those that have daemons have a `LockableEntityThread`.

A `LockableEntityThread` is a superclass of `lock::Lockable<std::shared_ptr<EntityThread>>` that comes with several events, `event_run`, `event_restart`, `event_stop` and `event_kill`. `lock::Lockable`s are effectively just a `std::mutex` paired with an object of another type; in this case `EntityThread`.

So in other words, `Object` instances have the potential to own an `EntityThread`. The reason for the two pointer indirections is unimportant here, but is based around ownership differences.

An `EntityThread` has two lifetimes:

* The `EntityThread` object itself and

* The `std::thread` owned by the `EntityThread`.


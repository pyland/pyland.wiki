`Object` instances exist on the engine's side. These all have the potential to own a daemon:

    std::unique_ptr<LockableEntityThread> daemon;

This pointer is not guaranteed to own anything for an arbitrary object: only those that have daemons have a `LockableEntityThread`.

A `LockableEntityThread` is a superclass of `lock::Lockable<std::shared_ptr<EntityThread>>` that comes with several events, `event_run`, `event_restart`, `event_stop` and `event_kill`. `lock::Lockable`s are effectively just a `std::mutex` paired with an object of another type; in this case `EntityThread`.

So in other words, `Object` instances have the potential to own an `EntityThread`. The reason for the two pointer indirections is unimportant here, but is based around ownership differences.

An `EntityThread` has two lifetimes:

* The `EntityThread` object itself and

* The `std::thread` owned by the `EntityThread`.

The `std::thread` is where the asynchronous Python code gets run. A quick overview is something like:

    make_python_thread()
    lock_python_GIL_with_current_thread()

    loop:
        try:
            run(python_bootstrapper_code)
        catch:
            deal_with_errors()

The `run(python_bootstrapper_code)` calls Python's compilation and evaluation routine, so locking is freely dealt with inside the thread. Whilst this works, the code around it does not regularly release the GIL. This sometimes causes a deadlock.

The outer `EntityThread` object owns the `std::thread`, so it must clean up the thread on destruction. This is currently not implemented as a naïve implementation will have large (possible indefinite) destruction times. One quick-and-dirty hack could be to detach the thread, but this is technically undefined behaviour on closure and not at all safe with all the mutable state flying around.

When the code crashes on exit, that is why. This is an understood problem that just needs more time.

--

There exists one more thread, `kill_thread`. This is created with the interpreter. It has a lockable vector, `entitythreads`, which is used to keep track of everything it wants to kill. Currently it does not stop when they are dead.

This sleeps for a while and on resumption looks for a dirty flag on each `entitythread` to tell whether to kill (it kills on inactivity). This should require a two-pass situation in an ideal world because just-spawned `entitythreads` can be treated unfairly. Further, this needs to hook into the upcoming clock system.

---

The only other known lock in play is the one around `entitythreads`, the vector passed to `thread_killer`. This can cause a deadlock:

    kill_thread gets entitythreads lock
    GIL taken to make new entitythread
    entitythread adding gets entitythread lock (WAITS)
    kill_thread gets GIL to kill a thread (WAITS)

This `entitythreads.lock.lock()` **should never be called with the GIL**.
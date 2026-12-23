# MG273

Independent Unity developer focused on clean, high-performance, zero-allocation tools and architecture packages for Unity.

## Featured Packages

### ZeroBus — Zero-Allocation Signal & Query Bus for Unity
A high-performance, allocation-free Signal/Event and Query Bus built around strongly typed `struct` payloads (`in T`), generic static channel storage, O(1) array-indexed dispatch, and full Editor observability.

- **0 B GC allocation** on hot-path dispatch
- Safe re-entrant dispatch, priority ordering, predicates & exact-value matching
- Sticky / retained signals & thread-safe main-thread queue
- Synchronous Query Bus (`ISignalQuery<TResponse>`)
- Unity lifecycle bindings (`.BindTo` / `.BindToDisable`) & Unity 6 `Awaitable<T>` support
- ScriptableObject event channels & Animator `StateMachineBehaviour` triggers
- Full UI Toolkit Editor Suite (Signal Monitor, Leak Detector, Benchmark & Code Generator)

## Support & Contact
- Email: adrian_kohlert@posteo.de
- Publisher Profile: Unity Asset Store — **MG273**

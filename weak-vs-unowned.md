Both make references not participate in ARC; i.e., deallocation of object is independent of number of `weak` or `unowned` refs.

Key difference is `unowned` is expected to have value, whereas `weak` is automatically set to `nil` if instance is deallocated. Since `weak` can be `nil`, it is always **optional** (need unwrap before use).

Which to use depends on _ownership_. If obj A owns B, and B cannot exist without A, then it should be safe for B to have `unowned` ref to A. When in doubt, use `weak`.

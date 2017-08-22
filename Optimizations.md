This section is reserved to discuss planned and implemented optimizations, trade-offs
and metrics. For benchmarks, see the [page](Benchmarks.md). The implementations follow
as subsections below.

# The Finalizers approach

A deprecated algorithm. This version implements a variant of the clone families algorithm. It also optimizes
for the cases where garbage collection of parents/prototypes occur. In that cases, it propagates
the changes for the current state of the prototype being collected. If the clones are outdated
for some selector, they'll receive that current state from the prototype. Later, the current prototype's
prototype become the prototype of the current prototype's clones in the following way:

![Garbage Collection](images/garbage-collection.png)

This optimization avoids a bunch of unnecessary things, for example, many iterations gathering the
state of parents following the chains/links of cloning. Due the seamless and transparent semantics of
clone families, we can replace that links provided they're consistent. That consistency is achieved
with the propagation of the state from the prototype, whenever some clone's selector is not changed
since the creation/cloning time, it's updated to reflect the same selector on the prototype going to
be collected. This entire algorithm is tracked by the `__gc` metamethod, and so, requires _Lua >= 5.2_
(although it's possible to implement for the version 5.1, we just need to workaround with the unofficial
`newproxy` function, but it can break some third-party semantics relying on such objects being tables
rather than userdata).

That garbage collection is implemented to also avoid Out of Memory errors. In the naive implementation
of prototypes, cloning is an operation which cannot be used often cause, for example, clones hold
strong references for their prototype counterparts. With this library, clones don't hold such kind
of strong references, and therefore, __you can clone early and clone often__. Let's clone things all the
way down as it were an human body/organism! Let's really reflect the biological Alan Kay's definition
of Object-Oriented Programming! Make objects great again!

A simple PIC (Polymorphic Inline Cache) algorithm is also implemented. It is used to trade memory for
speed, although on the booting the application can suffer a significant delay while mounting such cache.
The major difference from common PICs here is that our PICs aren't caches per se, but mostly a kind of
immutable database. I mean, there are no issues regarding how much time things are stored, neither if they
could not reflect the current state of the parent object. It's all due the elimination of delegation, so
things become nicer and we have more profit than losses with that. F\*ck delegation and live better.
Concatenation (i.e, creation-time sharing) is really an improvement for OO, thank you Taivalsaari!


# The Scan & Split approach

Due the overhead/bottleneck introduced by using the GC finalizers approach (which will hit too much our
application if we are collecting a bunch of objects once), and also due the needed support for Lua v5.1,
I'm working in a new algorithm called _Split & Scan_. That algorithm tracks cloning, snapshots the current
state of the prototype's dictionary and creates two new dictionaries from such original dictionary, the
first is used as a new dictionary for the prototype being cloned while the second will be the dictionary/structure
of the clone object. The image below can help you to grok/grasp it:

![Split & Scan](images/split-n-scan.png)

That origin dictionary is only referenced by the scanners, the prototype and clone won't ever notice such origin/super
structure being a snapshot for the scanners. It means that once the scanners finish their works, they will collect
themselves and possibly that origin structure together.

That approach can be heavily further optimized in the following cases/scenarios:
* The prototype was cloned, but wasn't changed since then. Later, if a new cloning request arises, it scans the
  super structure being scanned as well by the prototype, but only if such prototype's scanning process is ongoing (a
  scanner which have finished its work collects itself and decreases the dictionary-snapshot reference counting).
  Otherwise, we could check if any of the previous clones are scanning the same prototype's state, and such, the
  cloning request will begin to scan the associated/respective prototype's dictionary snapshot being scanned by the
  clones. Note that this idea relies on the dictionary-snapshot being accessible, so it must have its lifetime
  subsumed on the related scanner's lifetime. That is, the origin snapshot is only reachable by the scanners being
  weak keys on a "cache"-table emulating such relations.

Such said cases will be only investigated once the Split & Scan algorithm becomes fairly stable.


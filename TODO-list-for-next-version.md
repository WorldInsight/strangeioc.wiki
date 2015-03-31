**1. Runtime bindings (allow bindings via JSON)**

FEATURE COMPLETE on branch json-binding (needs review)

NOW ON TIP

**2. Naming inversion (allow named injections to be specified in the Context rather than the client class)**

FEATURE COMPLETE on branch invert-names (needs review)

NOW ON TIP

**3. Fix PostConstruct bug**

WORK COMPLETE on branch fix-pc (COMPLETE -- used version from ListensTo feature)

NOW ON TIP

**4. ListensTo (Convenience method for binding Mediation methods to specific Signals)**

WORK COMPLETE on branch feature/listens-to (REVIEWED. Needs some testing due to changes to ReflectionBinder)

NOW ON TIP

**5. Update examples to Unity5 (remove deprecated references)**

Work complete on branch unity5 (needs review)

NOW ON TIP

**6. Promise (like Angular $q)**

TBD. Work is done on Will's private repo.

**8. Bindable (declare an object Bindable)**

TBD. Work is done on Will's private repo.

**7. Cleanup work on Signals, including RemoveAllListeners**

TBD. Work is done on Will's private repo.

**8. Review PR on reducing allocs.** (needs review)

**9. Create Contexts/Views capable of running in Unity Editor extensions**

WIP.

**10. Bug fix: Ensure only one Mediator of a Type**

Issue #142

**11. Resolutions of features**

- Support ListensTo for Editor Extensions
- Support SupplyTo in JSON Bindings

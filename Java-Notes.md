# Perils of bad design:

* Rigidity: Hard to change, results in cascading of changes.
* Fragility: Breaks easily and often.
* Immobility: Hard to reuse(due to coupling)
* Viscosity: Easy to do wrong things, hard to do right things.
* Needless Complexity: Complicated class design, overly generalized.
* Needless Repetition: Copy and paste away
* Opacity: Hard to understand.
----------------------------------------------------------------------
# Garbage Collection:
* Garbage Collection is a feature that saves quite a bit of work and reduces possibility of memory related errors
* Cleaning up memory is automatic but Cleaning up resources(Files, Database connections) is not automatic
* How to write Garbage Collection code for external resources??
* ARM (Automatic Resource Management)
* After Java 7 resource cleanup is done automatically.
* ARM is done when you initialize resource in try-with-resources block because of the interface AutoCloseable.

* Execute Around Method Pattern:
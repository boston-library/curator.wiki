# Versioning & Auditing

### Overview
Curator uses [PaperTrail](https://github.com/paper-trail-gem/paper_trail) and [PaperTrail-AssociationTracking](https://github.com/westonganger/paper_trail-association_tracking) to support tracking changes made to models and restoring a previous version if needed.

A `PaperTrail::Version` object stores information on the event that created a change to an object, who the change was made by, when the change was made, what properties were updated, and the transaction id associated with the change event. (See the PaperTrail and PT-AT docs for more information.)

### Models that are tracked/versioned

* `DigitalObject`
* `Metastreams::Administrative` (for `DigitalObject` and `Filestreams::Fileset` subclasses only)
* `Metastreams::Descriptive`
* `Metastreams::Workflow` (for `DigitalObject` and `Filestreams::Fileset` subclasses only)
* `Filestreams::Fileset::*` (all subclasses -- `Image`, `Text`, etc.)
* `ControlledTerms::Nomenclature` (all subclasses -- `ResourceType`, `Subject`, etc.)
* `ControlledTerms::Authority`
* `Mappings::CollectionMember`
* `Mappings::DescHostCollection`
* `Mappings::DescNameRole`
* `Mappings::DescTerm`
* `Mappings::HostCollection`

### Useful information and notes on intended usage
Some helpful things to remember:
* PaperTrail only stores previous versions of an object, not the current version.
* When an object is restored to a previous version, it's formerly-current state gets stored as a new version. So it is possible to "undo" a restore.
* Because Curator uses a lot of mappings to track relationships between objects (especially `Metastreams::Descriptive` and associated `ControlledTerms`), restoring a previous version should always be done at the most atomic level possible to prevent associated object versions from getting out-of-sync. (For example, to roll back descriptive metadata to a previous state, restore `Descriptive`, not `DigitalObject`.)

PaperTrail should NOT be used for:
* "Undo" or Ctrl-Z type operations. PaperTrail is primarily intended to be used as an auditing tool; restoring a previous version should preferably be done only as a last resort, and only by a superadmin.
* Deleting [non-mapping] objects or removing associations, such as:
  * Removing `FileSet` or `ExemplaryImage` objects from a `DigitalObject`
  * Removing `ActiveStorage::Attachment` objects from a `FileSet`

### Examples

Interact with previous versions:
```ruby
obj = Curator::DigitalObject.find(id)

# return all versions
obj.versions.count
obj.versions.all

# return recent versions
obj.versions.last
obj.versions.where(created_at: (Time.now - 1.week)..Time.now)
```
Restore a version
```ruby
# simple, does not affect any associated objects
obj = obj.versions.last.reify
obj.save!

# with associations
# pass args to #reify depending on what associations should also be restored or removed when object is rolled back
# WARNING: This doesn't seem to be working as of Nov. 2025. Need to revisit this!
desc = obj.descriptive
desc = desc.versions.last.reify(has_many: true, has_one: true, belongs_to: true, mark_for_destruction: true, unversioned_attributes: :ignore)
desc.save!
```

### Implementation Notes

**Events triggering new versions**
* We don't create versions on `create` events for most classes. This is because PaperTrail only stores previous versions, and the previous version of a newly-created object is `nil`.
* However, we DO create versions on `create` for `Curator::Mapping::*` classes, because this is necessary for being able to restore `Metastreams::Descriptive` to a previous state. (For example, we add new subjects, then want to roll back `Descriptive` to a state before those subjects and their associated mappings were created.)
* Updates to any `Metastreams::*` object will create a new version of the parent `DigitalObject` or `FileSet`.

**Limitations on restoring versions**
* `Metastreams::Descriptive` cannot be fully restored to a previous version by rolling back `DigitalObject` (via `reify(has_one: true)`), because nested associations are not rolled back -- so all `ControlledTerms`<->`Descriptive` associations are untouched.
* However, rolling back a `DigitalObject` (via `reify(has_one: true)`) will roll back changes to `Administrative` and `Workflow` objects.
* Restoring a previous version of a `DigitalObject` will not remove any `FileSet` objects or `ExemplaryImage` mappings that were not attached to the previous version of the `DigitalObject`.
* Restoring a previous version of a `FileSet::*` object will not remove any `ActiveStorage::Attachment` objects that were not attached to the previous version of the `FileSet`.

### Outstanding to-do
* More sophisticated tracking of the user responsible for changes (set by `Curator::ApplicationController#user_for_paper_trail`)
* We currently do not limit the number of versions tracked by PaperTrail. We'll need to monitor the size of the `versions` table in production to make sure it doesn't get out of hand.
<!-- planwerk-agent: captured from b42labs/tally#303 -->

# An instance records only its image id, and the image report describes each image as it is now

**Summary**: An instance size carries only `image_id`, and the image report reads each image's `name`, `os_distro` and `os_version` from the image's current projection row for any owner, which is an exception to the rule that a project token reads only its own resources.

The report exists for licence positions on guest operating systems. `image_id` is a size member of the instance, so a rebuild to another image opens a new interval, and the instance counts under both images. The description stays on the `image` resource that Tally already tracks. `GET /api/v1/projects/{id}/images` joins the two when it answers, and nothing is copied onto the instance.

## What follows

- The descriptions are not those of the report's window. A renamed image shows its new name on past usage.
- A deleted image keeps its projection row and last size, so it is still described. An image with no row, or without a member, is answered with null.
- The read of the image rows has no owner filter, so a project token gets the description of an image another project owns. [[project-token-reads-its-own-part-of-a-resource]] gates a project token's read of a resource on the project that owns it. This route is an exception to that rule. #303 accepted it for images such as a public one, because Glance already lets the caller see an image that nova reports for its own instance.

## Open question

The image of a server booted from a volume comes from the `volume_image_metadata` of its root volume in cinder, not from nova. The #303 review reported that a tenant may be able to write that metadata, which would let the report describe an image the tenant names. Cinder's policy was not checked, so the question is unresolved. The review comments on #303 hold the detail. A fix needs a visibility member in the size, booked by both the collector and the adapter, and a decision on which images a project token may have described. Weigh this before you add an image fact to the answer.

Related: [[a-size-no-notification-carries-comes-from-a-sync]], [[project-token-reads-its-own-part-of-a-resource]].

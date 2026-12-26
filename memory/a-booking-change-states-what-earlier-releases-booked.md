<!-- planwerk-agent: captured from b42labs/tally#162 -->

# A booking change states what earlier releases booked

**Summary**: When a change alters what the collector or the sync books for resources an earlier release already booked, say in `docs/reference/formats/notification-mapping.md` and in the pull request what that release booked, what corrects it and what stays, because no stored event is rewritten.

Events are append-only ([[events-are-the-source-of-truth]]), so an upgrade changes what is booked from then on and leaves history as it is. An operator who sees two months rated differently, or a burst of `sync.update` corrections, needs to know why.

The reference writes these as paragraphs about "A collector up to vX.Y.Z". The `resized` normalization, the octavia counts, the volume attach and detach, and the image members each have one.

Answer the questions that apply:

- What did the earlier release book?
- What happens while the collector and the Reporting API run different releases? Where both normalize through one table, the sync books a correction for each resource they disagree on.
- What does the first sync after the upgrade correct, and what stays without reconciliation?
- Does the correction open new intervals, which splits rated records?
- What does a pricing model keyed on the old value still match?

No test checks what these paragraphs claim. The docs tests judge the shape of hand-written text, its headings and its links, and [[reference-blocks-are-rendered-from-their-source]] covers the generated blocks. For a step the operator has to take before installing, see [[upgrade-requirements-are-met-before-the-install]].

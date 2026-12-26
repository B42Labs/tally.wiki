<!-- planwerk-agent: captured from b42labs/tally#294 -->

# Buckets are read from the gateway's Admin Ops API with `buckets=read` alone

**Summary**: Read buckets through the Ceph Object Gateway's Admin Ops API with the key pair of a gateway user that holds only `buckets=read`, never through the Swift API or with `metadata=read` or `users=read`, and never send the gateway the Keystone token.

## The credential

- **The Swift API was turned down.** It needs a role that can read and write the data of every tenant, and the first Swift request for a project can create that project's gateway user, which is a write.
- **`metadata=read` and `users=read` were turned down.** Both let whoever holds the keys read the secret keys of other gateway users ([the metadata operations](https://github.com/ceph/ceph/blob/e00766e80daaed3bf8722531dad198cf400a8b36/src/rgw/rgw_rest_metadata.h#L33-L43)).
- The endpoint and the key pair sit in `rgw_admin` of the cloud's `clouds.yaml` entry. The keys stay in the Secret that already holds the cloud's credential, so no manifest gains a mount, and an earlier release ignores the member after a rollback. See [[secure-yaml-is-read-only-beside-the-named-clouds-yaml]] and [[a-sync-is-made-read-only-at-the-credential-not-at-the-role]].

## The requests

One request names the buckets, and eight workers ask for one bucket each. Do not replace them with the request that answers all buckets with their stats. The gateway drops a bucket whose stats it cannot read from that answer and still answers 200 ([the loop](https://github.com/ceph/ceph/blob/e00766e80daaed3bf8722531dad198cf400a8b36/src/rgw/driver/rados/rgw_bucket.cc#L1896-L1918)).

A 200 with an empty body is an error, because the gateway sends the status before it reads the stats. A Ceph before 19.2.5, 20.2.2 or 21.1.0 also answers that way for a bucket without an index, and one such bucket fails the type `bucket` on every sync.

`sign` in `internal/reporting/reconciliation/adapters/rgw.go` is a hand-written AWS Signature Version 4, held to two examples AWS publishes, so that no SDK is added. It dates a request at the wall clock, even in a run that is told its instant ([[a-sync-is-told-its-instant-only-in-development]]). The client follows no redirect, because following one would send the signature to another address.

## Not verified against a gateway

#327 used no real Ceph Object Gateway. The answers come from Ceph's source at the commit linked above, the gateway in the adapter tests is a fake, and the simulator's gateway does not verify the signature. Until a real gateway confirms these answers, they are unverified.

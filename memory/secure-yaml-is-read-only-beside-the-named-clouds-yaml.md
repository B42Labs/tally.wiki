<!-- planwerk-agent: captured from b42labs/tally#273 -->

# secure.yaml is read only beside the named clouds.yaml

**Summary**: With `OS_CLIENT_CONFIG_FILE` set, read a cloud's entry only from that file and the `secure.yaml` beside it, which means passing the file to gophercloud through `clouds.WithLocations`, because the variable alone does not pair the two files.

Since v2.16.0, gophercloud looks for `clouds.yaml` and `secure.yaml` separately. The variable still names the one `clouds.yaml`, but gophercloud on its own then searches the working directory, the user's config directory and `/etc/openstack` for `secure.yaml`.

A `secure.yaml` in the working directory would be merged over the mounted Secret's entry, `auth_url` included. That entry decides which Keystone the adapter authenticates against and whose inventory is booked as billing corrections. The Secret's own `secure.yaml` would be found only if the Secret were mounted at `/etc/openstack`.

## For a change

- `cloudEntry` in `internal/reporting/reconciliation/adapters/openstack.go` is the only caller of `clouds.Parse`. It adds `WithLocations` when the variable is set. A second caller has to do the same.
- gophercloud drops the `rgw_admin` member, so `readRGWAdmin` in `rgw.go` reads the files itself: the named one and the `secure.yaml` beside it. It returns an error when the variable is unset.
- Without the variable, `cloudEntry` keeps gophercloud's search, in which a file in the working directory outranks the mounted one. A deployment therefore sets the variable, and `TestThePatchPointsTheReportingAPIAtTheFilesItMounts` fails if the reconciliation component leaves it out.
- `TestOpenStackIgnoresASecureYAMLInTheWorkingDirectory` and `TestOpenStackAuthenticatesWithAnApplicationCredentialFromSecureYAML` check the pairing, so run them on a gophercloud update.

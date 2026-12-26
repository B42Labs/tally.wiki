<!-- planwerk-agent: captured from b42labs/tally#170 -->

# Links to upstream source are pinned to a commit

**Summary**: Pin a link to another project's source file in docs and code comments to a full commit SHA, never to a branch such as `stable/2025.1`.

#170 first linked OpenStack source at `stable/2025.1`. The review moved every OpenStack link to the commit the branch then pointed to, and fetched each cited line range at that commit to confirm it showed the cited code.

The branch was due to move to Unmaintained around 2026-10-02. That move deletes `stable/<series>` in each repository in favor of `unmaintained/<series>` and a `<series>-eom` tag, so a link to the branch stops resolving. Line anchors on a moving branch can also come to point at other code, while a commit's line numbers stay put.

`npm run docs:build` fails on a dead internal page link and does not check external links, so a dead upstream link passes the build.

An `.rst` file needs `?plain=1` before `#L…`, because GitHub renders `.rst` files and line anchors work only in the plain view.

The rule covers other projects' source, not Tally's own files.

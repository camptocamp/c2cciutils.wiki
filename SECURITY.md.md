We use a `SECURITY.md` with some constraints, it should contain a table with the column:

- `Version` the name of the version, should match with the branch name.
- `Alternate Tag` an optional column that used when we publish a docker image to publish it on more than one tag, it is a tag on this column is also present in the `Version` it's to give an and of support date of the moving tag.
- `Supported Until` the end of support date, can also be:
  - `To be defined` used when we want to set the end of support related to another project, that's not released yet.
  - `Best effort` used when the support is ended, but we continue to apply the CVE, but the support can end from one day to the next.
  - `Uncupported` used when there is no more support, security scan on this version.

Some additional column can be added, and the order is not relevant.

This is needed because we use the information from this file in some tools like the publishing and the auditing.

From version `1.6.19` you can use `c2cciutils-security-md` to check your file.
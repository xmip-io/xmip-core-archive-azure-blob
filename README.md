# xmip-core-archive-azure-blob

Azure Blob Storage archive target: one item is one blob in a container, its
TOML metadata a second blob under `.meta`, each created only where none is
and never written over. A technology of
[xmip-core-archive](https://github.com/xmip-io/xmip-core-archive), whose
README holds the rule every store laid out by name follows
(`archive::named`); this crate is its `Named` over one container.

Each create is Put Blob with `If-None-Match: *` through the transport's
`Client::put_new`, so a blob already there is left as it was. The receipt
is `azure-blob://<container>/<blob>`, the transport's origin for the blob
(`azure_blob::origin`); a receipt naming another container is not this
archive's.

Each request is signed by the identity the archive is handed
(`AzureBlobArchive::presenting`): the account key, presented by Shared
Key's module,
[xmip-core-authenticate-azure-shared-key](https://github.com/xmip-io/xmip-core-authenticate-azure-shared-key),
handed in by the build, through the transport's `Client` (ADR-0068,
amendment 2026-12-04). Its tests sign and admit by stand-ins.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.

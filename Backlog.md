- BPAY images are OK/invoked properly when invoices are manually raised, [not for cron-raised invoices](https://github.com/lsthompson/BPAY-for-WHMCS/issues/1).
- Issue #1 likely ties into a larger need to re-structure how image generation is handled. 
Compatibility was previously expanded on, however invocation/sync of Clients-to-CRNs isn't guaranteed.
- Need to ensure that custom Invoice/Quote PDF files correctly have the BPAY image added in (custom TPL support).
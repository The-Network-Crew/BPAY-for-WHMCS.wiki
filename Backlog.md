- BPAY images are OK/invoked properly when invoices are manually raised, [not for cron-raised invoices](https://github.com/lsthompson/BPAY-for-WHMCS/issues/1).
- Issue #1 likely ties into a larger need to re-structure how image generation is handled. 
Compatibility was previously expanded on, however invocation/sync of Clients-to-CRNs isn't guaranteed.
- Need to ensure that custom Invoice/Quote PDF files correctly have the BPAY image added in (custom TPL support).

### Imports from bpay_mgr_hooks.php

// add_hook("ClientAdd",1,"InvoiceCreation");

// HOOKS to ADD

// Invoice creation - http://docs.whmcs.com/Hooks:InvoiceCreation

// Invoice gets made unpaid again from other status - http://docs.whmcs.com/Hooks:InvoiceUnpaid

// Admin view Invoice outside PDF - http://docs.whmcs.com/Hooks:ViewInvoiceDetailsPage

// Client creation - http://docs.whmcs.com/Hooks:ClientAdd

// Client Summary Admin Page - http://docs.whmcs.com/Hooks:AdminAreaClientSummaryPage

// Client home page (client CRM mode only) - http://docs.whmcs.com/Hooks:ClientAreaHomepage

// need to check if bpay prefs have this turned on or not (view invoice hook).
# Invoices

TokenFlux currently supports `invoice` documents and mainland China general invoices.

::: warning Website purchases cannot receive a mainland China tax invoice
Orders purchased directly on the website ([Top-up/Subscription Page](https://tokenflux.dev/purchase)) **cannot be issued a mainland China general invoice**. They only generate a Stripe `Invoice` automatically (click `Billing` in [My Orders](https://tokenflux.dev/orders) to view it).

If you need a mainland China general invoice, **do not purchase or pay directly on the website**; contact `hsn` first.
:::

## Supported Types

- **Invoice**: Automatically generated when you pay through Stripe. Open [My Orders](https://tokenflux.dev/orders) and click `Billing` on the relevant order to view it (available for Stripe orders only).

  <div style="text-align: center;">
    <img src="/images/invoice/orders-billing.png" alt="Billing button on the right side of a Stripe order in the My Orders page" />
  </div>

- **Mainland China general invoice**: Contact `hsn` for manual processing. A `6%` service fee applies (cannot be issued for orders purchased on the website).

## Invoice Entity

The invoice title provided by this site is: `深圳市萌凛科技有限责任公司`.

## Application Process

If you need a mainland China general invoice, **do not purchase or pay on the website before the invoice is issued**. Contact `hsn` first and provide the invoice title, tax ID, and other required details. Once the invoice is issued, follow their payment instructions.

## Related Content

- [Billing](/en/docs/tokenflux/billing)
- [Top-up/Subscription Page](https://tokenflux.dev/purchase)

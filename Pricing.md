# Pricing

## Assumed monthly SRE Agent base charge

**$292 per agent per month** at Microsoft's published USD list price ($0.40 per agent-hour × 730 hours). This is the fixed **always-on** charge, paid once per provisioned agent, not once per monitor. Variable **active-flow** charges for running the monitor are billed separately and are not estimated here. If you already have an agent, don't add its base charge again.

Source: [Azure SRE Agent pricing](https://azure.microsoft.com/en-us/pricing/details/sre-agent/), checked December 9, 2026.

## Fabric capacity throttling monitor

These pilot measurements cover only the Fabric compute used to collect **Capacity Overview** and **Capacity Operation** events with Eventstreams and write them to a shared Eventhouse. They do not include SRE Agent queries or active-flow usage, or any separately billed storage or networking.

| What you monitor | Average Fabric CUs | Approx. reserved compute equivalent (USD/month) | Share of an F64 |
| --- | ---: | ---: | ---: |
| One capacity | 3.30 | **$258** | 5.16% |
| Two capacities, total | 5.34 | **$417** | 8.34% |
| Second capacity only (increase over one) | 2.04 | **~$160** | 3.19% |

**Pricing basis:** West US 3, one-year Fabric capacity reservation, using [Azure Retail Prices API](https://prices.azure.com/api/retail/prices) USD list prices checked December 9, 2026. The monthly equivalent is measured average CUs × the reservation term price per CU ÷ 12, assuming that average load is sustained. The F64 percentages are a comparison against 64 CUs, not a recommendation to buy an F64.

**What changes your bill:** On an existing capacity with enough headroom, these CUs consume part of the capacity you're already paying for; the table is not a separate Fabric invoice or the price of a dedicated SKU. If you need more capacity, price the actual SKU change for your region and billing plan. Reusing compatible logs avoids deploying a duplicate collection pipeline. Measure your own usage before sizing: the second-capacity result is a pilot observation, not a per-capacity rate to extrapolate.

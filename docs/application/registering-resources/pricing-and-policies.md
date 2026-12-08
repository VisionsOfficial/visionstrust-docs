# Pricing and policies


The pricing of an offer is managed through packages. You can define from one to three packages, which let orchestrators choose the formula that suits them. Each package can have its own price, its own resources and its own usage policies.

Click the **Add a package** button to add a package. The packages are shown to the orchestrators in the order you set.

<p><img src="../../images/offer_package.png" alt="A package" width="80%"></p>

A package shows a "PRICE FIXED" or "PRICE NEGOTIABLE" tag. Orchestrators see this tag in the catalogue and in their basket, so they know whether they can negotiate the price.

Each package has a name that you can edit, and three buttons next to it:

- **Recommended** (star icon): mark the package as recommended. It then shows the "RECOMMENDED" badge to orchestrators
- **Duplicate package** (copy icon): create a copy of the package
- **Remove package** (bin icon): remove the package

For each package, you can edit:

| Field | Mandatory | What it is |
| --- | --- | --- |
| Subscription pricing | yes | The price of the package |
| Billing period | yes | How often the price is paid: one shot, daily, weekly, monthly, every 3 months, every 6 months or annually |
| Setup fee | no | A one-time fee to start using the package, if any |
| Cost per API call | no | The price of each call to your service, if any |
| Currency | yes | The currency of the price |
| Pricing description | no | Free text for any additional pricing information that users should know |
| Price is negotiable | no | When it is switched on, the orchestrators can propose their own price during the negotiation. Otherwise, the price is fixed |
| Resources included | yes | The resources of the offer that the package includes. Click **Reset to offer values** to include all of them again |
| Usage policies | yes | The policies that apply to the package: "Time period" and "Count". By default, a package uses the policies of the offer |

The usage policies are described in [Create an offer](./creating-an-offer.md#usage-policies), including the **Auto-accept** toggle.


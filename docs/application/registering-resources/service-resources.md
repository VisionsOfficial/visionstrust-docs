# Service resources

!!! tip "Glossary"

    _Check the definition for a Resource in the [glossary](../../glossary.md)_

A service resource is the metadata referencing a single service, API, data processing service that a provider can own and propose as a service to the catalogue.

Resources are the elements that are used in order to compose an offer, which can be then presented in the catalogue.

!!! info

    A Service Resource alone will never show up in the catalogue. Only the provider of the resource will be able to visualize it unless it is bundled up into an Offer.

## Creating a Service Resource

There are 2 ways to start creating a resource, either from the "My Offers" page in the *Services* tab or on the fly when creating an offering. The creation flow remains the same in both cases.

In our example, we will be showing the flow when you come from an offering creation and want to create a resource on the fly.

### General Information

The **General Information** tab defines the base information of your resource. The following is a recap of what should be defined.

<p><img src="../../images/create_service_resource.png" alt="Data resource creation" width="85%"></p>

| Property | Mandatory | Description |
| --- | --- | --- |
| Resource name | yes | The name of your resource, which will be displayed when bundled in an offer |
| Resource type | yes | A category for your resource which helps in categorization purposes |
| Resource description | yes | A description for your resource which helps users of your offer in which this resource is present to understand the contents of your resource |
|Location | yes | Where the service is located geographically |
<!-- Hidden until confidentiality is enabled in production: | Confidentiality level | no | The confidentiality level of your resource, from C0 to C4. It defines the data exchange flows allowed for this resource (see [Confidentiality](../../settings/confidentiality.md)) | -->

### Personal Data

If your service processes personal data, you must fill in the **Personal Data** tab before you can save the resource. The tab has the following sections:

1. **Processing**: the **Data user role** (**Data controller**, **Data processor** or **Joint data controller**), the **Legal basis**, the **Processing purposes**, the **Planned processing activities** and the **Usage restrictions**.
2. **Processed data**: the **Data categories**, the **Data subject categories** and the **Data volume range**.
3. **Data Protection Officer (DPO) contact**: the **DPO name**, the **DPO email** and the **DPO phone**.
4. **Transfer outside the EEA**: tick the box if the data leaves the EEA, then fill in the **Destination countries** and the **Activities involving the transfer**.
5. **Commitments and delays**: the **Subsequent sub-processing notice period**, the **Data subject rights assistance delay** and the **Audit notice period** (in days), the **Security breach assistance delay** (**Within a reasonable delay** or **72 hours**), and the reuse authorisation checkbox.
6. **Security**: the **Security certification standard**, if your organisation has one.

### Configuration

The last section of your resource configuration concerns technical configurations for linkage with the [Dataspace Connectors](https://github.com/Prometheus-X-association/dataspace-connector) and for accessing the resources during data exchanges.

If the resource processes personal data, the **URL** must contain a parameter between curly brackets that identifies the user, for example `{userId}`.

> If you are a developer, this is defined more extensively in the [Developer documentation](../../guide/setting-up-a-connector.md)

And that's it, once you're done filling it the mandatory & optional information you can add, save the resource and it will be created.

## Finding your resources

Your resources are directly available in the "My Offers" page, in their respective tabs for *Data* and *Services*.

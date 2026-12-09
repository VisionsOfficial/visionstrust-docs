# Confidentiality

Some resources contain confidential data, for example health data. {{ app_name }} lets you give each resource a confidentiality level, and choose which data exchange flows can be used for each level. An exchange that does not follow these rules is blocked.

For example, you can give your health data resource the level **C4 - Top secret**, and allow only one flow for C4: this data can then only be exchanged with this flow.

## The confidentiality levels

| Level | Meaning |
| --- | --- |
| C0 | No restrictions |
| C1 | Internal use only |
| C2 | Restricted sharing |
| C3 | Highly confidential/secret |
| C4 | Top secret |

## Who defines the rules

- **The data space**: the administrator of the data space defines default rules for all the organisations of the data space.
- **Your organisation**: on the "Confidentiality" page of your settings, you can define your own rules. They replace the rules of the data space for your organisation. If you do not define any, the rules of the data space apply.

## Configure the allowed flows

<p><img src="../images/settings-confidentiality.png" alt="The Confidentiality page" width="85%"></p>

1. Open your settings, then **Confidentiality**.
2. For each level, click **All** to allow every flow, or click only the flows you allow, for example **REST** or **POSTGRESQL**.
3. Click **Save**. To cancel your changes, click **Revert changes**.

## Set the confidentiality level of a resource

In the **General Information** tab of a resource, select its **Confidentiality level**: **None**, or a level from **C0** to **C4**. See [Data resources](../application/registering-resources/data-resources.md) and [Service resources](../application/registering-resources/service-resources.md).

## What happens during an exchange

Before an exchange, {{ app_name }} checks the confidentiality level of the resource and the rules of the organisation that owns it. The exchange is blocked, and the message "Protocol not supported" is displayed, when:

- the flow of the resource is not allowed for its confidentiality level;
- the flow is not supported by the connectors of the participants (see [Supported data exchange flows](./connector-endpoints.md#supported-data-exchange-flows)).

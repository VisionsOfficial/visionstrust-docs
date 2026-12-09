# Confidentiality

The "Confidentiality" page of your settings lets you choose, for each confidentiality level, the data exchange flows allowed for your resources of this level.

<p><img src="../images/settings-confidentiality.png" alt="The Confidentiality page" width="85%"></p>

| Level | Meaning |
| --- | --- |
| C0 | No restrictions |
| C1 | Internal use only |
| C2 | Restricted sharing |
| C3 | Highly confidential/secret |
| C4 | Top secret |

## Configure the allowed flows

1. Open your settings, then **Confidentiality**.
2. For each level, click **All**, or click the flows you allow, for example **REST** or **POSTGRESQL**.
3. Click **Save**. To cancel your changes, click **Revert changes**.

## Set the confidentiality level of a resource

In the **General Information** tab of a resource, select its **Confidentiality level**: **None**, or a level from **C0** to **C4**. See [Data resources](../application/registering-resources/data-resources.md) and [Service resources](../application/registering-resources/service-resources.md).

When the flow of a resource is not allowed for its level, or is not supported by the connectors, the exchange is blocked and the message "Protocol not supported" is displayed.

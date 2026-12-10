# Visibility

{{ app_name }} lets you control who can see your organisation, as well as the offers, resources and projects you publish. Your visibility is either **public**, the default setting, which lets anyone find you in the catalogue and interact with you, or **private**, which hides you and all your assets from the other participants, except the organisations you give access to.

!!! info

    The visibility setting affects all of your assets globally, there is no granularity in what you decide to specifically give access to. You can either hide everything or display everything.

## Setting your visibility

<p><img src="../images/visibility-public.png" alt="The Visibility page" width="85%"></p>

1. Open your settings, then **Visibility**.
2. In "Your organisation visibility", select **Public** or **Private**.
3. Click **Save visibility**.

Your visibility is public by default when you create your account. If you choose private, your organisation, offers, resources and projects are hidden from the other participants in the catalogue, which prevents them from interacting with you.

## Giving access to specific organisations

<p><img src="../images/visibility-private.png" alt="The Visibility page in private mode" width="85%"></p>

When your visibility is private, you can still give some organisations access to your information, with the visibility sharing URL:

1. In "Visibility sharing URL", click **Copy link**.
2. Send the link to the organisations you choose.

Once an organisation opens the link, it can see your profile, offers, projects and resources, and you receive a notification.

### Revoking an access

<p><img src="../images/visibility-revoke.png" alt="Revoking the access of an organisation" width="85%"></p>

The organisations that have access are listed in "The participants who can see your organisation". To remove the access of an organisation:

1. Click **Revoke** next to the organisation.
2. In the "Needs attention" window, click **Confirm**.

The organisation no longer has access to your profile, offers, projects and resources. If the [revoke conditions](#revoke-conditions) are not met, the access is not removed and a message explains why: "The participant cannot be revoked, as he is included in a project with you." or "The participant cannot be revoked, as he is included in a negotiation with you."

### Regenerating the link

Click **Regenerate** to create a new visibility sharing URL. The previous links no longer work. This is useful if the link was shared with more organisations than you expected.

## Granting access to project invitations

_This feature is only available to project orchestrators_

Another easier way to grant visibility access to other participants is through [invitations to projects](../application/negotiation/invitations.md). When you invite a participant to a project you lead, it acts as if you had sent your [visibility sharing URL](#giving-access-to-specific-organisations) and the other participant had redeemed it automatically.

This enables more fluid UX flows in which you do not need to invite a participant through an invitation link prior to inviting him to your project.

!!! warn

    This is only possible if the other participant is set to a `public` visibility, as you would not be able to find him in the catalogue otherwise.

## Access conditions

Setting your visibility to private comes with a couple caveats that you should be aware of to fully understand the extent of what this setting means.

Below is what it means for other participants once you become `private`.

| Action | Possibility | 
| -------- | -------- |
| Discover your organization in the catalogue | ❌ |
| Discover your data offerings in the catalogue | ❌ |
| Discover your service offerings in the catalogue | ❌ |
| Discover your infrastructure offerings in the catalogue | ❌ |
| Discover your projects in the catalogue | ❌ |
| Request to join a project you lead | ❌ |
| Invite you to join a project they lead | ❌ |
| Generate a data exchange contract with you | ❌ |
| Realise a data exchange with you | ❌ |

!!! info

    As you can see, setting your visibility to private means **cutting off everyone else** from the catalogue, preventing them to any form of interaction with you. Evidently, the participants you directly invite will still have access to all of these actions.

## Revoke Conditions

While revoking access is possible, it is limited to a certain set of restrictions to avoid breaking the lifecycle of other workflows in the platform.

Below is a list of conditions that need to be met in order to enable a revocation of visibility.

| Condition | Why |
| -------- | -------- |
| The other participant **MUST NOT** be in a project you are in | If you and another participant are in a same project, you already have a working contract with this party and access to organisation info and provided offers is controlled through the project |
| You and the other participant **MUST NOT** be in an ongoing contract negotiation | Hiding the visibility before a negotiation is over would break the negotiation flow and prevent viewing information located inside the negotiation |
| You **MUST NOT** have a working contract with the other participant | If there is a contract between you and the other participant, the information is already set in the contract and it would not make sense to hide it away from them |

## Workflows

### Invitations / Visibility Access Grants

<details>
    <summary>Using invitation links</summary>
```mermaid
flowchart TD
    A[Private Participant]-->|Generate Invitation Link|V[{{ app_name }}]
    V-->|Link|A1[Private Participant]
    A1-->|Send invitation Link|B[Other Participant]
    B-->|Redeem invitation Link|V

```
</details>

<details>
    <summary>Inviting through a project invitation</summary>
```mermaid
flowchart TD
    A["Participant A (private)"]-->|Invite to a project|B["Participant B (public)"]
    B-->END["Participant B now has visibility access to participant A projects, offers and organisation info"]
```
</details>

### Revocation Condition Checks

<details>
    <summary>Attempt to revoke while participants are in a same project</summary>

```mermaid
graph 
    subgraph Project
    A["Participant A<br>(Project Orchestrator)"]
    B["Participant B<br>(Project Member)"]
    end

    A-->|Tries to revoke access<br>for participant B|VT[{{ app_name }}]
    VT-->END["❌ Prevented: Both participants are in a same project"]
```
</details>

<details>
    <summary>Attempt to revoke access while in a negotiation</summary>

```mermaid
graph
    subgraph Project Negotiation
    A["Participant A<br>(Project Orchestrator)"]
    B["Participant B<br>(Invited Participant)"]
    end

    A-->|Tries to revoke access<br>for participant B|VT[{{ app_name }}]
    VT-->END["❌ Prevented: Participants are in an ongoing negotiation process"]
```
</details>
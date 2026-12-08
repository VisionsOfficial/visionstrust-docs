# Manage an offer

After you create an offer, its own page lets you complete it, publish it and follow how it performs. To open it, click "My Offers" in the sidebar navigation menu, then click your offer.

<p><img src="../../images/offer_settings.png" alt="The page of an offer" width="80%"></p>

## Offer status and actions

At the top of the page, you find the status of the offer (Draft or Published) and its completion percentage. The buttons next to it let you:

- **Archive** (box icon): archive the offer, see [Copy, archive and restore an offer](#copy-archive-and-restore-an-offer)
- **Copy offer id** (fingerprint icon): copy the identifier of the offer
- **Share link** (share icon): share the offer with a link
- **Copy offer**: create a copy of the offer as a draft, see [Copy, archive and restore an offer](#copy-archive-and-restore-an-offer)
- **Publish**: publish the offer. Once the offer is published, this button becomes **Unpublish**.

## Completing your offer

The menu on the left lists the sections of the page. The "Overview" gives a recap of every section, with an **Edit** button to open each one. In each section, **Save changes** saves your modifications and **Reset all** cancels them.

To publish an offer, these sections must be complete. Click a section to see its details below:

- ["Offer information"](#offer-information)
- ["Offer content"](./offer-content.md)
- ["Pricing and policies"](./pricing-and-policies.md)
- ["Service levels"](./terms-and-conditions.md#service-levels-sla)
- ["Commitments & Penalties"](./terms-and-conditions.md#commitments-penalties)
- ["Termination"](./terms-and-conditions.md#termination)

A warning triangle in the menu marks a section that is still incomplete.

The "Pricing and policies" section and the three sections of "Terms & Conditions" each have an **Adopt dataspace template** button, which fills it from the Dataspace template or from your offer template (see [Offer template](./offer-template.md)).

!!! info "Offers created before November 26, 2026"

    The new fields did not exist when these offers were created. Their values have been filled in with the dataspace default values, and you can modify them at any time. A banner "Terms completed with the data space defaults" on the page of the offer reminds you to review them. You received a notification and an email about this change.

## Publishing the offer

Once the mandatory information of your offer is complete, you can publish it. The publication status defines how your offer appears in the catalogue and whether it is recommended to other participants.

**A draft offer:**

- Is not available in the catalogue
- Is not recommended to other participants

**A published offer:**

- Is available in the catalogue
- Can be searched in the catalogue
- Is recommended to projects that search the category of offers matching yours

Click the **Publish** button to publish your offer. Once published, click the **Unpublish** button to take it back to draft, or the **Archive** button to archive it.

## Offer information

The information entered in the first step of the creation. You can modify all of it here, except the type of the offer, which is chosen when you create it.

| Field | Mandatory | What it is |
| --- | --- | --- |
| Offer name | yes | The name of your offer |
| Offer caption | yes | A short caption (90 characters maximum) describing your offer, so that it is quickly understood when displayed in the catalogue |
| Detailed offer description | yes | A longer description (50 000 characters maximum), with rich text support, to fully define your offer |
| Category | yes | The categories your offer fits into. This is essential for matching it with projects and providing recommendations |
| Country or region | yes | The location in which your offer operates or is stored |
| Offer picture | no | If set, it is displayed in the catalogue. Otherwise, your organization logo is displayed (PNG, JPEG or SVG, 5 MB maximum, recommended size 280x120) |

## Matching projects

This page lists the projects of the catalogue that match your offer, based on its category. If there is none, the message "We don't have any recommendations to propose to you." is displayed.

## Copy, archive and restore an offer

### Copy an offer

Click the **Copy offer** button to create a draft copy of your offer. A window opens:

<p><img src="../../images/offer-copy.png" alt="The Copy offer window" width="60%"></p>

1. Change the name of the copy if you want. By default, it is "Copy of" followed by the name of the offer.
2. Choose what to copy: **Copy the resources** duplicates the data and service resources and names them "Copy of ...", so that the copy can be edited without affecting the original offer. **Offer without resources** keeps the information of the offer without any resource: you can add some afterwards.
3. Click the **Create copy** button. The message "Offer copied" appears, and the page of the copy opens.

### Archive an offer

Click the **Archive** button, then **Confirm** to archive the offer. Its status becomes "Archived" and the **Publish** button is replaced by **Unarchive**.

An offer can only be archived if it is not part of a project. If it is, the **Archive** button is not displayed: the offer must first leave the project (see [Exit requests](../projects/exit-requests.md)).

### Find and restore an archived offer

<p><img src="../../images/archived-offers.png" alt="The Archived tab of My Offers" width="80%"></p>

Archived offers are listed in the "Archived" tab of "My Offers". Each card shows the status "Archived" and a **See offer** button. On the page of the offer, click **Unarchive** to restore it: the offer comes back as a draft, and you can publish it again.

## Indicators

### Business indicators

The business indicators give you the key business metrics of your offer: the total of projects using it, the total revenue generated, the total of access requests (you can choose the period, "All time" by default), and the status of its contracts (signed and pending validation).

### Technical indicators

The technical indicators give you the key technical metrics of your offer: the exchanges (successful, total and success rate for each offer) and a table of the errors, with their date, status, offer, ecosystem, participant, error and location.


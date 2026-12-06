---
layout: page
title: "Artifact One — Travlr Getaways"
permalink: /artifact-one/
---

## Software Design and Engineering
I separated the editor and publisher roles. Editors can create and revise trips, and publishers can approve drafts for public display. The API verifies the user’s current role and sets a new or edited trip to draft. The public catalog and trip lookup both filter for published records. TravlrAdmin displays the trip’s state and gives publishers a Publish action for drafts. Keeping those rules in the API lets the customer site and the administrative interface use the same publication state.

I chose to keep the three original catalog listings public because customers could already see them in the CS 465 version. The updated seed script adds missing originals as published and assigns a status to original records that have none. On a repeat run, it preserves explicit statuses, existing trip details, and unrelated drafts.

## Verification

I tested the workflow in Safari with separate editor and publisher accounts. I saved a test trip as a draft, published it, and confirmed it appeared on the customer site. I then revised it as an editor and verified that it returned to draft and disappeared publicly. Republishing restored the listing with the updated description. I also ran 17 isolated API checks covering role restrictions, expired authentication, invalid trip data, and publication transitions. These checks used an in-memory database substitute alongside the live browser walkthrough.

An early Save test exposed a usability problem. Clicking Save with required fields missing left the user on the same page with no explanation. I added messages beside missing fields and made API errors visible after the response arrived. The Angular suite passed eight tests, including checks for missing fields and an error returned by the API. Testing the seed script separately also showed why I needed an explicit migration decision for the existing catalog.


[Download the Travlr artifact package](/CS499_Milestone_Two_Travlr_Artifact.zip)

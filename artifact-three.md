---
layout: page
title: "Artifact Three — Grazioso Salvare Dashboard"
permalink: /artifact-three/
---

**Databases**

- [Download the original and enhanced source code, setup guide, and benchmark results]({{ "/CS499_Artifact_Three_Public.zip" | relative_url }})
- [Download the milestone narrative (Word)]({{ "/CS499_Milestone_Four_Database_Narrative_Complete.docx" | relative_url }})

## Artifact and selection

I built the Grazioso Salvare dashboard in April 2026 for CS 340. The Python and Dash application uses Austin Animal Center outcomes stored in MongoDB. Users can filter for three categories of rescue work, view a breed chart, and select a record to see its location on a map. I chose this project because it shows how query design and data quality affect the decisions people make from a dashboard.

## Database enhancement

The enhanced dashboard uses one validated eligibility filter for the results table and summary metrics. MongoDB aggregates the count, breed distribution, and age statistics and returns up to 25 records per page in a stable order. The dashboard separately reports dogs that match breed and sex criteria but have an age that cannot be used to assess eligibility. In the full sample of 10,000 records, one age was unusable.

The enhanced application accepts connection settings from the environment or prompts for credentials. I verified with authorization enabled that a read-only dashboard account could retrieve results and that MongoDB denied an insert.

## Index evaluation

I ran the same aggregation seven times per rescue category before and after creating the compound index `animal_type_sex_age`. It indexes `animal_type`, `sex_upon_outcome`, and `age_upon_outcome_in_weeks`, in that order. The first two fields support equality filters and the last supports the age range.

| Rescue category | Matching records | Documents examined before | Documents examined after | Reduction |
| --- | ---: | ---: | ---: | ---: |
| Water Rescue | 25 | 10,000 | 200 | 98.00% |
| Mountain or Wilderness Rescue | 19 | 10,000 | 272 | 97.28% |
| Disaster or Individual Tracking | 32 | 10,000 | 389 | 96.11% |

Match counts stayed the same across the before-and-after runs. The index used 188 KiB on this dataset and adds work when MongoDB writes indexed fields. The query cursor's median reported time moved from 2 ms to 0 ms for all three categories. MongoDB reports that measurement in whole milliseconds. Documents examined provides the clearer comparison for these short queries, and the cursor timing excludes browser response time.

## Verification and reflection

Moving the original project out of Codio taught me to document the environment and database setup so someone else could run it. Separating unusable ages from the eligibility results made the rules easier to explain to a reviewer. I checked the counts and age statistics against an independent calculation, tested boundary and missing ages, and verified that changing the rescue category resets pagination.

The instructor's feedback asked for clearer index evidence and timing interpretation. The index definition and documented cursor timing above make the comparison easier to interpret. To run the dashboard locally, open `enhanced/README.md` in the ZIP. The package includes the saved benchmark summary and a validation script that exports representative MongoDB execution plans when run.

This artifact supports Outcomes 2 through 5 through communication of results, evaluation of a design trade-off, implementation of an industry-relevant database workflow, and validation and least-privilege access.

I used ChatGPT through Codex to assist with implementation, verification, and writing. The published benchmark figures come from the recorded MongoDB measurements.

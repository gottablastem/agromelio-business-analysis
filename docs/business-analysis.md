# Business analysis notes

A retrospective review of Agromelio based on its public [software repositories](../README.md#source-repositories). The requirements below are examples prepared for the portfolio, not the original project specifications.

## Use case: preparing field work

Before scheduling work on a field, an agronomist needs to locate it, review the field record and check the weather. If those details are kept in separate tools, staff have to match the information manually.

Agromelio brings these functions together. For a farmer, the main benefit would be faster access to field information. For a larger agricultural enterprise, the same approach could help staff keep track of several fields.

```mermaid
flowchart TD
    A[Select a field] --> B[Review field record]
    B --> C[Check weather]
    C --> D{Enough information?}
    D -->|Yes| E[Plan field work]
    D -->|No| F[Check missing or outdated data]
```

## Requirements

The first priority is to ensure that the map, field record and weather information refer to the same field. An incomplete record should not be mistaken for a complete one.

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-01 | Locate a registered field. | Selecting a field displays its location on the map. |
| FR-02 | Retrieve the associated field record. | The record belongs to the selected field. If no record exists, this is indicated. |
| FR-03 | Display relevant weather data. | The location and observation time are visible. Missing or outdated data are identified. |
| FR-04 | Restrict access to protected functions. | Unauthenticated requests are rejected. |

These requirements relate to the public frontend, field, weather and authentication services. Implementation of the acceptance criteria has not been verified.

## Validation

A practical test would use two fictional fields with different records. Selecting either field should display the correct location and record. A separate scenario should cover missing field information and outdated weather observations.

To assess the business value, the same planning task could be performed using existing tools and Agromelio. Three measures would be sufficient for an initial comparison:

| Metric | Measurement |
| --- | --- |
| Task completion | Completed tasks / attempted tasks |
| Task duration | Median time per completed task |
| Record accuracy | Correct records retrieved / records checked |

A reduction in task duration would only be meaningful if completion and accuracy were maintained.

## Market considerations

For a competitive review, the relevant criteria are field mapping, weather coverage, ease of use, compatibility with existing tools and cost of adoption. The importance of each criterion depends on the type and size of the farm.

The next step would be to establish how often users perform the planning task and whether their current tools already meet their needs. Without that information, a commercial case would be premature.

No user tests or financial results are claimed in this review.

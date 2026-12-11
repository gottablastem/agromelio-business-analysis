# Business analysis brief

**Scope:** field monitoring and planning  
**Basis:** the public software repositories listed in the [project overview](../README.md).

The workflow, requirements and test scenarios in this brief were developed retrospectively for the portfolio. They are illustrative, not the original team's specifications or test results.

## 1. User needs

| User | Task | Business need |
| --- | --- | --- |
| Farm operator | Review field records before scheduling work | Find relevant information without switching between tools |
| Agronomist | Check field location and weather conditions | Assess the context in which work is planned |
| Agricultural enterprise manager | Coordinate activities across fields | Maintain a consistent overview of the fields under management |

## 2. Field-planning workflow

Consider an agronomist preparing for work on a registered field. The immediate task is to locate the field, review its record and check the available weather information. If the record is incomplete or weather data are outdated, that limitation needs to be visible before a decision is made.

```mermaid
flowchart TD
    A[Select field] --> B[Review field record]
    B --> C[Check weather data]
    C --> D{Information sufficient?}
    D -->|Yes| E[Proceed with planning]
    D -->|No| F[Obtain missing information]
    F --> B
```

This is a proposed user workflow, not a diagram of the deployed system. The application supports decision-making; agronomic decisions remain with the user.

## 3. Functional requirements

| ID | Requirement | Acceptance criteria | Related public component |
| --- | --- | --- | --- |
| FR-01 | Locate a registered field on the map. | Selecting an available field displays its location. If no location is available, the interface indicates this. | [Frontend](https://github.com/citec-spbu/agro-agromelio-frontend) |
| FR-02 | Retrieve the record for a selected field. | The displayed record corresponds to the selected field. A missing record is reported rather than replaced with another field's data. | [Field service](https://github.com/citec-spbu/agro-fields-service) |
| FR-03 | Display relevant weather information. | The location and observation time are visible. Missing or outdated observations are distinguishable from current data. | [Weather service](https://github.com/citec-spbu/agro-meteo-service) |
| FR-04 | Restrict access to protected functions. | Authorized users can access the functions available to them; unauthorized requests are rejected. | [Authentication](https://github.com/citec-spbu/agro-auth-service), [profiles](https://github.com/citec-spbu/agro-profiles-service) |

The component links establish technical context. They do not certify that the proposed acceptance criteria are implemented.

## 4. Test scenarios

The following cases use fictitious fields and sample weather records. All tests are proposed; none are reported as executed.

| Test | Requirement | Scenario | Expected result |
| --- | --- | --- | --- |
| TC-01 | FR-01, FR-02 | Select Field A from a dataset containing Field A and Field B. | The map and record both refer to Field A. |
| TC-02 | FR-02 | Select a field with no available record. | The absence of the record is clearly indicated. |
| TC-03 | FR-03 | Open a field with an outdated weather observation. | The observation time and outdated status are visible. |
| TC-04 | FR-04 | Request a protected function without authentication in a test environment. | Access is denied. |

## 5. Product validation

A useful first study would compare the same field-planning task using existing tools and the proposed platform. Participants would work with equivalent synthetic datasets and receive the same task instructions.

| Metric | Measurement |
| --- | --- |
| Task completion rate | Completed tasks / attempted tasks |
| Task duration | Median elapsed time per completed task |
| Record accuracy | Correctly identified records / records checked |
| Data completeness | Required data items present / required data items expected |
| Perceived usefulness | Short post-task rating and user feedback |

A baseline should be established before setting targets. Task duration is meaningful only if record accuracy and completion rates are maintained.

## 6. Market and commercial assessment

A competitive review should compare field mapping, weather coverage, usability, integration with existing workflows and total cost of adoption. The main question is whether bringing field and weather information together makes routine planning easier than the user's current approach.

Customer interviews could establish how frequently this task occurs, which tools are already used and what prevents adoption of an alternative. Evidence of recurring demand would be needed before assessing a commercial model.

No internal pricing, financial projections, customer records or measured business outcomes are included in this case study.

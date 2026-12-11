# Business analysis brief

**Scope:** agricultural field monitoring and planning  
**Basis:** the publicly available software repositories linked in the [project overview](../README.md). The user scenarios, requirements and validation measures below are a retrospective analysis prepared for this portfolio, not a reconstruction of internal project documents.

## 1. Users and business needs

| User | Typical task | Need |
| --- | --- | --- |
| Farm operator | Review field records before scheduling work | A single point of access to field information |
| Agronomist | Review field location and weather conditions | Relevant spatial and meteorological data |
| Agricultural enterprise manager | Coordinate work across multiple fields | A consolidated view of the fields under management |

## 2. Problem and product fit

A typical planning task may involve consulting field records, locating the relevant area on a map and checking the weather. If those steps require several separate tools, staff must spend additional time retrieving and reconciling information.

| Business need | Documented software component | Expected benefit to validate |
| --- | --- | --- |
| Locate agricultural fields | [Web interface and map](https://github.com/citec-spbu/agro-agromelio-frontend) | Less time locating field information |
| Review field records | [Field service](https://github.com/citec-spbu/agro-fields-service) | More consistent access to field data |
| Consider weather conditions | [Meteorological service](https://github.com/citec-spbu/agro-meteo-service) | Better-informed planning |
| Identify and manage users | [Authentication](https://github.com/citec-spbu/agro-auth-service) and [profiles](https://github.com/citec-spbu/agro-profiles-service) | Appropriate access to application functions |

The presence of these components does not establish that the expected benefits have been achieved.

## 3. Sample functional requirements

The following examples translate user needs into testable requirements. They are proposed requirements, not verified specifications of the original application.

| ID | User need | Proposed requirement | Acceptance criteria |
| --- | --- | --- | --- |
| FR-01 | Locate a field | Display a registered field on the map. | Selecting a field opens its corresponding location; an unavailable location is clearly indicated. |
| FR-02 | Review field information | Display the record associated with a selected field. | The displayed record corresponds to the selected field; an unavailable record produces a clear message. |
| FR-03 | Check weather | Display weather information relevant to a field. | The location and timestamp are shown; missing or outdated data are distinguishable from current observations. |
| FR-04 | Access an account | Require authentication for protected functions. | A valid account can access authorized functions; an unauthenticated request is rejected. |

A representative workflow for validation is selecting a field, reviewing its record, checking weather information and deciding whether further planning information is required. The application is treated as a decision-support tool, not a substitute for agronomic judgment.

## 4. Market assessment

A comparative review of precision agriculture software would examine field mapping, weather data, ease of use, interoperability and total cost of adoption.

The first question is whether combining these functions reduces friction in a real planning task. Feature counts alone would not demonstrate that the platform is preferable to existing tools.

A commercial assessment would also need evidence of recurring demand, willingness to pay and ongoing support costs. No pricing, revenue estimates or internal commercialization plans are included.

## 5. Product validation

A small usability study could compare a field-planning task performed with existing tools against the same task performed using the platform. Both groups would work with equivalent, non-sensitive sample data.

| Measure | Calculation or method |
| --- | --- |
| Task completion rate | Successfully completed tasks / attempted tasks |
| Task duration | Median time to complete the defined workflow |
| Data completeness | Fields with all required records / fields reviewed |
| Record accuracy | Correctly identified records / records checked |
| User-reported usefulness | Post-task rating and qualitative feedback |

Measurements should be taken against a defined baseline. Success thresholds should be agreed before testing; no baseline values or measured results are available for this portfolio analysis.

## 6. Risks and open questions

| Risk or question | Proposed validation |
| --- | --- |
| Missing or outdated weather information | Test unavailable and stale-data scenarios |
| Incomplete or inconsistent field records | Check required fields and sample record consistency |
| Different workflows across farm sizes | Interview representative users and compare task needs |
| Access to another user's field records | Test authorization boundaries using synthetic accounts |

## Scope note

The publicly available repositories establish the software context. The analysis above illustrates a requirements and product-validation approach; it does not disclose internal records or claim individual implementation work, customer results, completed testing or commercial performance.

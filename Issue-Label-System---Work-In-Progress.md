
## Team WADE from 305 Issue System - [Link To Source](https://github.com/KevinKelly25/LearnSQL/wiki/Issue-Label-Meaning---Draft)

| Attribute   | Value          | Definition                                                                                    |
|-------------|----------------|-----------------------------------------------------------------------------------------------|
| disposition | duplicate      | Defect report is duplicate                                                                    |
| disposition | question       | Defect report is a question                                                                   |
| disposition | Not an issue   | Report does not contain an issue                                                              |
| disposition | Cause unknown  | The cause of the issue is unknown                                                             |
| source      | requirements   | Issue exists in the requirements                                                              |
| source      | design         | Issue exists in the design                                                                    |
| source      | implementation | Issue exists in the code or other implementation                                              |
| source      | documentation  | Issue exists in the documentation                                                             |
| mode        | extra          | Something is present that should not be                                                       |
| mode        | missing        | Something is not present the should be                                                        |
| mode        | wrong          | Something is incorrect                                                                        |
| priority    | high           | Top priority for analysis and resolution                                                      |
| priority    | low            | In the queue for analysis and resolution                                                      |
| priority    | medium         | At the end of the queue for analysis and resolution                                           |
| severity    | blocking       | Testing is inhibited or suspended pending correction or identification of suitable workaround |
| severity    | major          | Essential operations are affected but can proceeded                                           |
| severity    | minor          | Nonessential operations are disrupted                                                         |
| status      | active         | Response is in progress                                                                       |
| status      | on hold        | Response is not currently in progress                                                         |
| status      | closed         | No further action is planned                                                                  |
| type        | enhancement    | An issue that is adding features rather then fixing bug                                                                                              |
| type        | epic           | An issue that is a Zenhub Epic                                                                                             |
| type        | bug            | An issue that is fixing problem within the repository                                                                                               |

***
## Team Alpha's issue label system
We used a 3-tier system which identified priority (how much do people want it), criticality (what does it break), and descriptive.
## Prioritization
| Name | Definition |
|------|------------|
| 1.high | Indicates a higher demand to resolve an issue or request.  |
| 2.med  | Indicates a routine demand to resolve an issue or request.  |
| 3.low  | Indicates a marginal or no demand to resolve an issue or request.  |

## Criticality
| Name | Definition |
|------|------------|
| critical | Is likely to cause complete inoperability of the product.  |
| major  | Is likely to cause partial inoperability of the product.   |
| minor  | Everything else. Product performs as intended, but may need improvements to presentation or usability. May be percieved to be superficial in nature. Also includes changes to improve developer maintainability such as refactoring code for readability or correcting documentation.  |


## Descriptive
| Name | Definition |
|------|------------|
| A.new | Report is unverified and must be investigated or diagnosed before being classified. All issues are labelled new until reviewed and classified. |
| B.wrong | Issue is determined to describe an unintended or incorrect action. |
| C.missing | Issue describes an aspect which is required by design, but without implementation. |
| D.enhancement | Issue describes additional or improved functionality beyond the scope of the current release, not related to an incorrect or otherwise faulty behavior. |
| E.documentation | Issue is related to updating or otherwise correcting documentation. |
| F.duplicate | Issue is addressed elsewhere. |
| G.requirements | Issue was introduced due to a misunderstanding of the requirements. |
| H.design | Issue was introduced during the design phase; i.e. an incorrect relationship between entities, an entity having an incorrect field, etc. |
| I.construction | Issue was introduced during the construction phase; i.e. a class not having the member functions specified in the design documents |
| J.testing | Issue was introduced during the testing phase; i.e. incorrect or incomplete testing measurements, failure to find seeded faults |
| K.maintenance | Issue effects maintenance efforts; i.e. confusing report submission, failure to collect data required to diagnose a defect, etc. |
| Y.non-reproducible | Issue cannot be reproduced. |
| Z.non-issue | Reported issue describes an aspect which performs as designed or intended |
***
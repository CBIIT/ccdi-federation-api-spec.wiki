## CCDI Data Federation Governance

### Background

The [CCDI Data Federation](https://ccdi.cancer.gov/data-federation-resource) enables
users to search data from across various resources as if they were
accessing a single database, rather than consolidating all data into a
single centralized repository.

The project is split into two technological components:

- The **CCDI Data Federation API Specification** ([link](https://cbiit.github.io/ccdi-federation-api/specification.html))
  defines the complete specification that distributed members
  (typically, organizations wishing to index their data within the
  federation) implement. The specifications and discussions are
  available on [GitHub](https://github.com/cbiit/ccdi-federation-api).

- The **CCDI Data Federation Resource** ([link](https://cbiit.github.io/ccdi-federation-api-aggregation/))
  is a service developed and operated by the NCI that pulls data from
  each federation member\'s source server and makes that data available
  via a single API call. The source code for this service is similarly
  available on [GitHub](https://github.com/cbiit/ccdi-federation-api-aggregation).

### Purpose

As the Data Federation transitions from a funded model to a
community-driven effort, this governance document outlines the roles and
responsibilities of participating members. It also establishes oversight
and stewardship mechanisms to ensure continued alignment with the API
specification, allowing the federation to scale while meeting the
evolving needs of NCI and the broader community. While participation
will be community-led, CCDI will retain oversight to lead the high-level
direction over use cases, API specification, goals, and broader project
priorities to ensure consistency, interoperability, and long-term
sustainability.

The goal is for participating members to independently develop, operate,
and maintain services, as \"source servers\", that implement a shared
API specification. The central Data Federation Resource keeps an
authoritative list of these source servers and provides a single
endpoint for querying this information distributed across the ecosystem.
Users can choose to search data using individual source servers or using
the Data Federation Resource according to their use case.

### Collaborative Infrastructure

The NCI values its contributors and is committed to fostering a
collaborative, transparent, and community-driven environment. As the
Federation continues to grow, consistent rallying points for discussion,
decision-making, and problem-solving will be essential to its long-term
success and evolution.

GitHub will serve as the Federation's primary platform for
collaboration. It will be used to manage specification updates, track
issues, review pull requests and facilitate group activities across
members.

As the Federation transitions into a community-led model, active
participation from a diverse group of stakeholders is critical. The
Steering Committee / Working Group will serve as the central body
guiding the evolution of the API specification. This group is expected
to meet regularly (e.g., monthly) and may delegate tasks to subgroups or
individuals to support the implementation of proposed changes.

### Governance Structure

- **Frederick National Laboratory** will serve as the
  [GitHub](https://github.com/CBIIT/ccdi-federation-api) Maintainer,
  providing technical oversight, merging approved changes, and ensuring
  continued alignment with NCI priorities while enabling broad community
  participation.

- **Federation Members** will act as contributors by developing and
  maintaining their own APIs in alignment with the shared specification.
  They will also participate in implementation and maintenance of the
  participating node specification, wiki and reference implementation.

- **New and prospective members** are encouraged to participate in
  GitHub discussions and contribute to the ongoing development and
  refinement of the Federation's infrastructure and tools.

###  Roles and Responsibilities 

| **Role**  | **Who**  |**Activities**  |
| :---         |:---  |:--- |
| Steering Committee - Working Group | CCDI Leadership;<br> Federation members |<ul><li>Propose and prioritize future API</li><li> Review and discuss proposed changes</li><li>Meet monthly (or as needed) to guide changes/enhancements</li><li>Engage in discussions via GitHub</li></ul>
| Maintainer  | Frederick National Lab  |<ul><li>Manage the Federation Resource API specification</li><li>Review changes to Participating node specification, wiki and reference implementation</li></ul>|
| Contributor  | Federation members  |<ul><li>Implement and maintain Participating node specification, wiki and reference implementation</li><li>Support codebase for their own nodes</li></ul>|
| GitHub User  | Anyone  |<ul><li>Post and participate in GitHub discussions </li><li>Comment on issues and suggest improvements</li></ul>|

### Expectations and Responsibilities Federation Members

By joining the CCDI Data Federation, each organization becomes a
"Member" and agrees to uphold the following expectations and principles:

- Represent the project and the community in a spirit of collaboration,
  openness, and mutual respect.

- Develop and maintain an API that conforms to the shared Federation
  specification and remains no more than one version behind to be
  included in the Federation Resource.

- Provide metadata as a Participating Node to support integration,
  discoverability, and ecosystem interoperability, without including any
  confidential data.

- Participate transparently in collaborative development efforts using
  the publicly accessible
  [GitHub](https://github.com/CBIIT/ccdi-federation-api/discussions)
  repository.

- Propose or discuss enhancements to the API via GitHub Discussions;
  open to all, including non-Federation members.

- Evaluate proposed contributions based on their technical merit and
  alignment with the project's scope, design principles, and long-term
  objectives.

### Data Security

Members will provide and maintain secure cloud or on-premises
environments capable of hosting the API and processing data using the
same reasonable and appropriate data security policies, processes and
controls that are used to operate a system that contains sensitive
biomedical data.

In the event a Member has actual knowledge of or reason to believe that
there has been any unauthorized release (hereinafter "Security Breach")
of sensitive information and/or human data (hereinafter "Unauthorized
Data"), the Member shall promptly, within twenty-four (24) hours, notify
the NCI, and all Members shall use reasonable efforts necessary
including those as may be required by law, to contain such Security
Breach and to prevent any further Security Breaches.

A Member shall not use Project Data to identify human individuals. A
Member shall implement technical and business process safeguards to
prevent and prohibit such re-identification.

### Confidential Information

The Federation API Specification and implementation does not include any
confidential information. Any controlled access data requested as the
result of an API call to Federation members will be addressed by the
individual Federation member's Data Use Policies and request process.

### Publication

Members may publish the results of their investigative findings of
Federation Project. The authorship and contents (including scientific
conclusions and professional judgments) of any paper submitted shall be
determined by the Member that prepares the publication. The publishing
Member shall acknowledge the NCI and contributions made by others in
accordance with scientific customs.

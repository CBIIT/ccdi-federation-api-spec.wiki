[Childhood Cancer Data Initiative (CCDI)](https://www.cancer.gov/research/areas/childhood/childhood-cancer-data-initiative) Federation Resource API allows to retrieve associated participant IDs from the [CCDI Participant Index (CPI)](https://ccdi.cancer.gov/ccdi-participant-index) service with a single request. 

CCDI Federation resource API is integrated with the [CPI Service API](https://ccdi.cancer.gov/ccdi-participant-index) through "subject-mapping" endpoint. 
At this endpoint a subject search is triggered, a call is submitted to the CPI API [associated_participant_ids](https://participantindex-docs.ccdi.cancer.gov/#operation/getAssociatedParticipantIds) with found associated and non-associated IDs, and CPI JSON responses are returned.

Further information on CPI components and functions can be found at [CCDI CPI web site](https://participantindex-docs.ccdi.cancer.gov).
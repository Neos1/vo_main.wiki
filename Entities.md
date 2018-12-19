## Questions and votes  

### Group of questions  

| Name | Description |
| --- | --- |
| id | Unique ID of the group of questions |
| type | Is a "system" group or not (0 - system, 1 - user) |
| name | Name or hash of the name of the group of questions |

### Question to vote  

| Name | Description |
| --- | --- |
| id | Unique (within the project) question number. [0-1024] are reserved for "system" questions, these numbers cannot be occupied.
| status | ( 0 - deleted, inactive question, 1 - the active question on which you can run the vote, 2 - system question, it can not be deactivated. |
| caption | The short text of the question (or the hash of the question text) |
| text | Explanation of the question (or hash explanation) or swarm address for encrypted text |
| group_id | the id of the question group to which the question belongs |
| conditions {} | An object containing information about who can run the vote and who can vote (depends on who starts the vote). The structure of the object will be determined later. |
| time | Maximum voting time in minutes. If the quorum is not reached during this time - the question is removed from the vote - that is, it is considered that there is no voting result. |
| values{} | an object containing additional fields that need to be specified when voting. |

## Users   


## Sheets  


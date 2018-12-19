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

### Votings  

| Name | Description |
| --- | --- |
| id | unique (within the project) voting id |
| start  |  the start time of the voting |
| starter_group_id | id of the group of the user who started the voting |
| starter_addr | the address of the user who launched the vote |
| question_id | id of the voting question |
| values ​​{} | values ​​suggested by voting |
| current_conditions {} | an object that describes the current voting parameters (which groups and what percentage of each group has already voted) |
| result | the result of the vote (0 - a negative decision was made, 1 - a positive decision was made, 2 - no decision was made (there was not enough quorum), 3 - voting in progress) |

## Users   

### User groups list  

Describes all user groups connected to the project, custom or ERC-20 tokens. Allows you to connect a ready-made group, for example from another project.  

| Name | Description |
| --- | --- |
| name | the name of the group displayed in the project or the group name hash |
| address | is the contract address for Custom or ERC-20 tokens. |
| type | group type (custom, erc20) |

### "Custom" tokens  
Controlled user groups  

| Name | Description |
| --- | --- |
| name |  group name or group name hash |
| totalsupply |  the total number of tokens |
| admin_addr |  address of the group administrator who can distribute tokens |
| owner_addr |  The address of the owner of the tokens, in our case the address of the voting contract |

## Sheets  

Used to deliver and store information from different parts of a distributed project to a control / voting panel.  

### Sheet types  
| Name | Description |
| --- | --- |
| id | sheet unique identifier |
| name | sheet name or name hash |

### Sheets entries  

| Name | Description |
| --- | --- |
| id | Unique record number
| sheet_id | Sheet id
| text | Message or hash of the message (or address in the SWARM)
| from | The address that initiated the entry (possibly an array)

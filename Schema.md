## `User`
| Field Name     | Data Type             | Required    | References |
| -------------- | --------------------- | ----------- | ---------- |
| **email**          | String                | Required        | |
| username       | String                | Required        |         |
| hashedPassword | String                | Required        |     |
| projects       | Array of ObjectIds    |        | Project    |
| assignedTasks  | Array of ObjectIds    | False       | Task       |
| createdAt      | Date (Auto Generated) | True (auto) |         |
| updatedAt      | Date (Auto Generated) | True (auto) |         |
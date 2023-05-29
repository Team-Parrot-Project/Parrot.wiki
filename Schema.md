## `User`
| Field Name     | Data Type             | Details    | References |
| -------------- | --------------------- | ----------- | ---------- |
| email          | String                | Required        | N/A        |
| username       | String                | Required        | N/A        |
| hashedPassword | String                | Required        | N/A        |
| projects       | Array of ObjectIds    |       | Project    |
| assignedTasks  | Array of ObjectIds    |       | Task       |
| createdAt      | Date (Auto Generated) | Required (auto) | N/A        |
| updatedAt      | Date (Auto Generated) | Required (auto) | N/A        |
## `User`
| Field Name     | Data Type             | Details    |
| -------------- | --------------------- | ----------- |
| email          | String                | Required        |
| username       | String                | Required        |
| hashedPassword | String                | Required        |
| projects       | Array of ObjectIds    |References to Project       |
| assignedTasks  | Array of ObjectIds    |References to Tasks       |
| createdAt      | Date (Auto Generated) | Required (auto) |
| updatedAt      | Date (Auto Generated) | Required (auto) |
## `User`
| Field Name     | Data Type             | Details                      |
| -------------- | --------------------- | ---------------------------- |
| email          | String                | Required                     |
| username       | String                | Required                     |
| hashedPassword | String                | Required                     |
| projects       | Array of ObjectIds    | Optional, References to Projects |
| assignedTasks  | Array of ObjectIds    | Optional, References to Tasks    |
| createdAt      | Date (Auto Generated) | Auto, Tracks creation time   |
| updatedAt      | Date (Auto Generated) | Auto, Tracks update time     |

## `Task`
| Field Name    | Data Type             | Details                     |
| ------------- | --------------------- | --------------------------- |
| title         | String                | Required                    |
| description   | String                | Optional                    |
| priority      | String                | Optional                    |
| assignee      | ObjectId              | Optional, References User   |
| status        | String                | Optional                    |
| startDate     | Date                  | Required                    |
| endDate       | Date                  | Required                    |
| progress      | Number                | Optional                    |
| blockingTasks | Array of ObjectIds    | Optional, References to Task   |
| createdAt     | Date (Auto Generated) | Auto, Tracks creation time |
| updatedAt     | Date (Auto Generated) | Auto, Tracks update time   |

## `Project`
| Field Name    | Data Type             | Details                    |
| ------------- | --------------------- | -------------------------- |
| title         | String                | Required                   |
| description   | String                | Optional                   |
| adminId       | ObjectId              | Required, References User  |
| collaborators | Array of ObjectIds    | Optional, References to Users  |
| tasks         | Array of taskSchema   | Required, Embedded Task    |
| startDate     | Date                  | Required                   |
| endDate       | Date                  | Optional                   |
| createdAt     | Date (Auto Generated) | Auto, Tracks creation time |
| updatedAt     | Date (Auto Generated) | Auto, Tracks update time   |

## `Notification`
| Field Name | Data Type             | Details                      |
| ---------- | --------------------- | ---------------------------- |
| message    | String                | Optional                     |
| target     | String                | Optional                     |
| task       | ObjectId              | Optional, References Task    |
| project    | ObjectId              | Optional, References Project |
| admin      | ObjectId              | Optional, References User    |
| createdAt  | Date (Auto Generated) | Auto, Tracks creation time   |
| updatedAt  | Date (Auto Generated) | Auto, Tracks update time     |
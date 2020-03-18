## Relationships

- Users to Organizations (Many-to-Many)
- Users to Papers (Many-to-Many)
- Users to Responses (One-to-Many)
- Papers to Responses (One-to-Many)
- Organizations to Papers (One-to-Many)

## Commands

### Create

- Create user.
- Create paper to organization.
- Create response to paper.

### Update

- Update user.
- Update paper to organization.
- Update response to paper.

### Delete

- Delete user.
- Delete paper to organization.

## Queries

### Read

- Read user.
- Read organizations by user.
- Read papers by organization.
- Read responses by paper.
- Read users by organization.
- Read paper.
- Read papers by user.
- Read responoses by user.

## Firestore

```plain
users/{userID}
  - id (string)
  - name (string)
  - email (string)
  - photoURL (string)
  - tel (number)
  - role ('teacher' | 'student' | 'guardian')
  - organizations? (UID[])

organizations/{organizationID}
  - name (string)
  - address? (string)
  - email (string)
  - tel (number)
  - groups ({
      id (string)
      name (string)
    }[])
  - paperCount (number)

relationships/{userID_organizationID}

papers/{paperID}
  - title (string)
  - subject? (string)
  - chapter? (string)
  - description? (string)
  - responseCount (number)
  - hidden (boolean)
  - author
    - uid (string)
    - name (string)
  - createdAt (Date)
  - updatedAt (Date)
  - questions ({
      number (number)
      required (boolean)
      content? (string)
      hasImage (boolean)
    }[])
  -- responses/{responseID}
       - score (number)
       - content? (string)
       - respondent
         - uid (string)
         - name (string)
       - groups {
           id (string)
           name (string)
         }[]
       - createdAt (Date)
       - updatedAt (Date)
       - answers ({
         number (number)
         content? (string)
         hasImage (boolean)
       }[])
```

## Cloud Storage

```plain
responses/{responseID}
  - questions/{number}? (Image)
  - answers/{number}? (Image)
```

## ETC

- Admin ('owner' | 'manager')
- Cloud Function을 사용하여 새 응답이 기록될 때마다 전체 응답자 수에 1을 더하여 기록
- Cloud Function을 사용하여 새 문제지가 생성될 때마다 전체 문제지 갯수에 1을 더하여 기록
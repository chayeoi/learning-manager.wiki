## Structure

```plain
users
  - id: string
  - name: string
  - email: string
  - photoURL: string
  - phoneNumber: number
  - role: 'teacher' | 'student' | 'guardian'
  - schools?: UID[]

organizations
  - name: string
  - address?: string
  - email: string
  - tel: 

papers
```

## ETC

- 'owner' | 'manager'
- 관리자는 여러 기관에 소속될 수 있고, 기관은 여러 관리자를 가질 수 있다. (Many to many)

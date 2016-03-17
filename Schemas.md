| User |
|---------|
| name: String |
| first_name: String |
| last_name: String |
| gender: String |
| facebook_picture: String |
| email: String |
| role: String |
| hashedPassword: String |
| provider: String |
| facebook: Object |
| currentCity: City |
| university: University |
| phone: String | 
| verifiedPhone: true | 
| verified: true |
| phoneCode: Phonecode | 

| City |
|---------|
| name: String |
| latitude: String |
| longitude: String |
| unversities: [University] |

| University |
|---------|
| name: String |
| campusMails: [String] |

| Message |
|---------|
| phone: String |
| text: [String] |

| Phonecode |
|---------|
| user: User |
| createdAt: Date | 
| code: Number |
| usedAt: Date |
| phone: String | 
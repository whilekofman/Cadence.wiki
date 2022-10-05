```javascript
{
  entities: {
        users: {
            1: {
                id: 1,
                fname: 'Eugene',
                lname: 'Kofman'
                },
            2: {
                id: 2,
                fname: 'Kin',
                lname: 'Ka'
            },
            3: {
                id: 3,
                fname: 'Peter', 
                lname: 'Kim'
            }
        },
        activities: {
            1: {
                id: 1,
                title: 'Evening Run',
                body: 'this one was tough'
                type: 'run',
                giveKudos: '👍',
                kudosCount: '',
                userId: 1
            },
            2: {
                id: 2,
                title: 'morning skate',
                body: '',
                type: 'skate',
                giveKudos: '👍',
                kudosCount: '1',
                userId: 3
            },
            3: {
                id: 3,
                title: 'wednesday night skate',
                body: 'Great turn out tonight',
                type: 'skate',
                giveKudos: '👍',
                kudosCount: '96,
                userId: 2 
            }
        },
        
        activityKudos: {
            1: {
                id: 1,
                likerId: 3,
                activityId: 2
            },
            2: {
                id: 2,
                likerId: 1,
                activityId: 2
            }
            
        }
        activityComments: {
            1: {
                id: 1,
                authorId: 1,
                activityId: 1,
                body: 'great effort'
            },
            2: {
                id: 2,
                authorId: 2,
                activityId: 2,
                body: 'people still skate?'
            }
            3: {
                id: 3,
                authorId: 1,
                activityId: 3,
                body: 'Is this the one with the big group'
            }
            
    },
    ui: {
       modal: true/false 
    },
    errors: {
        login: ["Invalid username or Password"],
        activityForm: ["Activity must have title/type"] 
    },
    session: { 
        currentUserId: 4 
    }
}
```

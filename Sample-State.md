```javascript
{
  entities: {
        users: {
            1: {
                id: 1,
                user: 'Eugene Kofman',
                },
            2: {
                id: 2,
                name: 'Kin Ka',
            },
            3: {
                id: 3,
                name: 'Peter Kim'
            }
        },
        activities: {
            1: {
                id: 1,
                title: 'Evening Run',
                userId: 1
            },
            2: {
                    id: 2,
                    title: 'morning skate',
                    userId: 3
            },
            3: {
                    id: 3,
                    title: 'wednesday night skate',
                    userId: 2 
            }
        },
        
        activityKudos: {
            1: {
                id: 1,
                userId: 3,
                activityId: 2
            },
            2: {
                id: 2,
                userId: 1,
                activityId: 2
            }
            
        }
    }
}
```

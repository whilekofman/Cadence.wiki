```javascript
{
  entities: {
        users: {
            1: {
                id: 1,
                athlete: 'Eugene Kofman',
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
                AthleteId: 1
            },
            2: {
                    id: 2,
                    title: 'morning skate',
                    AthleteId: 3
            },
            3: {
                    id: 3,
                    title: 'wednesday night skate'
                    AthleteId: 2 
            }
        },
        
        activityProps: {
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

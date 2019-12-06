```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Lola"

      }
      2: {
        id: 2,
        username: "Silvester"
      }
    },
    groups: {
      1: {
        id: 1,
        name: "AppAcademy",
        description: "learn to code in 16 weeks!"
        activities: ["coding", "javascript", "ruby"]
      }
      2: {
        id: 2,
        name: "Hike NJ",
        description: "Hikers of all levels explore the trails of New Jersey",
        activities: ["hiking", "walking", "outdoors", "exercise"]
      }
    }
    events: {
      1: {
        id: 1,
        name: "Intermediate Jockey Hollow",
        description: "6 hours through moderately difficult terrain in Jockey Hollow, Morristown",
        date: 12/30/19,
        group_id: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username and/or password"],
    groupForm: ["group must have a name"]
  },
  session: { currentUserId: 1 }
}
```
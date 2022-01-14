# Sample State
```
{
    entities: {
        users: {
            1: {
              
                id: 1,
                first_name: "Michael",
                last_name: "Scott",
                email: "dundermanager@email.com",
                review_ids: [1, 2]
            },
            2: {
                id: 2,
                first_name: "Dwight",
                last_name: "Schrute",
                email: "beetlover@email.com",
                review_ids: [3]
            },
            3: {
                id: 3,
                first_name: "Jim",
                last_name: "Halpert",
                email: "jhalpert@email.com"
            },
        },
        businesses: {
            1: {
                id: 1,
                name: "Pizza By Alfredo",
                category: "Pizza",
                address: "111 2nd St",
                city: "Scranton",
                state: "PA",
                zip_code: 00000,
                phone_number: 0123456789,
                website: "www.pba.com",
                open: 12:00PM,
                close: 10:00PM,
                review_ids: [1, 3]
            },
            2: {
                id: 2,
                name: "Poor Richard's",
                category: "Bar",
                address: "222 3rd St",
                city: "Scranton",
                state: "PA",
                zip_code: 00000,
                phone_number: 0123456789,
                website: "www.poorrich.com",
                open: 5:00PM,
                close: 1:00AM,
                review_ids: [2]
            }
        },
        reviews: {
            1: {
                id: 1,
                user_id: 1,
                business_id: 1,
                body: "I don't get why everyone hates it so much.",
                rating: 3
            },
            2: {
                id: 2,
                user_id: 1,
                business_id: 2,
                body: "Go-to place for me and my employees.",
                rating: 4
            },
            3: {
                id: 3,
                user_id: 2,
                business_id: 1,
                body: "Worst pizza ever.",
                rating: 1
            }
        },
        ui: {
            loading: true / false
        },
        errors: {
            login: ["Incorrect username/password"],
                   review: ["Rating can't be blank", "Message can't be blank"] 
        },
        session: { 
            currentUserId: 1 
        }
    }
}
```
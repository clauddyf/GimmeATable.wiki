```{
           entities: {
                restaurants: {
                        2: {
                               id: 2,
                               location: "Washington D.C",
                               num_of_reviews: 788,
                               review_id: 4,
                               description: "We got that FIREEEE jerk chicken",
                               rating: 8,
                               cuisine_type: "Jamaican"
                            }
               },
               reservations: {
                            23: {
                                   id: 12,
                                   restaurant_id: 2,
                                   user_id: 13,
                                   party_size: 4,
                                   date: 09/03/2020,
                                 }
               },
              reviews: {
                           3: {
                                  id: 4,
                                  restaurant_id: 2,
                                  user_id: 13,
                                  comment: "Darn good food",
                                  rating: 4.3,
                                  created_at: 09/04/2020,
                               }
                        },
               users: {
                       13: {
                                  id: 13,
                                  first_name: "Clauddy",
                                  last_name: "Baby",
                                  email: "clauddybaby@gmail.com"
                                  city: "Washington D.C"
                            }
                 }
          },
          ui: {
			loading: true/false,
			modal: true,
			reviewSorting: ["recent", "best"]
		},
	errors: {
			signup: ["Not signed up yet"],
			login: ["Incorrect email/password"],
			reservationDate: ["Reservation time is unavailable"]
		},
	session: { currentUserId: 98 }
}```
                   
                                   
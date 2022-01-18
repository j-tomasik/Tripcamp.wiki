``` js
{
  entities: {
    spots: {
      1: {
        id: 1,
        title: "Yellowstone",
        images: <dir photos>
        structure: cabin,
        amenities: [3, 2, 4],
        activities: [1,7,8],
        reviews: [4,20,8]
        host_id: 11,
        number_of_sites: 8,
        number_of_guests_per_site: 3,
        parking: true,
        booked_dates: {
           id: 3,
           startdate: 04/23/2022,
           endate: 04/26/2022 
        },
        min_stay: 2,
        location:{
             long: 44°35′47″N
             lat: 110°32′50″W
             state: 'Wyoming'
            }
      },
      2: {
        id: 2,
        title: "Grand Canyon",
        cover-image: <cover-image-url>
        images: <dir photos>
        amenities: [15, 2],
        activities: [9,5],
        structure: [condo]
        reviews: [3, 26, 82]
        host_id: 11,
        booked_dates: {
           id: 3
           startdate: 09/23/2022
           endate: 09/26/2022 
        },
        min_stay: 2,
        number_of_guests: 3,
        location:{
             long: 36°18′N   
             lat: 112°36′W
             state: Arizona
            }
      },
    },
    users: {
      3: {
        id: 3,
        firstname: John,
        lastname: Doe,
        email: "JoeDoe@witnessprotection.com",
        hosted_spots: [1, 3],
        bookings: [2, 4, 17],
        bookers: [1, 23],
        image_url: <image path>        
      },
      10: {
        id: 10,
        firstname: Dua,
        lastname: Lipa,
        email: "DuaLipa@bookings.com",
        reviews: [2, 6, 9],
        imgUrl: <image_url>
      }
    },
    reviews: {
      11: {
        id: 11,
        user_id: 22,
        spot_id: 21,
        host_id: 2,
        rating: 5,
        title: "Nature is great"
        body: "this place was unreal",
        parent_comment_id: null 
      }
      13: {
        id: 13,
        user_id: 2,
        host_id: 7,
        spot_id: 14,
        title: "Needed the fresh air"
        body: "Will be coming back ASAP"
        parent_comment_id: null
      },
      15: {
        id: 15,
        user_id: 8,
        host_id: 8,
        spot_id: 14,
        body: "Glad you enjoyed the trip!"
        parent_comment_id: 13
      }

   },

   bookings: {
      31: {
        id: 31,
        user_id: 5,
        host_id: 22
        spot_id: 42,
        number_of_guests: 3,
        start-date: 2022.10.02
        end-date: 2022.10.08
      },

     10: {
        id: 10,
        user_id: 2,
        host_id: 3
        spot_id: 4,
        number_of_guests: 1,
        start-date: 2022.10.02
        end-date: 2022.10.08
      },

   },
   ui: {
      loading: <mapComponent>, true/false
      modal: "signup"
   },
   errors: {
      login: ["Incorrect username/password combination"],
      NewSpotForm: ["Please fill out required info for a new Host Spot"],
   },
   session: { currentUserId: 2 }
} 
```
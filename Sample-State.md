```js
{
    entities: {
           users: {
               22: {
                  id: 22,
                  fname: "Collin",
                  lname: "Winner",
                  email: "cwinn889@gmail.com",
                  city: "Damascus",
                  state: "Maryland",
               },
               16: {
                  id: 16,
                  fname: "Mat",
                  lname: "Hand",
                  email: "hiker@hikes.com"
               },
               33: {
                  id: 33,
                  fname: "Sean",
                  lname: "Winner",
                  email: "many@hikes.com"
               },
           },
           trails: {
              1: {
                  id: 1,
                  trail_name: "Old Rag",
                  summary: "Old Rag Mountain Loop is a 9.5 mile loop trail.  Near Etlan Virginia that has rivers and is a difficult trail.  Best to to 
                            go is from May - October",
                  description: "If you enter by vehicle Shenandoah Nation Park will charge you a fee.  If you enter by foot or bike there will be no
                                charge.  Annual pass are available aswell!",
                  length: 9.5,
                  elevation_gain: 2,683,
                  latitude: 38.17557607,
                  longitude: -77.67188868,
                  route_type: "loop",
                  difficulty: "hard"
                  park_id: 5
                 },
              3: {
                  id: 3,
                  trail_name: "White Oak Canyon and Cedar Run Trail Loop",
                  summary: "This trail is a 9 mile loop with moderate to heavy traffic.  It is located near Syria, Virginia and is not a trail for 
                            beginners.  Features a lovely waterfall.  Is a big hiking and backpacking trail",
                  description: "If you enter by vehicle Shenandoah Nation Park will charge you a fee.  If you enter by foot or bike there will be no
                                charge.  Annual pass are available as well!",
                  length: 9,
                  elevation_gain: 2,372,
                  latitude:  38.5398462,
                  longitude: -78.355838,
                  route_type: "Loop",
                  difficulty: "hard",
                  park_id: 5
               },
              9: {
                  id: 9,
                  trail_name: "Upper Geyser Basin and Old Faithful Observation Point Loop",
                  summary: "Upper Geyser Basin and Old Faithful Observation Point Loop is a 4.9 mile loop with heavy traffic.  It is located in Yellow 
                            Stone National Park, Wyoming.  It has features such as hots springs in is a moderate trail.",
                  description: "Subject to closure due to wildlife activity.",
                  length: 4.9,
                  elevation_gain: 357,
                  latitude: 44 27 37.31,
                  longitude:  -110 49 41.59,
                  route_type: "Loop",
                  difficulty: "hard"
                  park_id: 11
        
                },

           },  

           parks: {
              5: {
                  id: 5,
                  park_name: "Shenandoah National Park",
                  description: "Look for a great get away!  Come visit Shenandoah National Park, Virginia.  We have 247 amazing hiking trails!",
                  contact: "540-999-3500",
                  acreage: 197,439,
                  park_type: "National"
              },
              11:{
                  id: 11,
                  park_name: "Yellow Stone National Park",
                  description: "Look for a great get away!  Come visit Yellow Stone National Park, Wyoming", 
                  contact: "307-344-7381",
                  acreage: 2,219,790,
                  park_type: "National"
              },   
           },
           reviews:{
              121:{
                  id: 121,
                  post_date: 2018-09-13,
                  rating: 5,
                  review: "Absolutely amazing view from the summit!  The rock scramble was my favorite part.",
                  user_id: 22,
                  trail_id: 1
                 },
           },
           photos:{
              222:{
                  id: 222,
                  post_date: 2017-05-25,
                  caption: "Made it to the summit with the boys!",
                  user_id: 16,
                  trail_id: 1
              },
           },

     },
     ui: {
        loading: false
     },
     session: {
        currentUser: 22
     },
     errors: {
        login: ["Invalid username or password. Please try again"]
     },
}
```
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
                  trailName: "Old Rag",
                  summary: "Old Rag Mountain Loop is a 9.5 mile loop trail.  Near Etlan Virginia that has rivers and is a difficult trail.  Best to to 
                            go is from May - October",
                  description: "If you enter by vehicle Shenandoah Nation Park will charge you a fee.  If you enter by foot or bike there will be no
                                charge.  Annual pass are available aswell!",
                  length: 9.5,
                  elevationGain: 2,683,
                  latitude: 38.17557607,
                  longitude: -77.67188868,
                  routeType: "loop",
                  difficulty: "hard",
                  parkId: 5
                 },
              3: {
                  id: 3,
                  trailName: "White Oak Canyon and Cedar Run Trail Loop",
                  summary: "This trail is a 9 mile loop with moderate to heavy traffic.  It is located near Syria, Virginia and is not a trail for 
                            beginners.  Features a lovely waterfall.  Is a big hiking and backpacking trail",
                  description: "If you enter by vehicle Shenandoah Nation Park will charge you a fee.  If you enter by foot or bike there will be no
                                charge.  Annual pass are available as well!",
                  length: 9,
                  elevationGain: 2,372,
                  latitude:  38.5398462,
                  longitude: -78.355838,
                  routeType: "Loop",
                  difficulty: "hard",
                  parkId: 5
               },
              9: {
                  id: 9,
                  trailName: "Upper Geyser Basin and Old Faithful Observation Point Loop",
                  summary: "Upper Geyser Basin and Old Faithful Observation Point Loop is a 4.9 mile loop with heavy traffic.  It is located in Yellow 
                            Stone National Park, Wyoming.  It has features such as hots springs in is a moderate trail.",
                  description: "Subject to closure due to wildlife activity.",
                  length: 4.9,
                  elevationGain: 357,
                  latitude: 44 27 37.31,
                  longitude:  -110 49 41.59,
                  routeType: "Loop",
                  difficulty: "hard",
                  parkId: 11
        
                },

           },  

           parks: {
              5: {
                  id: 5,
                  parkName: "Shenandoah National Park",
                  description: "Look for a great get away!  Come visit Shenandoah National Park, Virginia.  We have 247 amazing hiking trails!",
                  contact: "540-999-3500",
                  acreage: 197,439,
                  parkType: "National"
              },
              11:{
                  id: 11,
                  parkName: "Yellow Stone National Park",
                  description: "Look for a great get away!  Come visit Yellow Stone National Park, Wyoming", 
                  contact: "307-344-7381",
                  acreage: 2,219,790,
                  parkType: "National"
              },   
           },
           reviews:{
              121:{
                  id: 121,
                  postDate: 2018-09-13,
                  rating: 5,
                  review: "Absolutely amazing view from the summit!  The rock scramble was my favorite part.",
                  userId: 22,
                  trailId: 1
                 },
           },
           photos:{
              222:{
                  id: 222,
                  postDate: 2017-05-25,
                  caption: "Made it to the summit with the boys!",
                  userId: 16,
                  trailId: 1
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
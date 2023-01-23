## User
- User profiles can be retrieved
  * GET **api/users**
- User can create their profile based on user id
  * POST **api/users**
- Logged in user can edit their profile based on user id
  * PUT **api/users/:id**
- Logged in user can delete their profile based on user id
  * DELETE **api/users/:id**
- User can post a review on a property manager
  * POST **api/users/:id/reviews**
- User can get all reviews on a property manager
  * GET **api/users/:id/reviews**


## Reviews
- User can update a review that they created
  * PUT **api/reviews/:id**
- User can delete a review that they posted
  * DELETE **api/reviews/:id**

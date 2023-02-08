## User / Property Manager
- Property Manager profiles can be retrieved
  * GET **api/users**
- Property Manager can create their profile based on user id
  * POST **api/users**
- Logged in property manager can edit his/her/their profile based on user id
  * PUT **api/users/:id**
- Logged in property manager can delete his/her/their profile based on user id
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

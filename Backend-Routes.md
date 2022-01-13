## HTML
```GET /StaticPagesController#root```

## API Endpoints
### ```users```
- ```GET /api/users``` -returns the information of the users who wrote reviews for the business
- ```GET /api/users/:id``` -returns the information of a particular user on a business page
- ```POST /api/users``` -signs up a new user

### ```sessions```
- ```POST /api/session``` -logs in the user
- ```DELETE /api/session``` -logs out the user

### ```businesses```
- ```GET /api/businesses``` -returns a list of businesses based on the search
- ```GET /api/businesses/:id``` -returns the information of a particular business

### ```reviews```
- ```GET /api/businesses/:id/reviews``` -returns all the reviews for a business
- ```GET /api/reviews/:id``` -returns a particular review for a business
- ```POST /api/businesses/:id/reviews``` -create a review for a business
- ```PATCH /api/reviews/:id``` -update a particular review
- ```DELETE /api/reviews/:id``` -delete a particular review

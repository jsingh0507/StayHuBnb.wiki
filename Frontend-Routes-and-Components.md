# Frontend and Backend Routes for Airbnb Clone

## Frontend Routes

### /
- **Component**: Splash

### /login
- **Component**: SessionForm

### /signup
- **Component**: SessionForm

### /listings
- **Component**: ListingsIndex
  - **Subcomponents**: ListingIndexItem

### /listings/new
- **Component**: ListingForm

### /listings/:listingId
- **Component**: ListingShow

### /listings/:listingId/edit
- **Component**: ListingForm

### /users/:userId
- **Component**: ProfileComponent
  - **Subcomponents**: ListingsIndex, ReservationsIndex

### /reservations
- **Component**: ReservationsIndex
  - **Subcomponents**: ReservationIndexItem

### /reservations/:reservationId
- **Component**: ReservationShow

### /search
- **Component**: SearchResults
  - **Query String**: Search query included in URL

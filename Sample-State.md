{
  "entities": {
    "listings": {
      "1": {
        "id": 1,
        "title": "Cozy Cottage",
        "description": "A small, cozy cottage in the woods.",
        "price": 120,
        "hostId": 11
      },
      "2": {
        "id": 2,
        "title": "Modern Apartment",
        "description": "A stylish apartment in the city center.",
        "price": 200,
        "hostId": 25
      }
    },
    "users": {
      "11": {
        "id": 11,
        "username": "host_one",
        "imgUrl": null
      },
      "25": {
        "id": 25,
        "username": "host_two",
        "imgUrl": "https://example.com/user25.jpg"
      }
    },
    "reservations": {
      "1": {
        "id": 1,
        "userId": 30,
        "listingId": 1,
        "startDate": "2024-06-01",
        "endDate": "2024-06-07"
      },
      "2": {
        "id": 2,
        "userId": 31,
        "listingId": 2,
        "startDate": "2024-07-15",
        "endDate": "2024-07-20"
      }
    },
    "reviews": {
      "1": {
        "id": 1,
        "userId": 30,
        "listingId": 1,
        "rating": 5,
        "comment": "Amazing place, very cozy!"
      },
      "2": {
        "id": 2,
        "userId": 31,
        "listingId": 2,
        "rating": 4,
        "comment": "Great location, modern amenities."
      }
    }
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "listingForm": ["Title cannot be blank", "Price must be a number"]
  },
  "session": {
    "currentUserId": 25
  }
}

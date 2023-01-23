```js
store = {
  session: {
    user: {
      id,
      firstName,
      lastName,
      username,
      email
    }
  },
  spots: {
    spots: {
      [spotId]: {
        id,
        ownerId,
        address,
        city,
        state,
        country,
        lat,
        lng,
        name,
        description,
        price,
        createdAt,
        updatedAt,
        avgRating
        previewImage
      }
    },
    spot: {
      id,
      ownerId,
      address,
      city,
      state,
      country,
      lat,
      lng,
      name,
      description,
      price,
      createdAt,
      updatedAt
      SpotImages: [
        {
          id,
          url,
          preview
        }
      ]
    },
    userSpots: {
      [spotId]: {
        id,
        ownerId,
        address,
        city,
        state,
        country,
        lat,
        lng,
        name,
        description,
        price,
        createdAt,
        updatedAt,
        avgRating,
        previewImage
      }
    }
  },
  bookings: {
    userBookings: {
      [bookingId]: {
        id,
        spotId,
        userId,
        startedDate,
        endDate,
        createdAt,
        updatedAt,
        Spot: {
          id,
          ownerId,
          address,
          city,
          state,
          country,
          lat,
          lng,
          name,
          price,
          previewImage
        }
      },
    },
  },
};
```

```js
store = {
  session: {
    user: {
      userData,
    },
    experiences: {
      experienceData
    },
  },
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      },
      optionalOrderedList: [],
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
    currUserSpots: {
      [spotId]: {
        spotData,
      },
      optionalOrderedList: [],
    },
  },
  reviews: {
    spot: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
  },
  bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
      optionalOrderedList: [],
    },
    spot: {
      [bookingId]: {
        bookingData,
      },
      optionalOrderedList: [],
    },
  },
  wishlist: {
    [wishlistId]: {
      wishlistData
    }
  }
};
```
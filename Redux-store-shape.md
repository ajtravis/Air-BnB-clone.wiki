store = {
  session: {},
  Spots: {
    [spotId]: {
      spotData,
    },
  },
  Spot: {
    spotData,
    SpotImages: [imagesData],
    Owner: {
      ownerData,
    },
  },
  Reviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    },
    optionalOrderedList: [],
  },
  userReviews: {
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
  },
};
```
{
  session: {
    user: {
      id,
      firstName,
      lastName,
      email,
      username,
    }
  },
  spots: {
    [spotId] : {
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
    },
  },
  reviews: {
    [reviewId] : {
      id,
      review,
      stars,
      userId,
      spotId,
      createdAt,
      updatedAt,
      User: {
        id,
        firstName,
        lastName,
      },
      ReviewImages: []
    }
  }
}
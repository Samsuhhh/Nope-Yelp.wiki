**_INTERMEDIATE_ Nope (Yelp Clone) Store Shape:**

```js
store = {
    session: {},

    businesses: {
        businessId: {
            businessData,
            User: { userData },
            BusinessImages: [businessImagesData],
            Tags: [tagData]
        }
    },

    reviews: {
        reviewId: {
            reviewData,
            User: { userId: userData },
            ReviewImages: [reviewImageData]
        }
    },

    user: {
        userId: {
            userData
        }
    }
}

```
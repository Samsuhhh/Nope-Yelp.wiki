**_INTERMEDIATE_ Nope (Yelp Clone) Store Shape:**

```js
store = {
    session: {},

    businesses: {
        allBusinesses: {
            [businessId]: {
                businessData
            }
        },
        singleBusiness: {
            businessData,
            BusinessImages: [],
            Owner: {
                ownerData,
            },
            Reviews: []
        }
    },

    reviews: {
        business: {
            [reviewId]: {
                reviewData,
                Owner: {
                    ownerData
                },
            }
        },
        allReviews: {
            [reviewId]: {
                reviewData,
                Owner: {
                    ownerData
                }
            },
        },
        user: {
            [reviewId]: {
                reviewData
            }
        }
    },
}
```
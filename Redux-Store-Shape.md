```js
store = {
    session:{},
    spots:{
        allSpots:{
            [SpotId]:{
                spotData
            },
            optionalOrderedList:[],
        },
        singleSpot:{
            spotData,
            SpotImages:[imageData],
            Owner:{
                ownerData,
            }
        }
    },
    reviews:{
       
        spot:{
            [reviewId]:{
                reviewData,
                User:{
                    userData,
                },
                ReviewImages:[imageData]
            },
            optionalOrderedList:[],
        },
        user:{
            [reviewId]:{
                reviewData,
                User:{
                    userData,
                },
                Spot:{
                    spotData,
                },
                ReviewImages:{
                    imageData
                }
            },
            optionalOrderedList:[],

        }
    }
}


```js
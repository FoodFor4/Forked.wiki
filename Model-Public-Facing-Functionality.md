Documentation by Paul

Buckets.switchBucket - when a review is submitted this will switch the bucket category from "wishlist" to "beenlist"

Buckets.getBucketByUserId - this will retrieve the user's bucket ie everything on both wishlist and beenlist
User.findOrCreate - will take in   userInfo object eg ``` {
   fb_id: attribs.facebookId,
   fb_name: attribs.facebookName
 }; ```

Reviews.addNew - create new review // restaurantReviewData = ```  {
    user_id: user_id,
    rest_id: rest_id,
    user_rating: user_rating, 
    review: review,
    price: price
} ```

Restaurants.addNew - will take in restaurant object pertaining to restaurant that is selected by user from search view.  object will look like this ...
   ``` selectedRestaurantData = {
      yelp_id: dat.id,
         name: dat.name,
         rating: dat.rating,
         phone: dat.phone.slice(0, 3) + '-' + dat.phone.slice(3, 6) + '-' + dat.phone.slice(6, 10),
         image: dat.image_url,
         categories: dat.categories.map( (arr) => arr[0] ),
         address: dat.location.display_address
    } ```

Actually Restaurants.addNew will be called Restaurants.findOrCreate
Reviews.getReviews - will take in restaurant id and find all related reviews
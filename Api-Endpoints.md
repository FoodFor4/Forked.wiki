```GET /yelp-api/```
  Serverside Yelp API wrapper.
  
  * [Yelp API Docs](https://www.yelp.com/developers/documentation/v2/overview)
  * We support ```term``` and ```location``` currently.

```GET /auth/facebook```
  Facebook Authenticator

```GET /auth/facebook/authed```
  Facebook Callback

```GET /restaurants/```
  Parameters
    ```
    user_id?
    facebook_id?
    ```

```POST /restaurants/```
  Parameters
    ```
    yelp_id
    restaurant_name
    restaurant_location
    ```

```GET /reviews/```
  Parameters
    ```
    user_id
    restaurant_id
    ```

```POST /reviews/```
  Parameters
    ```
    restaurant_id
    review_text
    review_rating
    ```
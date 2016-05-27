```GET /yelp-api/```
  Serverside Yelp API wrapper.
  
  * [Yelp API Docs](https://www.yelp.com/developers/documentation/v2/overview)
  * We support ```term``` and ```location``` currently.

###DEPRECATED

```GET /auth/facebook```
  Facebook Authenticator

```GET /auth/facebook/authed```
  Facebook Callback

### IN USE

```POST /auth/login```
Local login strategy
Expects parameters
```username password```

```POST /auth/signup```
Local signup strategy
Expects parameters
```username password```

```GET /restaurants/```
  Parameters
    ```
    user_id?
    facebook_id?
    ```

```GET /restaurants/all/```
  Expects sessionToken to be set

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
# Frontend Routes
The proposed components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * (main component will render here)
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `Splash` 
* `/login`
    * `SessionForm`
* `/register`
    * `SessionForm` 
* `/sneakers`
    * `SneakerIndex`
         * `SneakerIndexItem` 
* `/sneakers/:sneakerId`
    * `SneakerComponent`
    * `ListingIndex`
         * `ListingItemIndex`
* `/collections`
    * `CollectionsComponent` 
* `/cart`
    * `CartComponent`
    * `CartIndexComponent`
         * `CartItemsComponent` 
* `/styles`
    * `StylesComponent`
 

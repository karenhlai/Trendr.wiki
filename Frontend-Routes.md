Components are organized in the following:

* ```Root```
* ```App``` 
  * ```NavBar``` 
  * ```Main```
  * ```Footer```


The following routes, defined within ```App```, will render components below ```NavBar```.

* ```/```
   * ```Splash```
* ```/signin```
   * ```SessionForm```
* ```/signup```
   * ```SessionForm```
* ```/dashboard```
   * ```PostIndex```
      * ```PostIndexItem```
* ```/users/:userId```
   * ```UserFeed? or UserInfo ProfileComponent```
      * ```PostIndex```
      * ```PostIndexItem```
* ```/posts/new```
   * ```PostForm```
* ```/posts/:postId```
   * ```PostShow```
* ``` /posts/:postId/edit```
   * ```PostForm```
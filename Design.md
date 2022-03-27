### Design decisions

* Microservice architecture (Spring boot backend and Angular frontend) 
* Services breakdown
    * Product service
    * Cart service

* Main functionalities
    * show a list of products
    * show a cart
    * add products to the cart
    * empty the cart

* API endpoints
    * /product 
         * GET(/): return all products
         * GET(/{id}): return product by id
         * POST (/): add product
    
    * /cart
         * GET(/): return all cart items
         * POST(/): add cart item
         * DELETE(/): delete all cart items
         * DELETE(/{id}): delete cart item
   

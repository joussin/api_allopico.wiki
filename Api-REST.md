
# Api REST 

## api-allopico:

- host: 0.0.0.0:4444
- Domain: jouss.in

- Swagger: http://0.0.0.0:4444/api/docs/index.html
- Swagger: http://jouss.in/api/docs/index.html

- bdd:

  - dev: dev_api_allopico



#### **Api resource User** :

> POST /user/register()
> POST /user/login()
> GET/user/logout()

> GET /user/profile()
> PUT /user/profile()


#### **Crud sur les resources suivantes** :

> Resources:

  -  Product 
  -  Cart 
  -  Command 
  -  Delivery

> GET /resource/list 
> POST /resource/create 
> GET /resource/show 
> PUT /resource/update 
> DELETE /resource/delete 
> GET /resource/listFiltered

#### **Api Geo : Location - City - Address** :

api google map
api IGN : https://geoservices.ign.fr/documentation/services/api-et-services-ogc


CRUD:

> GET User Location collection
> POST add Location to User 
> GET Location
> GET Location/all
> POST Location


> GET User Address collection
> POST add Address to User
> GET Address
> GET Address/all
> POST Address

> GET City
> GET City/all
> POST City


AUTRES ENDPOINTS:

> GET /GEO/lat_long_to_address()
> GET /GEO/lat_long_to_city()
> GET /GEO/address_to_city()
> GET /GEO/city_to_lat_long()
> GET /GEO/address_to_lat_long()
> GET /GEO/city_to_address() 
> GET /GEO/address_full_to_address_object() 
> GET /GEO/address_object_to_address_full()



#### **Api resources : Payment - PaymentNotification** :

> initPayment() - finalizePayment() - 3DS() - confirmPaymentNotification() (IPN) - confirmPayment()


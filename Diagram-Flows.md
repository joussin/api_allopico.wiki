
# Application Flows 


# Diagram Flows : User side

ClientApplication : public Customer application

User : Customer

### Flow Register/login, Gps location, list Products

  

```mermaid
sequenceDiagram


ClientApplication->>+User: Login/Register

User->>-ClientApplication: logged

activate Location
ClientApplication->>+Location: Set my Location


Location->>-Address: Set my address from location

activate Address
Address-->>-ClientApplication: get address

ClientApplication->>+City: check my location availability

City-->>-ClientApplication: message error if location unavailability

ClientApplication->>+Product: list all Products

Product->>-ClientApplication: Product[]
```

  

### Flow Command and payment 
  

```mermaid
sequenceDiagram

User->>+Cart: Add Product to cart

User->>+Command: Validate Cart & create a Command

User->>+Payment: Validate Command & Choose payment provider

User->>+Payment: Show payment provider form (initPayment)

User->>+Payment: Validate payment (finalizePayment)

Payment->>+User: Payment notification (confirmPaymentNotification)

User->>+Command: Status Command as Paid in DB

User->>+Command: Status Command as waiting_delivery

User->>+Payment: Confirm payment in DB (confirmPayment)

```

### Flow Delivery 


```mermaid
sequenceDiagram
  
ClientApplication->>+Delivery: Check Delivery date_estimated_delivery

Delivery->>-ClientApplication: show date_estimated_delivery


ClientApplication->>+DeliveryUser: Get Delivery man (User) Location

DeliveryUser->>-ClientApplication: show Location


User->>+Command: User validate Delivery (Command status TERMINATED)

Command->>-ClientApplication: Show Command as TERMINATED

```

# Diagram Flows : DeliveryUser side

DeliveryApplication : private livreur application

DeliveryUser : livreur


### Flow Command
```mermaid
sequenceDiagram

DeliveryUser->>+Command: List command to Delivery

DeliveryUser->>+Delivery: get Command address

DeliveryUser->>+Command: validate Command Delivery (Command status CONFIRMED_DELIVERY)

DeliveryUser->>+Delivery: Delivery date_estimated_delivery = now + 30min
```


### Flow Delivery 
```mermaid
sequenceDiagram

DeliveryUser->>+DeliveryApplication: Livreur starting Delivery. DeliveryUser->addLocation()

DeliveryApplication->>+Delivery: Delivery date_finish=now

DeliveryApplication->>+Command: Command DELIVERY_FINISH

```



# Diagram Flows : Admin side

AdminApplication : private Admin application

AdminUser : Admin de l'app


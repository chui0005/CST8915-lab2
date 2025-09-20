# Youtube Demo link 

[My demo](https://youtu.be/CRcw52boiKs)

---

# Reflection Questions

1) What changes did you make to the order-service and product-service to comply with the Configurations and Backing Services factors of the 12-Factor App methodology?

  - Removed hard coded enviroment variables from the srouce code to a .env file.
  - Created the .env file in the root directory of each service. 

2) Why is it important to use environment variables instead of hard-coding configurations in your application?
  - First it helps protect sensitive data like API keys and passwords. 
  - Second, It makes code easier to maintain. 
  - Third allows applications to run in multiple environments. 

3) Why is it important to have separate repositories for each microservice? How does this help maintain independence and scalability of each service?
  - Allows each micorservcie to be develped, tested, deployed and scaled independently. 
  - Allows teams that 'own' the service to use any tech stack they want. 

## REPOSITORIES
[order-service](https://github.com/chui0005/order-service-lab2)

[product-service](https://github.com/chui0005/product-service-lab2)

[store-front](https://github.com/chui0005/store-front-lab2)


---
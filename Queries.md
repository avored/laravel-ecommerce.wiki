# AvoRed GraphQL API queries

GraphQL API queries are a way of collecting data from the GraphQL server. So the front end can serve it to the end-user. 


#### LatestProductQuery

This query can be used to display the latest product on the home page so customers are attracted to buy the new products that come on store for sale. 

Query request:

    query LatestProductQuery{
      latestProductQuery {
        name
        slug
        price
        main_image_url
      }
    }

Query response:  

    {
    "data": {
        "latestProductQuery": [
            {
                "name": "AvoRed Bunk Bed",
                "slug": "avored-bunk-bed",
                "price": 82.9,
                "main_image_url": "https://place-hold.it/250/d23af0&text=avored-bunk-bed"
            },
            {
                "name": "PHP Single Mattress",
                "slug": "php-single-mattress",
                "price": 83.7,
                "main_image_url": "https://place-hold.it/250/d4363f&text=php-single-mattress"
            },
            ...
            ...
    }





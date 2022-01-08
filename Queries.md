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


#### CategoryAll Query

This query will be helpful to fetch all the categories that avored e-commerce has.

Query Request: 

    query CategoryAllQuery{
      allCategory {
            id
            name
            slug
            description
            meta_title
            meta_description
            created_at
            updated_at
      }
    }

Query Response:

    {
    "data": {
        "allCategory": [
            {
                "id": "3c748da3-5766-42dd-ae0c-c9dfc8a51a9c",
                "name": "PHP",
                "slug": "php",
                "description": null,
                "meta_title": null,
                "meta_description": null,
                "created_at": "2022-01-03 21:27:15",
                "updated_at": "2022-01-03 21:27:15"
            },
            {
                "id": "b4f8a5a5-01a6-4fd8-9903-8ff4b7fd08b1",
                "name": "Laravel",
                "slug": "laravel",
                "description": null,
                "meta_title": null,
                "meta_description": null,
                "created_at": "2022-01-03 21:27:15",
                "updated_at": "2022-01-03 21:27:15"
            },
            ...
            ...
    }



# AvoRed GraphQL API mutations

AvoRed GraphQL API mutation is one way of modifying or creating the avored GraphQL server-side data and in return, it will send the success information or created or newly updated server data. 

#### Login Mutation

Login mutation is used to login a customer to a server and so in response you will get the token to validate the user. 

Query Request: 

     mutation VisitorLogin (
        $password: String!
        $email: String!
      ){
      login (
        email: $email
        password: $password
      ){
        token_type
        access_token
        expires_in
        refresh_token
      }
    }

Query Response:

    {
      "data": {
        "login": {
            "token_type": "Bearer",
            "access_token": "eyJ0eXAi********",
            "expires_in": 31536000,
            "refresh_token": "25847f285271*********"
        }
      }
    } 
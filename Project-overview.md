# JWT Authentication in .NET 6.0

The provided GitHub wiki is a comprehensive guide for implementing custom JWT (JSON Web Token) authentication in a .NET 6.0 API using C#. It covers token generation, and authorization. It also uses the `Microsoft.AspNetCore.Authentication.JwtBearer` library to validate and parse JWT tokens.

## Features
- login with username and password which is under Model/user.cs
- JWT token generation and validation with a secret key

## How to use
To run this project locally, you need to have the following tools installed:

- .NET SDK 6.0
- Visual Studio 2022 or any IDE that run .net 6

You also need to update the `appsettings.json` file with your own connection string and JWT settings. The JWT settings include the valid audience, valid issuer, and secret key for generating and validating tokens.

## API Endpoints

The API has the following endpoints:

- **/authorization/signIn:** Public route that accepts HTTP POST requests containing the username and password in the body. If the username and password are correct, then a JWT authentication token and the user details are returned.

- **/WeatherForecast/GetWeatherForecast:** Secure route that accepts HTTP GET requests and returns a list of weatherforcase in the application if the HTTP Authorization header contains a valid JWT token. If there is no auth token or the token is invalid, then a 401 Unauthorized response is returned.


## Code Structure

The project follows the Web API pattern and has the following folders and files:

- **Controllers:** Contains the classes that handle the HTTP requests and call the services.

- **DTO:** Contains the data transfer object.

- **Models:** Contains the classes that define the entities.

- **appsettings.json:** Contains the application settings and configuration.

- **Program.cs:** Contains the code that configures and runs the web host.



# Retrofit

We are using Retrofit for the REST API communication with our backend. Retrofit is a widely used in app development, as it is easy to configure and offers every function you need. Retrofit is based on OkHttp and is extending it's functionalities.

## Example in our App

A short explaination of every file where and how we used Retrofit in our app.

### Networking
* **Api:** Here you define the Api Calls
   ` @POST("auth/register/")
    Call<TokenResponse> register(@Body RequestBody params
    );`
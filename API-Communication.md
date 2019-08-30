# Retrofit

We are using Retrofit for the REST API communication with our backend. Retrofit is a widely used in app development, as it is easy to configure and offers every function you need. Retrofit is based on OkHttp and is extending it's functionalities.

## Example in our App

A short explaination of every file where and how we used Retrofit in our app.

### Networking
* **Api:** Definition of the API Calls  
**Example**  
   `@POST("auth/register/")
    Call<TokenResponse> register(@Body RequestBody params
    );`

* **Client:**  API Client gets initialized and the base API-URL has to be configured   
**Example**  
   `    private Client() {  
        retrofit = new Retrofit.Builder()  
                .baseUrl(BASE_URL)  
                .addConverterFactory(GsonConverterFactory.create())  
                .build();  
    }`
* **Response Listeners**  POJO classes for the api responses 

### Apirequests
* **UserLogin**  API call for login request
* **UserRegister**  API call for register a new user
* **Parkspots**  API call for fetching parkspots and their statuses
* **RaspberryList**  API call for fetching all registered PIs by one user

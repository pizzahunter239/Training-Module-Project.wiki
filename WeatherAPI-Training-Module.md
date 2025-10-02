## **Overview**

This training module will explore how to integrate a REST API into a .NET MVC application, focusing on this [weather API](https://www.weatherapi.com/docs/). This service provides rich weather data, including current conditions, forecasts and visual weather icons; all accessible through lightweight JSON responses.

In this module, students will learn the step-by-step process of making HTTP requests in a cross-platform app, handling asynchronous calls, and converting raw JSON data into strongly typed C# objects using object-oriented design principles. 

***

## Learning outcomes
1. Create a new ASP.NET MVC project and understand the basic folder structure.
2. Use HTTPClient to make asynchronous requests to a REST API.
3. Deserialize JSON responses into typed C# model classes.
4. Pass data from a controller to a Razor view using ViewModels.
5. Display API data dynamically in a web page with Razor syntax.
6. Implement a simple form for user input (city name) and use it to trigger an API call.

***

## Module requirements
* Access to a device with Visual Studio Community 2022 installed
* Knowledge of MVC applications
* An understanding of C#, JSON, APIs, and CSS

## Contents
> **[What's a REST API?](#whats-a-rest-api)**

> **[WeatherAPI overview](#weatherapi-overview)**

> **[Obtaining a WeatherAPI key](#obtaining-a-weatherapi-key)**

> **[Creating the MVC project](#creating-the-mvc-project)**

> **[Making API calls](#making-api-calls)**

> **[Working with the JSON data](#working-with-the-json-data)**

> **[Passing data to the view](#passing-data-to-the-view)**

> **[Constructing the UI](#constructing-the-ui)**

> **[Final demonstration](#final-demonstration)**

> **[Assessment](#assessment)**

***

## What's a REST API?
* REST (Representational State Transfer) is an architectural style for web services. 
* An API (Application Programming Interface) exposes data over HTTP using endpoints, where data is usually sent and received in JSON format.
* A REST API, also called a RESTful API, follows the CRUD (Create, Read, Update, and Delete) framework with data handling.
* REST allows us to interact with data through the following operations: POST to create, GET to read, PATCH to update, and DELETE to delete.

***

## WeatherAPI overview

WeatherAPI.com allows developers to integrate weather data into their apps with calls to their API. This API provides real-time and forecast weather data, and supports searching by city name or coordinates. JSON data received from WeatherAPI.com calls include corresponding weather icons, forecasts and details on current weather data. For this module, you will be focusing on utilizing the the API's features to search by city and display current weather data for a given area in your application.

An API key is required for authentication, and you will be needing one for this module. Directions for obtaining a key can be found below.

***

## Obtaining a WeatherAPI key

* Start by going to the [weatherapi.com landing page](https://www.weatherapi.com/)
* Click "Sign Up", and follow the directions to get a new account under the free plan set up. ![Sign Up Example](https://github.com/user-attachments/assets/b6fe32a5-c85f-450f-8ccc-fc36f1b73430)
* Once you have successfully created an account, your account page should look something like this: ![Account page](https://github.com/user-attachments/assets/f8a6d67c-1e87-42d8-8ec2-0f4e203978bc)
**(NOTE: The API key shown is for demonstration purposes only, and won't be valid for calls in this application)**
* The API key generated for you on this page will be used going forward in this module for API calls. Save it to a document for later, or refer to your account webpage as needed.


***

## Creating the MVC Project
Now that you have your API key, create a new MVC project in Visual Studio 2022:
* Open Visual Studio, and click "Create new project".

![Create](https://github.com/user-attachments/assets/e32a1ce1-5daf-44fc-a4f1-4f54f3913e94)

* Type "mvc" into the search bar, and set the language to C#. The first result should be for an ASP.NET Core Web App (Model-View-Controller). Click on this first option.

![mvc](https://github.com/user-attachments/assets/c6967953-592a-499b-840d-06155a65e26e)

* Name the application "WeatherMVC". Click "Next".

![alt](https://github.com/user-attachments/assets/e3e70691-6c3b-4e7d-82f3-181b980d7de2)

* Select .Net 8.0 for the framework, and click "Create".

![alt](https://github.com/user-attachments/assets/7d3a831f-85c0-4acb-aaca-6f4f9f944387)

* Review the folder structure in the Solution Explorer, these comprise the MVC framework:

  Controllers – Stores C# classes that handle user requests and interact with the models and views

  Models – Stores C# classes for data

  Views – Razor pages for UI(user interface), what end users see and interact with

![alt](https://github.com/user-attachments/assets/3a60288a-d63a-4896-adf8-70e4da6e6939)

***

## Making API calls
First, go to the appsettings.json folder, located in your WeatherMVC project, and open it.
Add the following code to the file (**be sure to use your API key generated from WeatherAPI.com in place of "YOUR_API_KEY"**):

```
{
    "Logging": {
        "LogLevel": {
            "Default": "Information",
            "Microsoft.AspNetCore": "Warning"
        }
    },

    "AllowedHosts": "*",
  "WeatherApi": {
    "ApiKey": "YOUR_API_KEY"
  }
}

```

After adding your generated API key to appsettings.json, you will next use HttpClient by adding it inside your controller. HttpClient allows the program to make asynchronous calls to external APIs. 

This program will make use of the HttpGet and HttpPost methods, which will be the main API integration method. The code that you'll be adding adds HttpClient to the controller, and allows for data to be given and received based on the city name inputted by the user. 

This returns deserialized JSON data to be used for the program later. Deserializing JSON data is the process of converting JSON data into a usable format -- being C# classes in this case.

* Go to WeatherMVC -> Controllers -> HomeController.cs
* Open the HomeController.cs file

![HomeController example](https://github.com/user-attachments/assets/2b8a7442-2ec4-494b-9d77-fff2c51b0331)

* Add the following code to the file to integrate HttpClient's methods to send, read, deserialize, and store JSON data:

```
using Microsoft.AspNetCore.Mvc;
using WeatherMVC.Models;
using System.Text.Json;

namespace WeatherMVC.Controllers
{
    public class HomeController : Controller
    {
        private readonly IConfiguration _configuration;
        private readonly HttpClient _httpClient;

        public HomeController(IConfiguration configuration, HttpClient httpClient)
        {
            _configuration = configuration;
            _httpClient = httpClient;
        }

        // Initial page load - shows empty form
        [HttpGet]
        public IActionResult Index()
        {
            return View(new WeatherViewModel());
        }

        [HttpPost]
        public async Task<IActionResult> Index(string city)
        {
            var viewModel = new WeatherViewModel();

            // Validate input
            if (string.IsNullOrWhiteSpace(city))
            {
                viewModel.ErrorMessage = "Please enter a city name.";
                return View(viewModel);
            }

            try
            {
                // Get API key from configuration
                // appsettings.json is used to store configuration settings like API keys, which will be used for this app
                var apiKey = _configuration["WeatherApi:ApiKey"];

                // Build the API URL
                var url = $"http://api.weatherapi.com/v1/current.json?key={apiKey}&q={city}&aqi=no";

                // Make the HTTP request
                // Async/await is used to avoid blocking the main thread while waiting for the API response
                var response = await _httpClient.GetAsync(url);

                if (response.IsSuccessStatusCode)
                {
                    // Read the JSON response
                    var json = await response.Content.ReadAsStringAsync();

                    // Deserialize JSON to our model
                    // This converts the JSON data received from the API into usable C# objects
                    var weatherData = JsonSerializer.Deserialize<WeatherResponse>(json,
                        new JsonSerializerOptions { PropertyNameCaseInsensitive = true });

                    // Map to ViewModel
                    // ViewModels allow for clean separation of data to be used for the view. These ViewModels will be stored later in the Models folder
                    viewModel.CityName = weatherData.Location.Name;
                    viewModel.Region = weatherData.Location.Region;
                    viewModel.Country = weatherData.Location.Country;
                    viewModel.Temperature = weatherData.Current.Temp_f;
                    viewModel.Condition = weatherData.Current.Condition.Text;
                    viewModel.IconUrl = "https:" + weatherData.Current.Condition.Icon;
                    viewModel.Humidity = weatherData.Current.Humidity;
                    viewModel.FeelsLike = weatherData.Current.Feelslike_f;
                }
                else
                {
                    viewModel.ErrorMessage = "City not found. Please try again.";
                }
            }
            catch (Exception ex)
            {
                viewModel.ErrorMessage = "An error occurred while fetching weather data.";
                // Log the exception in a real application
            }

            return View(viewModel);
        }
    }
}
```
Now that you have HttpClient integrated into the Home Controller for interacting with the API, you will next register HttpClient to the program's main file so that the controller can actually use these methods. This will allow for you to inject HttpClient into your controller to make API calls; allowing for the program to properly send and receive the deserialized JSON data from your controller.

* Go to WeatherMVC -> Program.cs
* Open the Program.cs file

![Program.cs](https://github.com/user-attachments/assets/e4b444c8-c0d2-4985-af8e-a4c45102cde7)
* Add the following code, starting at line 12 of the file:
``` 
            builder.Services.AddHttpClient();
```
* Your Program.cs file should look like this: 
```
namespace WeatherMVC
{
    public class Program
    {
        public static void Main(string[] args)
        {
            var builder = WebApplication.CreateBuilder(args);

            // Add services to the container.
            builder.Services.AddControllersWithViews();

            // Register HttpClient for dependency injection
            builder.Services.AddHttpClient();

            var app = builder.Build();

            // Configure the HTTP request pipeline.
            if (!app.Environment.IsDevelopment())
            {
                app.UseExceptionHandler("/Home/Error");
                // The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
                app.UseHsts();
            }

            app.UseHttpsRedirection();
            app.UseStaticFiles();

            app.UseRouting();

            app.UseAuthorization();

            app.MapControllerRoute(
                name: "default",
                pattern: "{controller=Home}/{action=Index}/{id?}");

            app.Run();
        }
    }
}
```

You should now have HttpClient fully added to your program, and all HttpClient methods fully functional.

***

## Working with the JSON data
Now, you will create a model class to match the API structure according to its documentation found [here](https://www.weatherapi.com/docs/). Adding this class will allow for JSON data from the API to be stored in appropriate variables that can then be used for the final app interface.
* Go to WeatherMVC -> Models in the Solution Explorer
* Right click on the Models folder, hover over the "Add" option, and select "Class"

![adding a class](https://github.com/user-attachments/assets/ee08e972-eea6-455c-a5fe-59511ae69bdf)

* Name the new class object "WeatherResponse.cs", then click "Add"
* Add the following code to the new file:

```

namespace WeatherMVC.Models
{
    // Root response object
    public class WeatherResponse
    {
        public Location Location { get; set; }
        public Current Current { get; set; }
    }

    public class Location
    {
        public string Name { get; set; }
        public string Region { get; set; }
        public string Country { get; set; }
    }

    public class Current
    {
        public double Temp_c { get; set; }
        public double Temp_f { get; set; }
        public Condition Condition { get; set; }
        public double Humidity { get; set; }
        public double Feelslike_f { get; set; }
    }

    public class Condition
    {
        public string Text { get; set; }
        public string Icon { get; set; }
    }
}

```

***

## Passing data to the view
Next, you will create and use a ViewModel to store the deserialized JSON data into C# class data before sending them to the Razor view. 
* Go to WeatherMVC -> Models
* Once again, right click on the Models folder, hover over the "Add" option, and select "Class" toward the bottom of the menu. Refer to the image in the previous section for guidance on how to do this
* Name the new class object "WeatherViewModel.cs", then click "Add"
* Add the following code to the new file: 

```

namespace WeatherMVC.Models
{
    public class WeatherViewModel
    {
        public string CityName { get; set; }
        public string Region { get; set; }
        public string Country { get; set; }
        public double Temperature { get; set; }
        public string Condition { get; set; }
        public string IconUrl { get; set; }
        public double Humidity { get; set; }
        public double FeelsLike { get; set; }
        public string ErrorMessage { get; set; }
    }
}
```
With these model pages finished, the app should now be able to store deserialized JSON data in the form of C# classes from the API, and send it to the Razor view that you will be constructing in the next steps.

***

## Constructing the UI
Now you will add a Razor view that will use the ViewModel data and allow for user input. This will create an interactive web page with Razor syntax, and will use the deserialized JSON data from the ViewModel to retrieve and return the appropriate data; being the current weather information in a city in this app.
* Go to WeatherMVC -> Views -> Home -> Index.cshtml
* Open the Index.cshtml file

![Index location](https://github.com/user-attachments/assets/0229d9df-1b8a-484e-8fea-f39838f2a97d)
* Add the following code to the page

```
@model WeatherMVC.Models.WeatherViewModel

@{
    ViewData["Title"] = "Weather Search";
}

<div class="weather-container">
    <h1>Weather Search</h1>

    <!-- Search Form -->
    <div class="search-box">
        <form asp-controller="Home" asp-action="Index" method="post">
            <div class="input-group">
                <input type="text"
                       name="city"
                       placeholder="Enter city name..."
                       class="city-input"
                       value="@Model.CityName" />
                <button type="submit" class="search-btn">Search</button>
            </div>
        </form>
    </div>

    <!-- Error Message -->
    @if (!string.IsNullOrEmpty(Model.ErrorMessage))
    {
        <div class="error-message">
            @Model.ErrorMessage
        </div>
    }

    <!-- Weather Results -->
    @if (!string.IsNullOrEmpty(Model.CityName) && string.IsNullOrEmpty(Model.ErrorMessage))
    {
        <div class="weather-result">
            <h2>@Model.CityName, @Model.Region</h2>
            <p class="country">@Model.Country</p>

            <div class="weather-info">
                <img src="@Model.IconUrl" alt="@Model.Condition" class="weather-icon" />
                <div class="temperature">@Model.Temperature°F</div>
            </div>

            <p class="condition">@Model.Condition</p>

            <div class="additional-info">
                <div class="info-item">
                    <span class="label">Feels Like:</span>
                    <span class="value">@Model.FeelsLike°F</span>
                </div>
                <div class="info-item">
                    <span class="label">Humidity:</span>
                    <span class="value">@Model.Humidity%</span>
                </div>
            </div>
        </div>
    }
</div>
```
To finish the interface's accessibility, you will remove the default navbar that's generated with the project, since it is not necessary for this app.
* Go to WeatherMVC -> Views -> Shared -> _Layout.cshtml
* Open the _Layout.cshtml file

![image](https://github.com/user-attachments/assets/cb91e684-53f4-4896-b1c2-101e0273fcce)

* Delete all the code located in this file, and replace it with the example code below:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>@ViewData["Title"] - WeatherMVC</title>
    <link rel="stylesheet" href="~/css/site.css" />
</head>
<body>
    <main>
        @RenderBody()
    </main>
</body>
</html>
```

The app should now have a fully accessible user interface when run, but there are still styling elements to add for a more personalized experience.

***
## Styling with CSS

Finally, you will add some styling to the app's interface through CSS. CSS (Cascading Style Sheets) is a style sheet language that is crucial for giving a "user friendly" look in many MVC and web applications. This is the last step in completing your weather app.
* Go to WeatherMVC -> wwwroot -> css -> site.css
* Open the site.css file

![css location](https://github.com/user-attachments/assets/2b584fd6-288a-4ff1-8bde-835d765372cbhttps://github.com/user-attachments/assets/2b584fd6-288a-4ff1-8bde-835d765372cb)
* Feel free to change some things for your own styling, using the example code below:

```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.weather-container {
    background: white;
    border-radius: 20px;
    padding: 40px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
    max-width: 500px;
    width: 100%;
}

h1 {
    text-align: center;
    color: #333;
    margin-bottom: 30px;
    font-size: 2em;
}

.search-box {
    margin-bottom: 30px;
}

.input-group {
    display: flex;
    gap: 10px;
}

.city-input {
    flex: 1;
    padding: 12px 20px;
    border: 2px solid #e0e0e0;
    border-radius: 25px;
    font-size: 16px;
    outline: none;
    transition: border-color 0.3s;
}

    .city-input:focus {
        border-color: #667eea;
    }

.search-btn {
    padding: 12px 30px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 25px;
    font-size: 16px;
    cursor: pointer;
    transition: transform 0.2s;
}

    .search-btn:hover {
        transform: translateY(-2px);
    }

.error-message {
    background: #fee;
    color: #c33;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
    margin-bottom: 20px;
}

.weather-result {
    text-align: center;
}

    .weather-result h2 {
        color: #333;
        font-size: 1.8em;
        margin-bottom: 5px;
    }

.country {
    color: #666;
    margin-bottom: 20px;
}

.weather-info {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 20px;
    margin: 20px 0;
}

.weather-icon {
    width: 80px;
    height: 80px;
}

.temperature {
    font-size: 3em;
    font-weight: bold;
    color: #667eea;
}

.condition {
    font-size: 1.2em;
    color: #555;
    margin: 10px 0 20px 0;
    text-transform: capitalize;
}

.additional-info {
    display: flex;
    justify-content: space-around;
    padding-top: 20px;
    border-top: 2px solid #e0e0e0;
}

.info-item {
    text-align: center;
}

.label {
    display: block;
    color: #888;
    font-size: 0.9em;
    margin-bottom: 5px;
}

.value {
    display: block;
    color: #333;
    font-size: 1.2em;
    font-weight: bold;
}

```

With styling added, the app will take on a more accessible appearance with its UI.

***

## Final demonstration
* Run the application. Your interface should look something like this:

![Weather app interface](https://github.com/user-attachments/assets/f6a677da-bbaf-4da7-9e83-dca6d7aea672)

* Enter a city name of your choosing, then click "Search" or press Enter. Example: 

![City being entered](https://github.com/user-attachments/assets/cc383572-962d-423f-bbdd-5f5bd6c7174d)

* Observe the current weather conditions being displayed for your chosen area. Example: 

![Traverse City example](https://github.com/user-attachments/assets/7b68c632-ca83-40ed-803d-543e66907f42)

You have successfully completed an MVC app that displays weather information from API calls. Congratulations!

***

## Assessment

To finish the training module, please take this assessment through Google Forms: 

https://docs.google.com/forms/d/e/1FAIpQLSddeQB_eaeUfenRQKvNcvnJ3uGEQBqLgMmfFgFwfcmw9poNVw/viewform?usp=header

Welcome to the WeatherProject wiki!
Hi Martin, my project ran into the white screen of death and I tried for hours looking up every tutorial,webpage and stackoverflow pages I could find to try and fix it, I also have no errors in the terminal of in the console on the webpage so I understand I will lose marks for it. I believe my code has shown a good understanding of Ionic 7 and I believe I have still done enough to pass considering the amount of hours I have put into this project.

The overview for my app is a weather app with login Authentication linked to firebase. 
This is how to homepage looks without the white screen of death:

![Pic1](https://github.com/BrianWalsh23/WeatherProject/assets/127951095/c6123502-7620-4f7a-91a6-22e4e7f6e5b7)

You have the option to login or signup. 
If you choose to sign up you are taken to the signup page:

![Pic2](https://github.com/BrianWalsh23/WeatherProject/assets/127951095/b09cb5ac-15c7-4ee0-8e56-2cd56eebc54b)

The details entered onto this page are linked with firebase as seen in this picture:

![Pic3](https://github.com/BrianWalsh23/WeatherProject/assets/127951095/60878db5-0843-4214-8dae-f3ae68642ac7)

You can see the Firebase implementation in the file auth.service.ts.
This helps with data persistance as you will not have to sign-up each time you run the program.

If you choose to login you are taken to the loginscreen:

![Pic4](https://github.com/BrianWalsh23/WeatherProject/assets/127951095/4854b105-a483-458d-bd0e-5bf80fe316e3)

Once you have successfully logged in or signed up you are taken to the weather API.
Here is a picture of what it looked like initially.

![Pic5](https://github.com/BrianWalsh23/WeatherProject/assets/127951095/06a9162f-9487-45b2-a41c-f095e4b094f0)

You can search any city in the world and get back:
* Current temperature
* Expected temperature
* Current weather
* Humidity
* Wind Speed
* Visibility
* UV Index
* Aqi Description

To satisfy the minimum requirements: 

The App should use:
1. the built-in Data Binding properties – e.g. interpolation, two-way data binding.
- My project uses built in Data Binding properties
2. navigation - At some point your app must navigate between at least 4 pages.
- My project navigates through homepage, signup, loginscreen and weather pages
3. an Ionic Native/Cordova/Capacitor plugin.
- This is implemented in homepage and weather page with a link to met eirean tying into my project well.
        <ion-button (click)="openBrowser()">
          Met Eireann</ion-button>     
4. a http client to read JSON data from an external URL.
- I used OpenWeather API through this link https://openweathermap.org/api. Current weather data.
5. Data Persistence.
- I implemented this using firebase to store signup information. Users once having signed up will not have to again.
- This is also implemented on the weather page. Inside weather.page.ts: 
  async load() {
    await this.storage.create();
    const storedTasks = await this.storage.get('weather');
    if (storedTasks) {
      this.weather = storedTasks;
    }
  }

  private async save() {
    await this.storage.set('weather', this.weather);
  }
The function is then called in searchWeather()
When the user searches for a city, the city is saved when the app is closed down and opened again.

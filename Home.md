# ICP 6 - Angular routers, HTTP services & RESTful API's

***
In this week's ICP I accessed a couple of external API's in order to display the **nearby restaurants** and also the **recipes** for any desired delicacy.

Below is the home page of the website.Where you can subscribe for the newsletter.

![](https://github.com/ManeeshaKondisetty/ICP6/blob/main/restaurantsRecipes/src/assets/ss1.png)

![](https://github.com/ManeeshaKondisetty/ICP6/blob/main/restaurantsRecipes/src/assets/ss3.png)

When we click on **Search Recipes** from the navigation bar, we will be routed to the page where we can search for recipes and restaurants.

![](https://github.com/ManeeshaKondisetty/ICP6/blob/main/restaurantsRecipes/src/assets/ss4.png)

When we search for a recipe and hit "Go" , a list of recipes will be displayed under "Cook it up!"

![](https://github.com/ManeeshaKondisetty/ICP6/blob/main/restaurantsRecipes/src/assets/ss5.png)

When we search for any place or the current area where you live, you will be able to view the restaurants near you and the Google Map link for it.

![](https://github.com/ManeeshaKondisetty/ICP6/blob/main/restaurantsRecipes/src/assets/ss6.png)

When we search for a recipe and a restaurant together, user can view both recipes and the restaurants which offer that delicacy in their menu.

![](https://github.com/ManeeshaKondisetty/ICP6/blob/main/restaurantsRecipes/src/assets/ss7.png)

The network calls are made using **axios** where we can send the URL to the Server.Below is the excerpt where I have sent a request to the edamam API in order to receive the recipes. User entered recipe name will be sent in the URL to fetch data if available. If we do not get the response due to some issue on the sever side, we can display error message as shown below.

```
                  const baseUrl = 'https://api.edamam.com/search?q=' + this.recipeValue + '&app_id=ddb1c11c&app_key=bf2bffb620823a800f7c04272a426b31&from=0&to=10';

          try {
          const recipes = await axios.get(baseUrl);
          let that = this;

          if (recipes.data.hits.length === 0) {
            alert('Not found-try another recipe');
          } else {
            recipes.data.hits.forEach(function (eachRecipe) {
              that.recipeList.push(eachRecipe.recipe);
            });
          }
        } catch (exception) {
          alert('Something went wrong!');
        }
```

Below is the excerpt from the source code where i have made a service call to foursquare servers to retrieve data about nearby restaurants. User entered data will be inserted into the URL in order to retrieve related data. Error message will be popped if we do not receive any response from the server due to any unforeseen issues.
```
   if (this.recipeValue !== null && this.recipeValue !== '') {
          baseUrl = 'https://api.foursquare.com/v2/venues/search?categoryId=4d4b7105d754a06374d81259&client_id=YAKH5WEIBNH5NT11FGMN5MILSEAITMPLJVBC34YIW2U4SG3L&client_secret=ZTB5PH2LJQYXWKPIWOZPXOF4QJXFF3BPXZHUMR3SI1V1C0QV&near=' + this.placeValue + '&query=' + this.recipeValue + '&limit=10&v=20200609';

        } else {
          baseUrl = 'https://api.foursquare.com/v2/venues/search?categoryId=4d4b7105d754a06374d81259&client_id=YAKH5WEIBNH5NT11FGMN5MILSEAITMPLJVBC34YIW2U4SG3L&client_secret=ZTB5PH2LJQYXWKPIWOZPXOF4QJXFF3BPXZHUMR3SI1V1C0QV&near=' + this.placeValue + '&limit=10&v=20200609';
        }

        try {
          const venues = await axios.get(baseUrl);
          // tslint:disable-next-line:prefer-const
          let that = this;
          venues.data.response.venues.forEach(function (eachVenue) {
            that.venueList.push(eachVenue);
          });
        } catch (exception) {
          alert('error-invalid location');
        }
      })();
```


On to the styling part, I have used @keyframes to enhance the UI. Also, I have included various fonts and backgrounds as well.

```
.marquee img {
  display: inline-block;
  animation: rotation 8s linear infinite;
  margin-right: 20px;
  margin-left: 20px;

}

@keyframes rotation {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

```

Source code: [Search-Recipe](https://github.com/ManeeshaKondisetty/ICP6/tree/main/restaurantsRecipes/src/app/search-recipe)

Source code: [Home Page](https://github.com/ManeeshaKondisetty/ICP6/tree/main/restaurantsRecipes/src/app/home)

Source code: [Header](https://github.com/ManeeshaKondisetty/ICP6/tree/main/restaurantsRecipes/src/app/header)
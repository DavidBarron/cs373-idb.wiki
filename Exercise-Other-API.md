I was so happy about implementing API page from "Volume.Max[]" originally, since sport is obviously related to music, thus the website may indeed suggested the favor of music played based on our models, until Dr Downing decides to adjust the order of based on the Group page, so all of our music selection for different teams had suddenly turned to foods, as if we were trying to sponsor foods to the each players through the website, and we were quite hungry during that time after 6 hours of the construction. Even thought, materials had been swapped from music to food, we still did expected this Spanish Inquisition.

In order to implement it, we first created a blank html page as a “container” to popularize their data called 

other_api_page.html from
template/yafootballdb
(just like what we did for our model basically)

then headed to their Application Program Interface (API ← Original Name for extending word count (hehe...)) pages through
http://8bytedining.me/api/ 

along with their models categories 

(/Recipe, /Ingredient, /Cuisine). 

Since the idea of their webpage was all about foods, as keep mentioning above, thus it would be a good idea to only utilize their recipe models for our webpage, 

Before we started implementing the Other’s API features, it is necessary to configure the URL for better display of our link, thus in urls.py, we awake the features by calling

url(r'^other$', views.other_api),

In views.py, we request their API’s request of http://8bytedining.me/api/recipes, then by

url =  "http://8bytedining.me/"
request = Request(url+"api/recipes")

It’s often easier to split them into two parts, for easy changing.

As usual, we then loaded...
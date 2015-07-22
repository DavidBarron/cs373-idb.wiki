I was so happy about implementing the API page from "Volume.Max[]" originally, since sport is obviously related to music, thus the website may integrate a feature from them, for suggesting the favor of music to be played, until Dr Downing decides to adjust the order of exercising other's API page based on the Group page, so all of the suddenly our music selection had turned to foods, as if sponsoring foods to each players through the website, and we were quite hungry during that time after 6 hours of construction. Even thought, materials had been swapped from music to food, we still did expected this Spanish Inquisition.

In order to implement so, we first created a blank html page as a “container” to popularize their data (just like what we did for our model basically) called 

other_api_page.html

Recall: we stored all of our containers at
template/yafootballdb

then headed to their Application Program Interface (API ← Original Name for extending word count (hehe...)) pages, along with their models categories, through

http://8bytedining.me/api/ 
(/Recipe, /Ingredient, /Cuisine). 

Since the only idea I thought about their webpage was foods, as keep mentioning above, it would be a good idea to only utilize their Recipe models for our webpage, 

Before we started implementing the Other’s API features, it is necessary to configure the URL for better display of our link, thus in urls.py, we awake the features by calling

url(r'^other$', views.other_api),

In views.py, we request their API’s request of http://8bytedining.me/api/recipes, then by

url =  "http://8bytedining.me/"
request = Request(url+"api/recipes")

It’s often easier to split them into two parts, for easy changing.

As usual, we then loaded the API through 

response_data = loads(response_body)

Rather than bringing all of the favors of receipts from their website, we decide to generate randomly from their lists, so we pick 5 out of the 499 items from their JSON files by

for x in range(5):
recipe = response_data[random.randint(0,498)] 

With the line above, Python will randomly choose 5 of the dictionaries about recipes in the dictionary in random order. (Random within Random, ha)

To create a better display experience, for each of the dictionaries, we only choose the name of the recipes and their corresponding images, in order to present the data in a simplicity form...come on, at least it featured a link to each receipt to navigate back to their webpage.

After we stored them as a mini tuples in a big tuple by 

context_dict = {'recipe_info' : context_tup}
we returned it with the target container, in this case “other_api_page.html” by

return render_to_response('other_api_page.html', context_dict, context)

In other_api_page.html, just like how we popularize data from other modes
We created a for loop in the table body

<tbody>
{% for name, img, recipe_id in recipe_info%}

Clarity: 
name, img, recipe_id are the attribute of their JSON files.  
recipe_info is the name of the dictionary we returned from views.py

We print out their name of the food
<th>{{name}}</th> 

and display the image and the link of the food
`<th><a href="{{recipe_id}}"><img src="{{img}}"></a></th>`

As seen in 
`<a href="{{recipe_id}}">`
We utilize their recipe_id to feature a navigation back to their specific recipe website while displaying the picture of it directly with <img src="{{img}}">, we were be able to navigate back to the specific food choices, as they stick their link with their recipe_id, so I am very thankful for that.

***

Next: [Tests Page and 404 Page] (https://github.com/DavidBarron/cs373-idb/wiki/Tests-Page-and-404-Page)
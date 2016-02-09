#Adapter Service API (REST)

**API endpoint: <https://adapter-introsde.herokuapp.com/>**

**Content-type: application/json**


## Music

**GET /music/sleep**  
Returns random track from Spotify API with album tag "sleep music"

* Sample output

		{
		  "disc_number": 1,
		  "album": {
		    "images": [
		      {
		        "width": 640,
		        "url": "https://i.scdn.co/image/63febc8d2999e87dbc2c4c189e388f88c9f0620a",
		        "height": 640
		      }
		    ],
		    "name": "Deep Meditation 50: Relaxation & Sleep, Yoga, Meditation, Massage, Healing Music with Nature Sounds",
		    "available_markets": [
		      "TW",
		      "US",
		      "UY"
		    ],
		    "album_type": "album",
		    "href": "https://api.spotify.com/v1/albums/1TJJbIu53P16HREaOnr1m2",
		    "id": "1TJJbIu53P16HREaOnr1m2",
		    "type": "album",
		    "external_urls": {
		      "spotify": "https://open.spotify.com/album/1TJJbIu53P16HREaOnr1m2"
		    },
		    "uri": "spotify:album:1TJJbIu53P16HREaOnr1m2"
		  },
		  "available_markets": [
		    "AD",
		    "AR"
		  ],
		  "mediaType": "sleepMusic",
		  "type": "track",
		  "external_ids": {
		    "isrc": "PLL431605125"
		  },
		  "uri": "spotify:track:7mHfTKdVsb8ZlJSZVB5EqX",
		  "duration_ms": 252133,
		  "explicit": false,
		  "artists": [
		    {
		      "name": "Meditation Music Zone",
		      "href": "https://api.spotify.com/v1/artists/7zwiFdY90oXzLh1Wz22oEq",
		      "id": "7zwiFdY90oXzLh1Wz22oEq",
		      "type": "artist",
		      "external_urls": {
		        "spotify": "https://open.spotify.com/artist/7zwiFdY90oXzLh1Wz22oEq"
		      },
		      "uri": "spotify:artist:7zwiFdY90oXzLh1Wz22oEq"
		    }
		  ],
		  "preview_url": "https://p.scdn.co/mp3-preview/e71a217881e0f4dc776fbc9c8be71b4516e5e0b2",
		  "popularity": 53,
		  "name": "Deep Meditation",
		  "track_number": 1,
		  "href": "https://api.spotify.com/v1/tracks/7mHfTKdVsb8ZlJSZVB5EqX",
		  "id": "7mHfTKdVsb8ZlJSZVB5EqX",
		  "external_urls": {
		    "spotify": "https://open.spotify.com/track/7mHfTKdVsb8ZlJSZVB5EqX"
		  }
		}


**GET /music/run**  
Returns random track from Spotify API with album tag "running music"

* Sample output

		{
		  "disc_number": 1,
		  "album": {
		    "images": [
		      {
		        "width": 640,
		        "url": "https://i.scdn.co/image/31cec24b14b203bd7d158ec27ba6e4f4902ca968",
		        "height": 640
		      },
		      {
		        "width": 300,
		        "url": "https://i.scdn.co/image/344265106d45b5d92799d4e4d553d92ee9c64d4b",
		        "height": 300
		      },
		      {
		        "width": 64,
		        "url": "https://i.scdn.co/image/5d583675c3786ec02105487f725e73d28071f75f",
		        "height": 64
		      }
		    ],
		    "name": "Running Exercise",
		    "available_markets": [
		      "DK",
		      "DO"
		    ],
		    "album_type": "album",
		    "href": "https://api.spotify.com/v1/albums/0F4wHMlVw7To4N8gvhHbxp",
		    "id": "0F4wHMlVw7To4N8gvhHbxp",
		    "type": "album",
		    "external_urls": {
		      "spotify": "https://open.spotify.com/album/0F4wHMlVw7To4N8gvhHbxp"
		    },
		    "uri": "spotify:album:0F4wHMlVw7To4N8gvhHbxp"
		  },
		  "available_markets": [
		    "US",
		    "UY"
		  ],
		  "mediaType": "runningMusic",
		  "type": "track",
		  "external_ids": {
		    "isrc": "GBPS81515079"
		  },
		  "uri": "spotify:track:1D1mMb5o97J9LKE2Qoqnmj",
		  "duration_ms": 229173,
		  "explicit": false,
		  "artists": [
		    {
		      "name": "Running Music Workout",
		      "href": "https://api.spotify.com/v1/artists/32skeNmfHjpCa2bb0iiNeN",
		      "id": "32skeNmfHjpCa2bb0iiNeN",
		      "type": "artist",
		      "external_urls": {
		        "spotify": "https://open.spotify.com/artist/32skeNmfHjpCa2bb0iiNeN"
		      },
		      "uri": "spotify:artist:32skeNmfHjpCa2bb0iiNeN"
		    }
		  ],
		  "preview_url": "https://p.scdn.co/mp3-preview/660e4aad9e3f4b6d0c6598a153eaca40f4d1423b",
		  "popularity": 28,
		  "name": "DJ Got Us Fallin' in Love (120 BPM)",
		  "track_number": 7,
		  "href": "https://api.spotify.com/v1/tracks/1D1mMb5o97J9LKE2Qoqnmj",
		  "id": "1D1mMb5o97J9LKE2Qoqnmj",
		  "external_urls": {
		    "spotify": "https://open.spotify.com/track/1D1mMb5o97J9LKE2Qoqnmj"
		  }
		}

## Joke

**GET /joke**  
Returns a random joke from the Internet Chuck Norris Database

*Query parameters:    
 * String firstname
 * String lastname
* Sample output

		{
		  "mediaType": "joke",
		  "id": 131,
		  "categories": [],
		  "joke": "Scotty in Star Trek often says &quot;Ye cannae change the laws of physics.&quot; This is untrue. Chuck Norris can change the laws of physics. With his fists."
		}

## Recipe

**GET /recipe**  
Returns a random recipe from the Edamam food API with search tag "dinner tonight" and that is tagged as "low-fat" diet and contains under 600 calories per serving.

* Sample output

		{
		  "image": "https://www.edamam.com/web-img/357/35757723f7e4286b9809fe2fb0972e98.jpg",
		  "shareAs": "http://www.edamam.com/recipe/dinner-tonight-gallo-pinto-5cb5b01e7e5eff316ef4a8c68b41bddd/dinner+tonight/600-cal/low-fat",
		  "cautions": [],
		  "healthLabels": [
		    "Vegan",
		    "Vegetarian"
		    "Egg-Free"
		  ],
		  "mediaType": "recipe",
		  "label": "Dinner Tonight: Gallo Pinto",
		  "source": "Serious Eats",
		  "calories": 1116.603,
		  "uri": "http://www.edamam.com/ontologies/edamam.owl#recipe_5cb5b01e7e5eff316ef4a8c68b41bddd",
		  "url": "http://www.seriouseats.com/recipes/2009/05/dinner-tonight-gallo-pinto.html",
		  "sourceIcon": "http://www.seriouseats.com/favicon.ico",
		  "totalNutrients": {
		    "VITB6A": {
		      "unit": "mg",
		      "quantity": 1.45257,
		      "label": "Vitamin B6"
		    },
		  },
		  "dietLabels": [
		    "High-Fiber",
		    "Low-Fat"
		  ],
		  "yield": 2,
		  "totalWeight": 692.323495551628,
		  "digest": [
		    {
		      "schemaOrgTag": "carbohydrateContent",
		      "sub": [
		        {
		          "schemaOrgTag": "fiberContent",
		          "total": 37.2979,
		          "unit": "g",
		          "daily": 149.1916,
		          "hasRDI": true,
		          "label": "Fiber",
		          "tag": "FIBTG"
		        },
		        {
		          "schemaOrgTag": "sugarContent",
		          "total": 16.69432,
		          "unit": "g",
		          "daily": 0,
		          "hasRDI": false,
		          "label": "Sugars",
		          "tag": "SUGAR"
		        }
		      ],
		      "total": 191.43335000000002,
		      "unit": "g",
		      "daily": 63.81111666666668,
		      "hasRDI": true,
		      "label": "Carbs",
		      "tag": "CHOCDF"
		    }
		  ],
		  "ingredients": [
		    {
		      "quantity": 1,
		      "measure": "cup",
		      "weight": 158,
		      "text": "1 cup cooked rice",
		      "food": "cooked rice"
		    },
		    {
		      "quantity": 1,
		      "measure": "cup",
		      "weight": 202,
		      "text": "1 cup of canned beans, with liquid",
		      "food": "beans"
		    },
		    {
		      "quantity": 4,
		      "measure": "tbsp",
		      "weight": 64,
		      "text": "4 tablespoons salsa lizano (or worcestershire sauce)",
		      "food": "salsa"
		    }
		  ],
		  "totalDaily": {
		    "VITB6A": {
		      "unit": "%",
		      "quantity": 72.6285,
		      "label": "Vitamin B6"
		    },
		    "ENERC_KCAL": {
		      "unit": "%",
		      "quantity": 55.83015,
		      "label": "Energy"
		    }
		  },
		  "ingredientLines": [
		    "1 cup cooked rice",
		    "1 cup of canned beans, with liquid",
		    "4 tablespoons salsa lizano (or worcestershire sauce)",
		  ]
		}
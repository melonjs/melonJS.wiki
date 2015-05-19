First create your physics data, publish it and add the resulting JSON file to your resources list.

You should have a file looking like this one for example :
````javascript
{ 
		
		"hotdog": [
			
				{
					"density": 2, "friction": 0, "bounce": 0, 
					"filter": { "categoryBits": 1, "maskBits": 65535 },
					"shape": [   6, 30  ,  11, 23  ,  100, 0  ,  104, 10  ,  92, 53  ,  57, 63  ,  32, 63  ,  8, 49  ]
				}  ,
				{
					"density": 2, "friction": 0, "bounce": 0, 
					"filter": { "categoryBits": 1, "maskBits": 65535 },
					"shape": [   123, 24  ,  113, 39  ,  92, 53  ,  104, 10  ,  121, 15  ]
				}  
		]
		
		, 
		"icecream": [
			
				{
					"density": 2, "friction": 0, "bounce": 0, 
					"filter": { "categoryBits": 1, "maskBits": 65535 },
					"shape": [   68, 30  ,  53, 28  ,  65, 14  ]
				}  ,
				{
					"density": 2, "friction": 0, "bounce": 0, 
					"filter": { "categoryBits": 1, "maskBits": 65535 },
					"shape": [   122, 14  ,  101, 36  ,  94, 36  ,  112, 9  ,  123, 5  ]
				}  ,
				{
					"density": 2, "friction": 0, "bounce": 0, 
					"filter": { "categoryBits": 1, "maskBits": 65535 },
					"shape": [   23, 33  ,  53, 28  ,  68, 30  ,  93, 72  ,  67, 84  ,  44, 84  ,  13, 69  ,  4, 45  ]
				}  ,
				{
					"density": 2, "friction": 0, "bounce": 0, 
					"filter": { "categoryBits": 1, "maskBits": 65535 },
					"shape": [   93, 72  ,  94, 36  ,  101, 36  ,  104, 59  ]
				}  ,
				{
					"density": 2, "friction": 0, "bounce": 0, 
					"filter": { "categoryBits": 1, "maskBits": 65535 },
					"shape": [   94, 36  ,  93, 72  ,  68, 30  ]
				}  
		]
}
````
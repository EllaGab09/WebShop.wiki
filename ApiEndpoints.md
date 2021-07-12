# Api End Points

I'm categorising data based on how desirable/important a feature is. **Should** implies it needs to be there for a MVP, **may** is a "nice-to-have-if-we-have-time" feature, one we basically should not look at until the site is functional.

## /product

I think this is a pretty good starting point. By being able to get products we can build a basic routing system and navigate between showing products. Without a shopping cart it's just a gallery, but it's a good start.

### Get

This is for displaying a number of products in a list,
see <https://www.webhallen.com/se/category/15615-Komponenter?page=1&f=attributes%5E637-1-120%2Bmm>  
Note the attributes: **page=1** and **&f=attributes[...]**. These are used to display a filtered list of products, and to decide which products to get from the database. If you scroll down the page number will increase automatically - neat.  
Webbhallen uses categories, we could try to do the same but might be best to leave that as a "would-be-nice" feature for now.

Returns: IEnumerable\<Product>  
Where Product **should** contain:

- Id (number)
- Name (string)
- Price (number)
- ImageUrl (string)

And product **may** contain:

- Rating (number)
- InStock (boolean)

### Get(id: number)

Example <https://www.webhallen.com/se/product/323141-Corsair-H100i-Elite-Capellix-iCUE-RGB-240mm>  
Webhallen's page url displays the name of the product which is more descriptive than just showing an Id. The products still use numerical Id:s though.  
There are quite a lot of nice features at webhallen, but we can start with a basic title, image, and description object.  
You can actually access the product details from your browser's web request log. The product contains quite a lot of data, much of which is kind of specific to selling hardware. This includes brand name, producer, model number, and so on. If we want to make a store for selling mass-produced goods this would work, but if we wanted to make a home-made-pie shop for example this kind of data is redundant.  
For now, we might want to keep it as simple as having a single, larger image of the product and some descriptive text.

Returns: DetailedProduct
Where DetailedProduct **should** contain:

- Id (int)
- Name (string)
- Price (number)
- ImageUrl (string)
- Description (string)
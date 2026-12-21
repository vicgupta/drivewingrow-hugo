---
title: "How to Return Specific Properties with `RETURN`"
date: 2026-01-14T21:14:21-05:00
author: "Kay"
categories:
  - beginners-guide-to-neo4j
  - generative-ai
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Return-Specific-Properties-with-RETURN-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Return-Specific-Properties-with-RETURN-1024x512.jpg"
slug: "how-to-return-specific-properties-with-return"
---
The ability to selectively retrieve data from a database query can significantly improve performance and reduce the amount of data transferred. The `RETURN` clause in {series} allows you to specify precisely which properties you want to retrieve from a query, rather than retrieving the entire object. This targeted data retrieval is crucial for efficient data handling, especially when dealing with large datasets or complex objects.

To leverage the `RETURN` clause, no specific installation steps are required as it is a built-in feature of {series}. Ensure you have a working environment with {series} installed and a database connection established.

Let’s examine how `RETURN` works through a series of examples. We will use a hypothetical `Product` type with properties like `id`, `name`, `description`, `price`, and `category`.

**Example 1: Returning a Single Property**

Suppose you only need the `name` of each product. Using `RETURN`, you can fetch just that:

```series
// Assuming a Product type with id: Int, name: String, description: String, price: Double, category: String

db.Products.find()
  .RETURN(p => p.name)
  .subscribe(names => {
    console.log(names); // Output: An array of strings, each representing a product name
  });
```

In this example, the `RETURN(p => p.name)` clause instructs the database to return only the `name` property of each `Product` object. The result is an array of strings, which is generally more efficient than retrieving the entire product object.

**Example 2: Returning Multiple Properties as an Object**

Sometimes you need a combination of properties. `RETURN` allows you to specify multiple properties which will be returned as an object.

```series
db.Products.find()
  .RETURN(p => ({ name: p.name, price: p.price }))
  .subscribe(productDetails => {
    console.log(productDetails); // Output: An array of objects, each with 'name' and 'price' properties
  });
```

Here, we use an arrow function to return an object containing both `name` and `price` properties for each product. The `productDetails` variable will be an array of objects, where each object contains the product’s name and its price. This demonstrates the ability to shape the returned data structure.

**Example 3: Returning a Calculated Property**

`RETURN` isn’t limited to retrieving existing properties; it can also be used to return calculated values. This can be useful for formatting or deriving new information from the existing data.

```series
db.Products.find()
  .RETURN(p => ({
    displayName: `${p.name} - $${p.price}`,
    productID: p.id
  }))
  .subscribe(displayData => {
    console.log(displayData); // Output: An array of objects, each with 'displayName' (formatted string) and 'productID'
  });
```

This example creates a `displayName` property by concatenating the product’s name and price. The resulting `displayData` will be an array of objects, each containing the formatted display name and the original `productID`.

**Example 4: Filtering with RETURN (Combining with other clauses)**

The `RETURN` clause is powerful when combined with other query clauses like filtering.

```series
db.Products.find({ category: "Electronics" })
  .RETURN(p => ({ name: p.name, price: p.price }))
  .subscribe(electronicsDetails => {
    console.log(electronicsDetails); // Output: Array of objects containing name and price of electronics products
  });
```

This query first filters products to only include those in the "Electronics" category, and then, using `RETURN`, it retrieves only the `name` and `price` properties for those filtered products.

**Example 5: Using RETURN with Aggregations**

`RETURN` can also be used within aggregation pipelines to transform and project data. This allows for complex data manipulation and shaping directly within the database.

```series
db.Products.aggregate([
  {
    $match: { category: "Clothing" }
  },
  {
    $RETURN: p => ({
      productName: p.name,
      discountedPrice: p.price * 0.9 // Apply a 10% discount
    })
  }
])
.subscribe(discountedProducts => {
  console.log(discountedProducts); // Output: Array of objects with discounted product name and price
});
```

This aggregation pipeline first matches documents where the `category` is "Clothing," and then the `$RETURN` stage calculates a `discountedPrice` and returns it along with the `productName`.

By strategically using the `RETURN` clause, you can optimize database queries and retrieve precisely the data you need, leading to improved application performance and reduced resource consumption.

Explore different combinations of `RETURN` with other query clauses to fine-tune your data retrieval process.

// 1. Switch to (or create) the database
use ecommerce

// 2. Drop existing products collection (for clean run)
db.products.drop()

// 3. Insert sample products with nested variants
db.products.insertMany([
  {
    name: "Running Shoes",
    price: 120,
    category: "Footwear",
    variants: [
      { color: "Red", size: "M", stock: 10 },
      { color: "Blue", size: "L", stock: 5 }
    ]
  },
  {
    name: "Leather Boots",
    price: 180,
    category: "Footwear",
    variants: [
      { color: "Black", size: "M", stock: 8 },
      { color: "Brown", size: "L", stock: 3 }
    ]
  },
  {
    name: "Graphic T-Shirt",
    price: 35,
    category: "Apparel",
    variants: [
      { color: "White", size: "S", stock: 15 },
      { color: "Black", size: "M", stock: 12 }
    ]
  }
]);

// 4. Retrieve all products
print("\n🔍 All Products:");
db.products.find().forEach(doc => printjson(doc));

// 5. Filter products by category: Footwear
print("\n🔍 Products in 'Footwear' Category:");
db.products.find({ category: "Footwear" }).forEach(doc => printjson(doc));

// 6. Find products that have a variant with color 'Blue'
print("\n🔍 Products with Variant Color 'Blue':");
db.products.find({ "variants.color": "Blue" }).forEach(doc => printjson(doc));

// 7. Project only product name, variant color and stock
print("\n🔍 Projecting name + variants.color + variants.stock:");
db.products.find(
  {},
  { name: 1, "variants.color": 1, "variants.stock": 1 }
).forEach(doc => printjson(doc));

// 8. Return only the matching variant ('Blue') from products
print("\n🔍 Products with only matching Blue variant:");
db.products.find(
  { "variants.color": "Blue" },
  { name: 1, "variants.$": 1 }
).forEach(doc => printjson(doc));

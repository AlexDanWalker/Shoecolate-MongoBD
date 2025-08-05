# Shoecolate - Base de Datos MongoDB

Este proyecto contiene la estructura y consultas para la base de datos **shoecolate**, que gestiona usuarios, inventario, compras, pagos, facturas y órdenes de una tienda de calzado.

---

## Colecciones

- `users`: Usuarios (clientes y administradores).
- `category`: Categorías de productos.
- `paymentMethods`: Métodos de pago.
- `facture`: Facturas.
- `order`: Órdenes de compra.
- `inventory`: Inventario de productos.
- `purchase`: Compras realizadas.

---

## Creación de colecciones

```js
db.createCollection("users");
db.createCollection("category");
db.createCollection("paymentMethods");
db.createCollection("facture");
db.createCollection("order");
db.createCollection("purchase");
db.createCollection("inventory");
```
---

## Insercion de datos de ejemplo

```js
db.users.insertOne({
  id_User: 1,
  name: "Juan Perez",
  email: "juan.perez@example.com",
  phone: "555-1234",
  password: "123456",
  mailingAddress: "Calle Falsa 123",
  role: "customer"
});

db.users.insertMany([
  {
    id_User: 2,
    name: "Ana Gómez",
    email: "ana.gomez@example.com",
    phone: "555-5678",
    password: "abc123",
    mailingAddress: "Av. Central 456",
    role: "admin"
  },
  {
    id_User: 3,
    name: "Carlos Méndez",
    email: "carlos.m@example.com",
    phone: "555-7890",
    password: "pass789",
    mailingAddress: "Calle Luna 89",
    role: "customer"
  }
]);

db.category.insertMany([
  { id_Category: 1, categoryName: "Calzado deportivo" },
  { id_Category: 2, categoryName: "Sandalias" },
  { id_Category: 3, categoryName: "Botines" }
]);

db.paymentMethods.insertMany([
  { id_Payment: 1, methodName: "Credit card" },
  { id_Payment: 2, methodName: "PayPal" },
  { id_Payment: 3, methodName: "Transferencia bancaria" }
]);

db.inventory.insertMany([
  {
    id_Inventory: 102,
    productName: "Botas de cuero",
    productQuantity: 20,
    productSize: 40,
    brand: "Shoecolate",
    price: 95.00,
    id_Category: 1
  },
  {
    id_Inventory: 103,
    productName: "Sandalias verano",
    productQuantity: 50,
    productSize: 38,
    brand: "Shoecolate",
    price: 45.99,
    id_Category: 2
  }
]);

db.purchase.insertMany([
  {
    id_Purchase: 2,
    purchaseQuantity: 2,
    purchaseAmount: 190.00,
    id_Inventory: 102,
    id_User: 2,
    id_Payment: 2
  },
  {
    id_Purchase: 3,
    purchaseQuantity: 1,
    purchaseAmount: 45.99,
    id_Inventory: 103,
    id_User: 3,
    id_Payment: 3
  }
]);

db.facture.insertMany([
  { id_Facture: 2, id_Purchase: 2, dateFacture: new Date("2025-08-06") },
  { id_Facture: 3, id_Purchase: 3, dateFacture: new Date("2025-08-07") }
]);

db.order.insertMany([
  { id_Order: 2, id_Purchase: 2, state: "enviado" },
  { id_Order: 3, id_Purchase: 3, state: "entregado" }
]);
```
---

## Consultas utiles

## total vendido por categoria

```js
db.purchase.aggregate([
  {
    $lookup: {
      from: "inventory",
      localField: "id_Inventory",
      foreignField: "id_Inventory",
      as: "inventory_info"
    }
  },
  { $unwind: "$inventory_info" },
  {
    $group: {
      _id: "$inventory_info.id_Category",
      totalQuantitySold: { $sum: "$purchaseQuantity" }
    }
  },
  {
    $lookup: {
      from: "category",
      localField: "_id",
      foreignField: "id_Category",
      as: "category_info"
    }
  },
  { $unwind: "$category_info" },
  {
    $project: {
      _id: 0,
      categoryId: "$_id",
      categoryName: "$category_info.categoryName",
      totalQuantitySold: 1
    }
  },
  { $sort: { totalQuantitySold: -1 } }
]);
```
## Resultado esperado:

```js
{
  "totalQuantitySold": 2,
  "categoryId": 1,
  "categoryName": "Calzado deportivo"
}
```
---

## Ejemplo para actualizar inventario tras una compra

```js
const newPurchase = {
  id_Purchase: 4,
  purchaseQuantity: 3,
  purchaseAmount: 120,
  id_Inventory: 101,
  id_User: 1,
  id_Payment: 1
};

db.purchase.insertOne(newPurchase);

db.inventory.updateOne(
  { id_Inventory: newPurchase.id_Inventory },
  { $inc: { productQuantity: -newPurchase.purchaseQuantity } }
);

db.facture.insertOne({
  id_Facture: 4,
  id_Purchase: newPurchase.id_Purchase,
  dateFacture: new Date()
});

db.order.insertOne({
  id_Order: 4,
  id_Purchase: newPurchase.id_Purchase,
  state: "procesing"
});
```
---

¡Gracias por usar Shoecolate!

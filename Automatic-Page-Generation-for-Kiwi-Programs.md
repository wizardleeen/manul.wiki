# Automatic Page Generation for Kiwi Programs

## Objective

To automatically generate web user interfaces for entities and operations defined in a Kiwi program.

## Kiwi Program Code Example
```kotlin
@Label("类目")
enum Category {
	@Label("电子产品")
	ELECTRONICS,
	@Label("服装")
	CLOTHING,
	@Label("其他")
	OTHER

	;
}

@Label("商品")
class Product(
	@Summary
	@Label("名称")
	var name: string,
	@Label("价格")
	var price: string,
	@Label("库存")
	var stock: int,
	@Label("类目")
	var category: Category
) {


	@Label("扣减库存")
	fn reduceStock(@Label("数量") quantity: int) {
		require(stock >= quantity, "库存不足")
		stock -= quantity
	}


}

@Label("订单")
class Order(
	@Label("价格")
	val price
) {

	@Label("子订单")
	class Item(
		@Label("商品")
		val product: Product,
		@Label("数量")
		val quantity: int

	)

}
```


## Generated UI Components

### Object Creation Pages

Forms for instantiating new objects

* UI Mockups:

```
 --------------------------------
| 创建商品                         |
|                                |
| 名称: [ MacBook Pro ]           |
| 价格: [ 14000 ]                 |
| 库存: [ 100 ]                   |
| 类目: [ 电子产品 ]                |
|                                |
|                   <取消>  <提交> |
 --------------------------------
```

```
 --------------------------------
| 创建订单                         |
|                                |
| 价格: [ 22500 ]                 |
|                                |
| 子订单:           <添加>         |
|  ------------------            |
| | 商品: MacBook Pro |           |
| | 数量: 1           |           |
| |      <编辑> <删除> |           |
|  ------------------            |
|                                |
|  ------------------            |
| | 商品: MacBook Air |           |
| | 数量: 1           |           |
| |      <编辑> <删除> |           |
|  ------------------            |
|                   <取消>  <提交> |
 --------------------------------
```

### Object List Pages

Display collections of objects with filtering and pagination

* UI Mockup:
```
 ----------------------------------------------------------------
| 商品                                                            |
|                                                                |
| 名称: [   ]  价格: [   ] - [   ]  库存: [   ] - [   ] 类目: [   ] |
|----------------------------------------------------------------|
|      名称            价格        库存       类目                  |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|   MacBook Pro      14000       100       电子产品               |
|                                         上一页 1,2...100 下一页  |
 ----------------------------------------------------------------
```

### Object Detail Pages

Display the information of a single object instance and provide access to its methods.

* UI Mockup:

```
 --------------------------------
| 商品                            |
|                      <扣减库存>  |
|--------------------------------|
| 名称: MacBook Pro               |
| 价格: 14000                     |
| 库存: 100                       |
| 类目: 电子产品                   |
|                                |
 --------------------------------
```

### Method Invocation Modals

Forms for providing arguments to an object's method.

* UI Mockup:
```
 --------------------------------
| 扣减库存                       x |
|                                |
| 数量: [ 1 ]                     |
|                                |
|                   <取消> <执行>  |
 --------------------------------
```
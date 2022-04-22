**OrderHeader**

[ { "orderId" : "100000",

"orderName" : "Test Order 1" ,

"salesChannelEnumId" : "ScWeb",

"placedDate" : "2022-04-16 13:27:07.024",

"approvedDate" : "2022-04-16 13:27:07.024",

"statusId" : "ORDER_APPROVED",

"currencyUom" : "USD",

"productStoreId" : "OMS_DEFAULT_STORE",

"grandTotal" : "60.0" } ]

### **Queries to insert **
insert into Order_Header(order_Id,order_Name,sales_Channel_Enum_Id,placed_Date,approved_Date,status_Id,created_By, currency_Uom,product_Store_Id, grand_Total) values('100000','Test Order 1','ScWeb','2022-04-16 13:27:07.024','2022-04-16 13:27:07.024','10000','ORDER_APPROVED','admin','USD','9000',60.0,60.0)

**OrderItem**

[ { "orderId" : "100000",

"orderItemSeqId" : "00001",

"orderItemTypeId" : "PRODUCT_ORDER_ITEM",

"productId" : "WG-1111",

"quantity" : "15.0",

"unitPrice" : "59.99",

"itemDescription" : "Micro Chrome Widget",

"statusId" : "ORDER_APPROVED" } ]

### **Query to insert **
insert into Order_Item(order_Id,order_Item_Seq_Id,order_Item_Type_Id,product_Id,quantity,unit_Price,item_Description,status_Id) values('100000','00001','PRODUCT_ORDER_ITEM','WG-1111',15.0,59.99,'Micro Chrome Widget','ORDER_APPROVED')


## Stored Procedures Plan

###  PRODUCTS

**SP_CREATE_PRODUCT**
Inserts a new product into the inventory.

**SP_UPDATE_PRODUCT**
Updates the details of an existing product.

**SP_DEACTIVATE_PRODUCT**
Deactivates a product without deleting it (soft delete).

**SP_GET_ACTIVE_PRODUCTS**
Retrieves all active products for inventory management.

**SP_INCREASE_PRODUCT_STOCK**
Increases the product available stock

### TRANSACTIONS (INCOME / EXPENSE)

**SP_CREATE_TRANSACTION**
Creates a manual income transaction with a custom description. This can be used to register any additional revenue not tied to product sales.

**SP_GET_FINANCIAL_TOTAL_BY_DATE**
Calculates the overall financial balance.

 ### SALES & DETAILS

**SP_CREATE_SALE**
Registers a new sale with its details (header + items).

**SP_GET_SALES_BY_DATE**
Retrieves sales records filtered by date.

**SP_GET_SALE_DETAILS_BY_ID**
Returns the sold products and quantities for a given sale.

**SP_GET_SALES_TOTAL_BY_DATE**
Returns total sales grouped by day and month.

### USER & SETTINGS

**SP_CREATE_USER**
Registers a new user in the system.

**SP_LOGIN_USER**
Authenticates a user via email and password to issue a JWT.

**SP_UPDATE_USER**
Updates the user information

**SP_GET_TIME_ZONES**
Gets the available time zones.

## Errors numbers and codes

| ERROR_ID | ERROR_DESCRIPTION     |
|----------|------------------------|
| 50001        | WRONG_DATA             |
| 50002        | USER_NOT_FOUND         |
| 50003        | PRODUCT_NOT_FOUND      |
| 50004        | INVALID_AMOUNT         |
| 50005        | EMAIL_ALREADY_EXISTS   |
| 50006        | TIMEZONE_NOT_FOUND     |
| 50007        | INVALID_CREDENTIALS    |
| 50008        | INVALID_TYPE  |
| 50009        | INSUFFICIENT_STOCK|

| (CATCH)      | ERROR_SQL              |


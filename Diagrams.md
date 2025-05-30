## Entity Relation Diagram

![E_R-MiniERP_Lite](https://github.com/user-attachments/assets/17b213f7-171f-4324-84b4-958dbbf06ecf)

## Relational Diagram

![Relacional-MiniERP_Lite (1)](https://github.com/user-attachments/assets/fef50161-d0ba-43ae-8424-1852b005038b)

## Tables Composition
### TIME_ZONE_CONFIG
ID_TIME_ZONE_CONFIG: TINYINT — Primary Key, Identity

COUNTRY: NVARCHAR(30) — Country name

TIME_ZONE: NVARCHAR(40) — Timezone name

UTC_OFFSET: CHAR(6) — Time offset format (e.g., -06:00)

### USER
ID_USER: INT — Primary Key, Identity

NAME: NVARCHAR(100) — Full name of the user

EMAIL: VARCHAR(150) — Email address (should be unique)

PASSWORD: NVARCHAR(255) — Hashed password

CURRENCY_CODE: CHAR(3) — Currency ISO code (e.g., USD, CRC)

LANG_CODE: CHAR(2) — Language ISO code (e.g., en, es)

ID_TIME_ZONE_CONFIG: TINYINT — Foreign Key to TIME_ZONE_CONFIG

### PRODUCT
ID_PRODUCT: INT — Primary Key, Identity

NAME: NVARCHAR(100) — Name of the product

STOCK: INT — Current quantity available

PRICE: DECIMAL(18,2) — Price per unit

MIN_STOCK: SMALLINT — Minimum quantity before triggering an alert

IS_ACTIVE: BIT — Indicates if the product is active

UPDATE_AT: DATETIME2(0) — Last updated date and time

ID_USER: INT — Foreign Key to USER

### SALE
ID_SALE: INT — Primary Key, Identity

DATE: DATETIME2(0) — Date and time when the sale was made
AMOUNT: DECIMAL(12,0) - Total amount of the sale

ID_USER: INT — Foreign Key to USER

 ### SALE_DETAIL
ID_SALE_DETAIL: INT — Primary Key, Identity

QUANTITY: SMALLINT — Number of units sold

UNIT_PRICE: DECIMAL(10,2) — Sale price per unit at the time of the sale

ID_PRODUCT: INT — Foreign Key to PRODUCT
ID_SALE: INT — Foreign Key to PRODUCT

### TRANSACTION
ID_TRANSACTION: INT — Primary Key, Identity

TYPE: CHAR(2) — Type of transaction ('In' (Income) or 'Ex' (Expence))

DATE: DATETIME2(0) — Date and time of the transaction

AMOUNT: DECIMAL(10,2) — Amount of the transaction

DESCRIPTION: NVARCHAR(100) — Optional description of the transaction

ID_USER: INT — Foreign Key to USER
# Module reference

Every public function listed here exists in the repository at the time of writing.

## 1 storage.py

The module owns every read and write of the two JSON files.
`load_products` and `save_products` work on `products.json`; `load_orders` and `save_orders` work on `orders.json`. Both pairs go through the private helpers `_load_records` and `_save_records`, which hold the missing-file, invalid-JSON and list checks.

### load_products(path=PRODUCTS_FILE) -> list[Product]

| Item | Detail |
|---|---|
| Input | path: the JSON file to read; defaults to `products.json` |
| Returns | The list of product records; an empty list on the first run, when the file does not exist |
| Raises | `ValueError("<path> contains invalid JSON")` when the file cannot be parsed, and `ValueError("<path> must contain a list of products")` when the content is not a list |
| Side effects | Reads `products.json` but does not modify it |

### save_products(products, path=PRODUCTS_FILE) -> None

| Item | Detail |
|---|---|
| Input | products: the list of records to save; path: the JSON file to write |
| Returns | None |
| Raises | `OSError` from the write, not wrapped |
| Side effects | Writes a temporary file in the same directory, syncs it, then replaces the target file in one step |

### load_orders(path=ORDERS_FILE) -> list[Order]

| Item | Detail |
|---|---|
| Input | path: the JSON file to read; defaults to `orders.json` |
| Returns | The list of order records; an empty list when the file does not exist |
| Raises | `ValueError("<path> contains invalid JSON")` or `ValueError("<path> must contain a list of orders")` |
| Side effects | Reads `orders.json` but does not modify it |

### save_orders(orders, path=ORDERS_FILE) -> None

| Item | Detail |
|---|---|
| Input | orders: the list of records to save; path: the JSON file to write |
| Returns | None |
| Raises | `OSError` from the write, not wrapped |
| Side effects | Writes a temporary file in the same directory, syncs it, then replaces the target file in one step |

## 2 inventory.py

**Convention:** the `valid_*` and `find_*` helpers are pure — they check or look up and return a
value without touching the file. Only `add_product`, `update_product` and `change_stock` write to
`products.json`, and they do so through `save_products`.

### valid_name(name) -> str

| Item | Detail |
|---|---|
| Input | name: the product name entered by the user |
| Returns | The same name with leading and trailing spaces removed |
| Raises | `ValueError("Product name cannot be empty")` if the value is not a string, or is blank after trimming |
| Side effects | None |

### valid_price(price) -> str

| Item | Detail |
|---|---|
| Input | price: any value convertible to a decimal, typically the text the user typed (e.g. `12.50`) |
| Returns | The price as a string with exactly two decimal places, e.g. `"12.50"` |
| Raises | `ValueError("Price must be a valid number")` if it cannot be converted; `ValueError("Price must be zero or greater")` if it is negative or not finite; `ValueError("Price cannot have more than two decimal places")` if it carries

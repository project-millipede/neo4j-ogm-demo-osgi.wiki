## Available Commands

```
product --help
```

Two commands are avaialble **_product:create_** and **_product:create_**

```
SUBSHELL
	product

COMMANDS
    product:create Creates and persists product
    product:delete Delete a persisted product
```

### Create entity

> Command options

```
product:create --help
```

```
DESCRIPTION
        product:create

	Creates and persists product

SYNTAX
        product:create [options]

OPTIONS
        -name, --productName
                Option product name to the command
                (required)
        -units, --unitsInStock
                Option units in stock to the command
        --help
                Display this help message
```

> Example to create a product of name apple with 10 units in stock

```
product:create --productName apple --unitsInStock 10
```

### Delete entity

> Command options

```
product:delete --help
```

```
DESCRIPTION
        product:delete

	Delete a persisted product

SYNTAX
        product:delete [options]

OPTIONS
        -name, --productName
                Option product name to the command
                (required)
        --help
                Display this help message
```

> Example to delete a product of name apple

```
product:delete --productName apple
```

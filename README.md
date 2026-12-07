# Household Inventory Management System

A C++ console-based inventory management project designed to help organize household products, track stock levels and manage item information.

This project is being developed as a hands-on learning exercise in object-oriented programming, software design and defensive programming.

## Current Features

- Create items with a unique ID, name, price, quantity, category and subcategory.
- Store multiple items in an inventory using `std::vector`.
- Detect and reject duplicate item IDs when adding items to the inventory.
- Increase and decrease the quantity of individual items.
- Prevent invalid stock operations, including insufficient stock, negative amounts and non-finite quantities.
- Validate item data during construction using exceptions.
- Support case-insensitive category and subcategory input.
- Reject invalid category and subcategory combinations.
- Validate numeric console input.
- Append individual items to a text file in a human-readable, comma-separated format.

## Project Structure

| Component | Responsibility |
| --- | --- |
| `Item.h` / `Item.cpp` | Item data, encapsulation, constructor validation, getters and stock management. |
| `Inventory.h` / `Inventory.cpp` | Collection of items, insertion, duplicate ID detection and inventory size. |
| `Category.h` / `Category.cpp` | Category enums, string conversions and category pairing rules. |
| `console.h` / `console.cpp` | Console input and input validation. |
| `Utils.h` / `Utils.cpp` | Reusable utility functions. |
| `main.cpp` | Application flow and integration of the components. |

## Example Item Data

Each saved item occupies one line in the text file:

```text
1, Rice, 2.99, 5, Food, Pantry
2, Olives, 3.49, 2, Food, Cans
```

Format: `ID, Name, Price, Quantity, Category, Subcategory`

## C++ Concepts Practiced

- Object-oriented programming and encapsulation
- Constructors, getters and class invariants
- References and const correctness
- STL containers and range-based loops
- Enums and function overloading
- Exception handling and input validation
- File handling
- Separation of concerns
- Manual testing and debugging

## Testing

The project has been manually tested for valid and invalid item construction, stock modifications, insufficient stock, floating-point edge cases, duplicate IDs and inventory size.

## Planned Features

- [ ] Search items by ID or name.
- [ ] Remove and edit items in the inventory.
- [ ] Manage stock through the inventory itself.
- [ ] Sort items by different properties.
- [ ] Calculate the total inventory value.
- [ ] Identify low-stock items.
- [ ] Save and restore the complete inventory across program restarts.
- [ ] Implement a complete interactive console menu.
- [ ] Improve input validation and automate tests.

## Development Status

Work in progress. The core item model and basic inventory collection are implemented. The inventory collection, console interface and file persistence are not yet fully integrated into a complete application.

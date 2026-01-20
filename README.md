# Brew & Bean Coffee Shop - Inventory Management System

## WGU D287 Java Frameworks Project

This application has been customized for **Brew & Bean Coffee Shop**, a specialty coffee shop that sells coffee drinks and manages coffee-related inventory.

---

## Changes Made for Each Requirement

### Part C - Customize HTML User Interface
Customize the HTML user interface for your customer's application. The user interface should include the shop name, the product names, and the names of the parts.

**Changes Made**:
- **File**: `src/main/resources/templates/mainscreen.html`
    - **Line 14**: Changed title from "My Bicycle Shop" to "Brew & Bean Coffee Shop"
    - **Line 19**: Changed main heading from "Shop" to "Brew & Bean Coffee Shop"
    - **Line 35**: Changed "Parts" heading to "Coffee Ingredients"
    - **Line 44**: Changed "Add Inhouse Part" button text to "Add Inhouse Ingredient"
    - **Line 45**: Changed "Add Outsourced Part" button text to "Add Outsourced Ingredient"
    - **Line 67**: Changed "Products" heading to "Coffee Drinks"
    - **Line 81**: Changed "Add Product" button text to "Add Coffee Drink"

### Part D - Add About Page
Add an "About" page to the application to describe your chosen customer's company to web viewers and include navigation to and from the "About" page and the main screen.

**Changes Made**:
- **File**: `src/main/resources/templates/about.html` (NEW FILE)
    - **Lines 1-53**: Created complete about page with company description, hours, and contact information
- **File**: `src/main/resources/templates/mainscreen.html`
    - **Line 21**: Added navigation link to About page (`<a href="/about" class="btn btn-info btn-sm mb-3">About Us</a>`)
- **File**: `src/main/java/com/example/demo/controllers/MainScreenControllerr.java`
    - **Lines 58-61**: Added new mapping for "/about" endpoint with method returning "about" template

### Part E - Sample Inventory
Add a sample inventory appropriate for your chosen store to the application. You should have five parts and five products in your sample inventory and should not overwrite existing data in the database.

**Changes Made**:
- **File**: `src/main/java/com/example/demo/bootstrap/BootStrapData.java`
    - **Lines 76-143**: Added sample inventory data for coffee shop with condition to only add when both parts and products lists are empty
    - **Lines 81-124**: Added 5 parts (Arabica Beans, Milk, Vanilla Syrup, Sugar, Whipped Cream) with prices and inventory levels
    - **Lines 127-140**: Added 5 products (Espresso, Cappuccino, Latte, Mocha, Americano) with prices and inventory levels

### Part F - Buy Now Button
Add a "Buy Now" button to your product list. The button should be next to the buttons that update and delete products, decrement inventory by one, and display success or failure messages.

**Changes Made**:
- **File**: `src/main/resources/templates/mainscreen.html`
    - **Lines 91-92**: Added "Buy Now" button next to Update and Delete buttons with confirmation dialog
    - **Lines 24-32**: Added flash message display for success/error alerts
    - **Line 91**: Fixed URL pattern to match controller mapping: `@{/buyproduct/{id}(id=${tempProduct.id})}`
- **File**: `src/main/java/com/example/demo/controllers/MainScreenControllerr.java`
    - **Lines 63-78**: Added buyProduct method with inventory decrement logic, error handling, and success/failure messages
    - Uses `@PathVariable` for product ID and `RedirectAttributes` for flash messages
- **File**: `src/main/resources/templates/confirmationbuyproduct.html` (NEW FILE)
    - Success confirmation page template (backup option)
- **File**: `src/main/resources/templates/confirmationbuyfailed.html` (NEW FILE)
    - Failure confirmation page template (backup option)

### Part G - Max and Min Inventory
Modify the parts to track maximum and minimum inventory by adding additional fields, updating forms, renaming the database file, and enforcing inventory constraints.

**Changes Made**:
- **File**: `src/main/java/com/example/demo/domain/Part.java`
    - **Lines 32-36**: Added minInv and maxInv fields with @Min validation annotations
    - **Lines 112-126**: Added getters and setters for min/max inventory
    - **Lines 46-78**: Updated constructors to include min/max inventory with default values
- **File**: `src/main/java/com/example/demo/domain/InhousePart.java`
    - **Lines 17-21**: Updated default constructor to initialize min/max values (minInv = 0, maxInv = 100)
- **File**: `src/main/java/com/example/demo/domain/OutsourcedPart.java`
    - **Lines 17-21**: Updated default constructor to initialize min/max values (minInv = 0, maxInv = 100)
- **File**: `src/main/resources/templates/InhousePartForm.html`
    - **Lines 24-28**: Added input fields for minimum and maximum inventory with error handling
- **File**: `src/main/resources/templates/OutsourcedPartForm.html`
    - **Lines 25-29**: Added input fields for minimum and maximum inventory with error handling
- **File**: `src/main/resources/application.properties`
    - **Line 6**: Changed database file name from "data" to "coffeeshop_data"

### Part H - Validation
Add validation for between or at the maximum and minimum fields with error messages for low/high inventory when adding and updating parts and products.

**Changes Made**:
- **File**: `src/main/java/com/example/demo/validators/ValidInventory.java` (NEW FILE)
    - **Lines 13-20**: Created @ValidInventory annotation interface for part validation
- **File**: `src/main/java/com/example/demo/validators/InventoryValidator.java` (NEW FILE)
    - **Lines 15-47**: Created InventoryValidator class with comprehensive validation logic for min/max constraints
    - Validates inventory is between minimum and maximum values
    - Validates minimum is less than maximum
    - Provides detailed error messages for each constraint violation
- **File**: `src/main/java/com/example/demo/validators/ValidEnufParts.java` (NEW FILE)
    - **Lines 8-16**: Created @ValidEnufParts annotation for product validation
- **File**: `src/main/java/com/example/demo/validators/EnufPartsValidator.java` (NEW FILE)
    - **Lines 23-57**: Created validator to ensure product updates don't lower part inventory below minimum
    - Checks associated parts when increasing product inventory
    - Prevents creating products that would violate part minimum inventory constraints
- **File**: `src/main/java/com/example/demo/domain/Part.java`
    - **Line 18**: Added @ValidInventory annotation to enforce min/max inventory constraints
    - **Lines 31-35**: Added minInv and maxInv fields with @Min validation
- **File**: `src/main/java/com/example/demo/domain/Product.java`
    - **Line 19**: Added @ValidEnufParts annotation to validate product inventory changes
- **File**: `src/main/resources/templates/OutsourcedPartForm.html`
    - **Lines 25-29**: Updated min/max inventory fields with proper Bootstrap styling and error display

### Part I - Unit Tests
Add at least two unit tests for the maximum and minimum fields to the PartTest class in the test package.

**Changes Made**:
- **File**: `src/test/java/com/example/demo/domain/PartTest.java`
    - **Lines 160-179**: Added testMinInventoryValidation() method testing minimum inventory validation with multiple scenarios
    - **Lines 182-199**: Added testMaxInventoryValidation() method testing maximum inventory validation with multiple scenarios

---

## Recent Updates & Bug Fixes

### Buy Now Button Implementation & Fixes
- **Fixed 404 Error**: Corrected URL pattern mismatch between HTML template and controller mapping
- **Enhanced User Experience**: Added flash messages for success/failure feedback on main screen
- **Improved Navigation**: Buy Now now redirects to main screen with updated inventory display

### Comprehensive Validation System
- **Part Inventory Validation**: Enforces minimum and maximum inventory constraints for all parts
- **Product-Part Relationship Validation**: Prevents product updates that would violate part minimum inventory requirements
- **Form Integration**: Min/max inventory fields added to both Inhouse and Outsourced part forms with error handling
- **User-Friendly Error Messages**: Clear, descriptive validation messages guide users to correct input

---

## Features Overview

✅ **Customized for Coffee Shop**: Brew & Bean Coffee Shop branding and coffee-themed inventory  
✅ **About Page**: Company information with navigation  
✅ **Sample Inventory**: 5 coffee ingredients and 5 coffee drinks  
✅ **Buy Now Functionality**: One-click purchasing with inventory decrement  
✅ **Inventory Constraints**: Min/max validation for parts and products  
✅ **Error Handling**: Comprehensive validation with user-friendly messages  
✅ **Responsive Design**: Bootstrap-styled interface
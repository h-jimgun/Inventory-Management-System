# Inventory Management System API & CLI

A full-stack Python application built with Flask and a Command Line Interface (CLI) to manage an inventory database. It integrates with the Open Food Facts API to automatically fetch product details using a barcode.

## Features
- **Full CRUD Operations:** Create, Read, Update, and Delete inventory items via a RESTful Flask API.
- **External API Integration:** Fetches real-world product data (name, brand, ingredients) from the Open Food Facts API using a barcode.
- **In-Memory Database:** Uses a Python list (`mock_db`) to simulate persistent storage.
- **CLI Frontend:** A custom Python script (`cli.py`) that allows users to interact with the API directly from the terminal.

## Project Structure
- `app.py`: The Flask backend server containing all the RESTful routes.
- `cli.py`: The command-line interface that sends HTTP requests to the Flask app.
- `test_app.py` : The testing suite built with `pytest` to verify API endpoints.

## Installation & Setup
1. Clone the repository.
2. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install dependencies
  ```bash
  pip install -r requirements.txt
  ```

## How to Run the Application
You must run the server and the CLI in two separate terminal windows.

**Terminal 1 (Starts the Server)**
```bash
python app.py
```

**Terminal 2 (Start the CLI)**
```bash
python cli.py
```
## API Endpoints
The Flask backend provides the following endpoints:
- GET /product - Retrieve a list of all inventory items.
- GET /product/<id> - Retrieve a specific item by its ID.
- POST /product - Add a new item by providing a barcode (e.g., {"barcode": "3017620422003"}).
- PATCH /product/<id> - Update an item's name (e.g., {"name": "New Name"}).
- DELETE /product/<id> - Delete an item from the inventory by its ID.

## CLI Usage Instructions
When you run **python cli.py**, you will be presented with a text menu:

1. **View all items:** Displays all current items in your inventory.
2. **Add a new item by Barcode:** Prompts you for a barcode. It will query the Open Food Facts API and add the product to your inventory.
3. **Update an item's name:** Prompts you for the item's ID and a new name.
4. **Delete an item:** Prompts you for the item's ID and removes it.
5. **Exit:** Closes the application.
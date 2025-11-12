# northwind_app
Python project structure
northwind_app/
├── config.py                    # Database configuration
├── database.py                  # Database connection manager
├── main.py                      # Main application entry point
├── requirements.txt             # Python dependencies
├── models/
│   ├── __init__.py
│   ├── customer.py             # Customer data model
│   ├── product.py              # Product data model
│   ├── order.py                # Order data model
│   ├── shipper.py              # Shipper data model
│   └── inventory.py            # Inventory data model
├── operations/
│   ├── __init__.py
│   ├── add_customer.py         # Feature 1
│   ├── add_order.py            # Feature 2
│   ├── remove_order.py         # Feature 3
│   ├── ship_order.py           # Feature 4
│   └── print_pending_orders.py # Feature 5
├── utils/
│   ├── __init__.py
│   ├── validators.py           # Input validation
│   ├── error_handler.py        # Error handling
│   └── helpers.py              # Helper functions
└── README.txt                   # Project documentation

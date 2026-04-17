# HS-Exchange

A high-performance matching engine written in Haskell with a Python API for trading interactions.

## Project Structure

- `haskell-engine/`: The core matching engine server.
- `python-api/`: Python client library and testing scripts.

---

## 1. Running the Haskell Exchange Server

### Prerequisites
- [Haskell GHC & Cabal](https://www.haskell.org/downloads/) (Recommended via `ghcup`)

### Setup & Run
1. Navigate to the server directory:
   ```bash
   cd haskell-engine
   ```
2. Build the project:
   ```bash
   cabal build
   ```
3. Run the exchange server:
   ```bash
   cabal run
   ```
   The server will start on `http://127.0.0.1:8000`.

---

## 2. Using the Python Trader Client

### Prerequisites
- Python 3.10+

### Setup
1. Navigate to the Python API directory:
   ```bash
   cd python-api
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Basic Usage
You can interact with the exchange using the `TraderClient` class in `traderClient.py`.

```python
from traderClient import TraderClient, Order

# Initialize the client (defaults to http://127.0.0.1:8000)
client = TraderClient()

# Post an order
# side: 'Bid' or 'Ask', volume: int, price: int
order = Order(side='Bid', volume=100, price=50)
client.postOrder(order)

# Post multiple orders
orders = [
    Order(side='Ask', volume=50, price=55),
    Order(side='Ask', volume=50, price=60)
]
client.postOrder(orders)

# Get the current order book state
book = client.getBookState()
print(f"Asks: {book['asks']}")
print(f"Bids: {book['bids']}")

# Get order book as Pandas DataFrames
dfs = client.getBookState(asDataframe=True)
print(dfs['asks'].head())
```

### Running Tests
A simple test script is provided in `tester.py`:
```bash
python tester.py
```

For more intensive testing, see `stressTest.py` and `longStressTest.py`.

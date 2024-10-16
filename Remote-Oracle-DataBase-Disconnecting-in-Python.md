import oracledb

# Define connection parameters
username = 'your_username'
password = 'your_password'
host = 'your_host'  # e.g., '192.168.1.1'
port = '1521'       # Default Oracle port
service_name = 'your_service_name'  # e.g., 'orcl'

# Create the connection string
dsn = oracledb.makedsn(host, port, service_name=service_name)

# Establish the connection
connection = None
cursor = None

try:
    connection = oracledb.connect(user=username, password=password, dsn=dsn)
    print("Connection successful!")

    # Create a cursor
    cursor = connection.cursor()

    # Execute a query
    cursor.execute("SELECT * FROM your_table")

    # Fetch and print the results
    for row in cursor:
        print(row)

except oracledb.DatabaseError as e:
    error, = e.args
    print(f"Database error: {error.code} - {error.message}")

finally:
    # Close the cursor and connection
    if cursor:
        cursor.close()
        print("Cursor closed.")
    if connection:
        connection.close()
        print("Connection closed.")
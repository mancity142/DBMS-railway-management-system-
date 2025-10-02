# DBMS-railway-management-system-


SQL 


mysql> CREATE DATABASE railway_reservation;
Query OK, 1 row affected (0.074 sec)

mysql> SHOW DATABASES;
+---------------------+
| Database            |
+---------------------+
| information_schema  |
| mysql               |
| performance_schema  |
| railway_reservation |
| sakila              |
| sys                 |
| world               |
+---------------------+
7 rows in set (0.042 sec)

mysql> USE railway_reservation;
Database changed
mysql> -- Users table
Query OK, 0 rows affected (0.003 sec)

mysql> CREATE TABLE users (
    ->   user_id INT AUTO_INCREMENT PRIMARY KEY,
    ->   name VARCHAR(100),
    ->   email VARCHAR(150) UNIQUE,
    ->   password VARCHAR(100)
    -> );
Query OK, 0 rows affected (0.508 sec)

mysql>
mysql> -- Trains table
Query OK, 0 rows affected (0.002 sec)

mysql> CREATE TABLE trains (
    ->   train_id INT AUTO_INCREMENT PRIMARY KEY,
    ->   train_name VARCHAR(100),
    ->   source VARCHAR(100),
    ->   destination VARCHAR(100),
    ->   seats INT
    -> );
Query OK, 0 rows affected (0.178 sec)

mysql>
mysql> -- Reservations table
Query OK, 0 rows affected (0.002 sec)

mysql> CREATE TABLE reservations (
    ->   reservation_id INT AUTO_INCREMENT PRIMARY KEY,
    ->   user_id INT,
    ->   train_id INT,
    ->   journey_date DATE,
    ->   status VARCHAR(20) DEFAULT 'BOOKED',
    ->   FOREIGN KEY (user_id) REFERENCES users(user_id),
    ->   FOREIGN KEY (train_id) REFERENCES trains(train_id)
    -> );
Query OK, 0 rows affected (0.321 sec)

mysql> INSERT INTO trains (train_name, source, destination, seats)
    -> VALUES
    -> ('Kerala Express', 'Kochi', 'Delhi', 200),
    -> ('Chennai Express', 'Chennai', 'Bangalore', 150);
Query OK, 2 rows affected (0.055 sec)
Records: 2  Duplicates: 0  Warnings: 0

mysql> select * from trains;
+----------+-----------------+---------+-------------+-------+
| train_id | train_name      | source  | destination | seats |
+----------+-----------------+---------+-------------+-------+
|        1 | Kerala Express  | Kochi   | Delhi       |   200 |
|        2 | Chennai Express | Chennai | Bangalore   |   150 |
+----------+-----------------+---------+-------------+-------+
2 rows in set (0.006 sec)

mysql> SHOW TABLES;
+-------------------------------+
| Tables_in_railway_reservation |
+-------------------------------+
| reservations                  |
| trains                        |
| users                         |
+-------------------------------+
3 rows in set (0.067 sec)

mysql> SELECT * FROM users;
Empty set (0.017 sec)

mysql> SELECT * FROM reservations;
Empty set (0.017 sec)

mysql> INSERT INTO users (name, email, password)
    -> VALUES ('Alan', 'alan@example.com', '1234');
Query OK, 1 row affected (0.043 sec)

mysql> INSERT INTO reservations (user_id, train_id, journey_date)
    -> VALUES (1, 1, '2025-10-05');
Query OK, 1 row affected (0.036 sec)

mysql> SELECT * FROM reservations;
+----------------+---------+----------+--------------+--------+
| reservation_id | user_id | train_id | journey_date | status |
+----------------+---------+----------+--------------+--------+
|              1 |       1 |        1 | 2025-10-05   | BOOKED |
+----------------+---------+----------+--------------+--------+
1 row in set (0.005 sec)

mysql> SELECT * FROM trains;
+----------+-----------------+---------+-------------+-------+
| train_id | train_name      | source  | destination | seats |
+----------+-----------------+---------+-------------+-------+
|        1 | Kerala Express  | Kochi   | Delhi       |   200 |
|        2 | Chennai Express | Chennai | Bangalore   |   150 |
+----------+-----------------+---------+-------------+-------+
2 rows in set (0.006 sec)

mysql> SELECT * FROM users;
+---------+------+------------------+----------+
| user_id | name | email            | password |
+---------+------+------------------+----------+
|       1 | Alan | alan@example.com | 1234     |
+---------+------+------------------+----------+
1 row in set (0.005 sec)

mysql> SELECT * FROM users;
+---------+---------------+----------------------+------------+
| user_id | name          | email                | password   |
+---------+---------------+----------------------+------------+
|       1 | Alan          | alan@example.com     | 1234       |
|       3 | Anand Mathews | analabn@exampled.com | secure1523 |
+---------+---------------+----------------------+------------+
2 rows in set (0.009 sec)

mysql> SELECT * FROM trains;
+----------+-----------------+---------+-------------+-------+
| train_id | train_name      | source  | destination | seats |
+----------+-----------------+---------+-------------+-------+
|        1 | Kerala Express  | Kochi   | Delhi       |   200 |
|        2 | Chennai Express | Chennai | Bangalore   |   150 |
+----------+-----------------+---------+-------------+-------+
2 rows in set (0.005 sec)

mysql> SELECT * FROM reservations;
+----------------+---------+----------+--------------+-----------+
| reservation_id | user_id | train_id | journey_date | status    |
+----------------+---------+----------+--------------+-----------+
|              1 |       1 |        1 | 2025-10-05   | CANCELLED |
|              2 |       1 |        1 | 2025-10-05   | BOOKED    |
+----------------+---------+----------+--------------+-----------+
2 rows in set (0.005 sec)

mysql> create table registered
    -> create table registered;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'create table registered' at line 2
mysql> SELECT * FROM users;
+---------+----------------+-------------------------+---------------------+
| user_id | name           | email                   | password            |
+---------+----------------+-------------------------+---------------------+
|       1 | Alan           | alan@example.com        | 1234                |
|       3 | Anand Mathews  | analabn@exampled.com    | secure1523          |
|       4 | Aravind menon  | binaldinbn@exampled.com | secureification1523 |
+---------+----------------+-------------------------+---------------------+
3 rows in set (0.005 sec)

mysql> CREATE TABLE trains (
    ->     train_no INT PRIMARY KEY,
    ->     train_name VARCHAR(100),
    ->     source VARCHAR(100),
    ->     destination VARCHAR(100),
    ->     total_seats INT
    -> );








    FLASK BACKEND 

    from flask import Flask, request, jsonify
import mysql.connector
from mysql.connector import Error

app = Flask(__name__)

# ----------------------
# Database connection
# ----------------------
def get_db_connection():
    try:
        conn = mysql.connector.connect(
            host="localhost",
            user="root",                # <-- replace with your MySQL username
            password="Clock tower@986",   # <-- replace with your MySQL password
            database="railway_reservation",
            port=3306
        )
        return conn
    except Error as e:
        print("Error connecting to MySQL:", e)
        return None

# ----------------------
# Home route
# ----------------------
@app.route("/")
def home():
    return "🚆 Railway Reservation System is Running!"

# ----------------------
# Register user
# ----------------------
@app.route("/register", methods=["POST"])
def register():
    data = request.json
    name = data.get("name")
    email = data.get("email")
    password = data.get("password")

    if not all([name, email, password]):
        return jsonify({"error": "All fields required"}), 400

    conn = get_db_connection()
    cursor = conn.cursor()
    try:
        cursor.execute(
            "INSERT INTO users (name, email, password) VALUES (%s, %s, %s)",
            (name, email, password)
        )
        conn.commit()
    except mysql.connector.IntegrityError:
        return jsonify({"error": "Email already registered"}), 400
    finally:
        cursor.close()
        conn.close()

    return jsonify({"message": "User registered successfully!"})

# ----------------------
# Search trains
# ----------------------
@app.route("/search", methods=["GET"])
def search_trains():
    source = request.args.get("source")
    destination = request.args.get("destination")

    if not all([source, destination]):
        return jsonify({"error": "Source and destination required"}), 400

    conn = get_db_connection()
    cursor = conn.cursor(dictionary=True)
    cursor.execute(
        "SELECT * FROM trains WHERE source=%s AND destination=%s",
        (source, destination)
    )
    trains = cursor.fetchall()
    cursor.close()
    conn.close()

    return jsonify(trains)

# ----------------------
# Book ticket
# ----------------------
@app.route("/book", methods=["POST"])
def book_ticket():
    data = request.json
    user_id = data.get("user_id")
    train_id = data.get("train_id")
    journey_date = data.get("journey_date")

    if not all([user_id, train_id, journey_date]):
        return jsonify({"error": "All fields required"}), 400

    conn = get_db_connection()
    cursor = conn.cursor()
    # Check seat availability
    cursor.execute("SELECT seats FROM trains WHERE train_id=%s", (train_id,))
    result = cursor.fetchone()
    if not result:
        cursor.close()
        conn.close()
        return jsonify({"error": "Train not found"}), 404

    seats = result[0]
    if seats <= 0:
        cursor.close()
        conn.close()
        return jsonify({"message": "No seats available"})

    # Book ticket
    cursor.execute(
        "INSERT INTO reservations (user_id, train_id, journey_date) VALUES (%s, %s, %s)",
        (user_id, train_id, journey_date)
    )
    cursor.execute(
        "UPDATE trains SET seats = seats - 1 WHERE train_id=%s",
        (train_id,)
    )
    conn.commit()
    cursor.close()
    conn.close()

    return jsonify({"message": "Ticket booked successfully!"})

# ----------------------
# Cancel ticket
# ----------------------
@app.route("/cancel", methods=["POST"])
def cancel_ticket():
    data = request.json
    reservation_id = data.get("reservation_id")

    if not reservation_id:
        return jsonify({"error": "Reservation ID required"}), 400

    conn = get_db_connection()
    cursor = conn.cursor()
    # Check reservation
    cursor.execute(
        "SELECT train_id, status FROM reservations WHERE reservation_id=%s",
        (reservation_id,)
    )
    res = cursor.fetchone()
    if not res or res[1] == "CANCELLED":
        cursor.close()
        conn.close()
        return jsonify({"error": "Reservation not found or already cancelled"}), 404

    train_id = res[0]
    # Cancel reservation
    cursor.execute(
        "UPDATE reservations SET status='CANCELLED' WHERE reservation_id=%s",
        (reservation_id,)
    )
    # Free up seat
    cursor.execute(
        "UPDATE trains SET seats = seats + 1 WHERE train_id=%s",
        (train_id,)
    )
    conn.commit()
    cursor.close()
    conn.close()

    return jsonify({"message": "Ticket cancelled successfully!"})

# ----------------------
# View user reservations
# ----------------------
@app.route("/reservations/<int:user_id>", methods=["GET"])
def view_reservations(user_id):
    conn = get_db_connection()
    cursor = conn.cursor(dictionary=True)
    cursor.execute(
        """SELECT r.reservation_id, r.journey_date, r.status, t.train_name, t.source, t.destination 
           FROM reservations r 
           JOIN trains t ON r.train_id = t.train_id 
           WHERE r.user_id=%s""",
        (user_id,)
    )
    reservations = cursor.fetchall()
    cursor.close()
    conn.close()

    return jsonify(reservations)

# ----------------------
# Run app
# ----------------------
if __name__ == "__main__":
    app.run(debug=True)




    

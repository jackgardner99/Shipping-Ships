```mermaid

sequenceDiagram

participant Client
participant Python
participant JSON_server
participant Database

Client ->> Python: GET request to '/ships'
Python ->> JSON_server: Run do_GET() method
note over JSON_server: Condition check - /ships, /docks, or /haulers
note over JSON_server: Condition check to see if there is a primary key, else return full list
JSON_server ->> Database: GET ships or shipById
Database -->> JSON_server: ships or ship response
JSON_server -->> Client: Ships or ship in JSON format
Client ->> Python: GET request to '/docks'
Python ->> JSON_server: Run do_GET() method
note over JSON_server: Condition check - /ships, /docks, or /haulers
note over JSON_server: Condition check to see if there is a primary key, else return full list
JSON_server ->> Database: GET docks or dockById
Database -->> JSON_server: docks or dock response
JSON_server -->> Client: docks or dock in JSON format
Client ->> Python: GET request to '/haulers'
Python ->> JSON_server: Run do_GET() method
note over JSON_server: Condition check - /ships, /docks, or /haulers
note over JSON_server: Condition check to see if there is a primary key, else return full list
JSON_server ->> Database: GET haulers or haulerById
Database -->> JSON_server: haulers or hauler response
JSON_server -->> Client: haulers or hauler in JSON format


```
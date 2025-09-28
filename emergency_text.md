
# When the server is running, these API endpoints serve as the emergency signal.
The `GET` request gives us the JSON with a boolean and a message and the `POST` request resets the boolean and message values when the emergency has been taken care of.

# Check current emergency status
curl -X GET http://localhost:8080/emergency/status

# Reset emergency state (after handling)  
curl -X POST http://localhost:8080/emergency/reset



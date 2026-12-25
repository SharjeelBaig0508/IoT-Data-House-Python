# IoT Data House

A Flask and MongoDB backend for collecting data from IoT devices.

**Status:** user accounts work through the API. Devices, sensors and streams are modelled in the database but don't have endpoints yet.

## Data model

```mermaid
erDiagram
  USER ||--o{ DEVICE : owns
  DEVICE ||--o{ SENSOR : has
  SENSOR ||--o{ STREAM : records
  DEVICE {
    string name
    string apikey
    enum status "online, offline, deleted"
  }
  SENSOR {
    string name
    enum type "input, output, both"
  }
  STREAM {
    float data
    string unit_of_measure
    datetime createdAt
  }
```

## Endpoints

All paths start with `/api/v1`.

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/user/signup` | Public | Create an account |
| POST | `/user/login` | Public | Get a JWT |
| GET | `/user` | Signed in | Your own account |
| PUT | `/user` | Signed in | Change your name or password |
| DELETE | `/user` | Signed in | Deactivate your account |

Send the token as `Authorization: Bearer <token>`.

### Example

`POST /api/v1/user/login` with an empty body returns `400`:

```json
{
  "message": "Some fields are invalid",
  "errors": {
    "email": ["Missing data for required field."],
    "password": ["Missing data for required field."]
  }
}
```

## How it's built

- **Layers:** views handle routes, controllers hold the logic, schemas validate input with Marshmallow, and models map to MongoDB with MongoEngine.
- **Decorators:** authentication, allowed user types and JSON parsing are reusable decorators.
- **Security:** passwords are hashed with bcrypt, and tokens expire.
- **Logging:** each log line includes the request, with the `password` field masked.

## Run it

You need MongoDB and **Python 3.7 to 3.9**. The pinned PyJWT version doesn't work on Python 3.10 or later.

1. Install the packages with `pip install -r requirements.txt`.
2. Create a `.env` file in the project root:

   ```ini
   DATABASE_URL=mongodb://localhost:27017/iot_data_house
   SECRET_KEY=a-long-random-string
   LOGGER_NAME=iot
   LOGGER_LEVEL=INFO
   LOGIN_EXP=1
   ```

   `LOGIN_EXP` is how long a login lasts, in hours. The app won't start without `LOGGER_LEVEL`.

3. Start it with `python app.py`. It runs at `http://localhost:9010`.

The app starts in Flask's debug mode, so use it for local development only.

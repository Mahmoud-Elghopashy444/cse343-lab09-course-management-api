# CSE343 – Lab 9: Course Management API (Udemy-Style)

**Student:** Mahmoud Mohamed Abdelsadek – 2400669

Backend for managing courses, built with **Express.js**, **Mongoose** and **MongoDB**. The route logic lives in an Express Router.

## Course schema (`models/Course.js`)
| Field | Type | Rules |
|---|---|---|
| title | String | required |
| description | String | required |
| instructor | String | required |
| price | Number | required, ≥ 0 |
| category | String | required, one of Web Development, Design, Marketing, Data Science, Business, IT & Software |
| enrolledStudents | Number | default **0** |
| createdAt / updatedAt | Date | added by `timestamps` |

## Endpoints (`routes/courses.js`, mounted at `/api/courses`)
| Method | Path | Mongoose call | Description |
|---|---|---|---|
| POST | `/api/courses` | `Course.create()` | Create a course |
| GET | `/api/courses` | `Course.find()` | All courses (`?category=`, `?instructor=`, `?sort=price`) |
| GET | `/api/courses/:id` | `Course.findById()` | One course |
| PUT | `/api/courses/:id` | `Course.findByIdAndUpdate()` | Update a course (validators run) |
| PATCH | `/api/courses/:id/enroll` | `$inc` | Enroll one student |
| DELETE | `/api/courses/:id` | `Course.findByIdAndDelete()` | Delete a course |

Errors: `400` for an invalid id or a validation error, `404` when not found.

## Project structure
```
server.js          Express app, middleware, mounts the router
config/db.js       mongoose.connect()
models/Course.js   Course schema and model
routes/courses.js  CRUD routes (express.Router)
seed.js            Inserts sample courses
test-requests.sh   Calls every endpoint with curl
```

## Run
```bash
npm install
cp .env.example .env
npm run seed
npm start
./test-requests.sh
```

On every push, GitHub Actions (`.github/workflows/api-test.yml`) starts a MongoDB container, seeds it, starts the server and tests all endpoints.

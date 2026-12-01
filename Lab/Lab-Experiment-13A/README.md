# Lab Experiment 13A: Mongoose User Management

## Objective and problem
Demonstrate signup, login lookup, and user listing through an Express app backed by MongoDB and a Mongoose model.

## Concepts and tools
Node.js, Express.js, Mongoose, MongoDB, JavaScript, schema/model definition, required/unique fields, document save/find, duplicate-key handling.

## Files
- `server.js` — MongoDB connection, User schema/model, forms, signup/login/list handlers.
- `package.json`, `package-lock.json` — Express/Mongoose dependencies.
- `report.md` — experiment report.

## Setup and run
Run `npm install`, start MongoDB locally at `mongodb://localhost:27017/userdb`, then run `node server.js`. The app listens on port 3000. MongoDB must be running separately.

## Routes and expected output
GET `/` shows forms; POST `/signup` creates a user; POST `/login` looks up a username and compares the password; GET `/users` lists stored users. Output depends on database connectivity. No app execution or automated tests were performed for this documentation update.

## Observations and result
The schema marks username/email required and unique and sets `createdAt` by default. Passwords are stored/compared as plain text and there is no session auth, so this is not production-ready authentication.

## How to Make It (Step by Step)
1. Create `Lab/Lab-Experiment-13A/`, initialize `package.json`, and install `express` and `mongoose`.
2. In `server.js`, enable `express.json()` and `express.urlencoded({ extended: true })` middleware.
3. Connect Mongoose to MongoDB (`mongodb://localhost:27017/userdb`).
4. Define `userSchema` (`username`, `email`, `password`, `createdAt`) with `required` and `unique` constraints, and compile `const User = mongoose.model('User', userSchema)`.
5. Implement routes: `GET /` (HTML signup/login forms), `POST /signup` (create and save `User`), `POST /login` (find user and verify password), and `GET /users` (list stored documents).

## How to Do / Run It (Step by Step)
1. Ensure MongoDB is running locally on `mongodb://localhost:27017`.
2. Install dependencies and start the Express server:
   ```bash
   cd Lab/Lab-Experiment-13A
   npm install
   node server.js
   ```
3. Open `http://localhost:3000/` in a browser.
4. Register a new user via the signup form, log in with the same credentials, and visit `http://localhost:3000/users` to view persisted MongoDB documents.

## Code Snippet
Excerpt from `server.js` showing the Mongoose `User` schema and `/signup` handler:

```javascript
const userSchema = new mongoose.Schema({
  username: { type: String, required: true, unique: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  createdAt: { type: Date, default: Date.now }
});
const User = mongoose.model('User', userSchema);

app.post('/signup', async (req, res) => {
  try {
    const { username, email, password } = req.body;
    const newUser = new User({ username, email, password });
    await newUser.save();
    res.send(`<h2 class="success">User registered successfully!</h2>`);
  } catch (error) {
    if (error.code === 11000) {
      res.send(`<h2 class="error">Error: Username or email already exists</h2>`);
    }
  }
});
```



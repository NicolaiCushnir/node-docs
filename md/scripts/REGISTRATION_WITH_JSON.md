
* Simple registration with JSON. Without database :

```js
const express = require('express');
const fs = require('fs');

const app = express();
const users_file = 'users.json';

app.use(express.json());
app.use(express.urlencoded({ extended: false }));

function load_users() {
  if (!fs.existsSync(users_file)) {
    return [];
  }
  return JSON.parse(fs.readFileSync(users_file, 'utf8'));
}

function save_users(users) {
  fs.writeFileSync(users_file, JSON.stringify(users, null, 2));
}

app.post('/register', function register_user(req, res) {
  const username = req.body.username;
  const password = req.body.password;

  if (!username || !password) {
    return res.status(400).json({ error: 'username and password required' });
  }

  const users = load_users();

  const user_exists = users.find(function find_by_name(user) {
    return user.username === username;
  });

  if (user_exists) {
    return res.status(409).json({ error: 'username already taken' });
  }

  const new_user = {
    id: users.length + 1,
    username: username,
    password: password
  };

  users.push(new_user);
  save_users(users);

  res.status(201).json({ message: 'registered', id: new_user.id });
});

app.listen(3000, function on_start() {
  console.log('http://localhost:3000');
});
```
# Specification:
Complete the implementation of `register` in such a way that it allows a user to register for an account.

Require that a user input a username, implemented a text field whose `name` is `username`. Render an apology if the user’s input is blank or the username already exists.

Require that a user input a password, implemented as a text field whose `name` is `password`, and then that same password again, implemented as a text field whose `name` is `confirmation`. Render an apology if either input is blank or the passwords do not match.

Submit the user’s input via `POST` to `/register`.

`INSERT` the new user into `users`, storing a hash of the user’s password, not the password itself. Hash the user’s password with `generate_password_hash`.

Odds are you’ll want to create a new template (e.g., `register.html`) that’s quite similar to `login.html`.

Once you’ve implemented register correctly, you should be able to register for an account and log in (since login and logout already work)! And you should be able to see your rows via phpLiteAdmin or `sqlite3`.

# Pseudocode:
Display form<br/>
* Borrow from login.html<br/>
> [register.html](https://github.com/thanhxtruong/CS50-Finance/blob/master/finance/templates/register.html) was created based on login.html
* Need to add a pw confirmation field<br/>
* Retrieve form submission data via POST request<br/>
* HTML Template: <input name="name" .../><br/>
* Python route: request.form.get("name")<br/>

Valid password?<br/>
* Make sure fields are NOT blank. Else, return "apology"<br/>
* Make sure pw and combination match. Else, return "apology"<br/>

Add user to database<br/>
* Hash pw using "generate_password_hash"<br/>
* If username is NOT a unique field in the database<br/>
    * db.execute will fail, result = db.execute()<br/>
    * If not result:<br/>
        * return apology()<br/>
* SQL Queries INSERT:<br/>
    * db.execute("INSERT INTO users(username, hash) VALUES(:username, :hash)", username=request.form.get("username"), hash=hash)<br/>
* Log them in
    * Store user ID in session["user_id"]
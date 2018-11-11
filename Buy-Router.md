# Specification:
Complete the implementation of `buy` in such a way that it enables a user to buy stocks.

Require that a user input a stock’s symbol, implemented as a text field whose `name` is `symbol`. Render an apology if the input is blank or the symbol does not exist (as per the return value of `lookup`).

Require that a user input a number of shares, implemented as a text field whose `name` is `shares`. Render an apology if the input is not a positive integer.

Submit the user’s input via `POST` to `/buy`.

Odds are you’ll want to call `lookup` to look up a stock’s current price.

Odds are you’ll want to `SELECT` how much cash the user currently has in `users`.

Add one or more new tables to `finance.db` via which to keep track of the purchase. Store enough information so that you know who bought what at what price and when.

Use appropriate SQLite types.

Define `UNIQUE` indexes on any fields that should be unique.

Define (non-`UNIQUE`) indexes on any fields via which you will search (as via `SELECT` with `WHERE`).

Render an apology, without completing a purchase, if the user cannot afford the number of shares at the current price.

You don’t need to worry about race conditions (or use transactions).

Once you’ve implemented `buy` correctly, you should be able to see users' purchases in your new table(s) via phpLiteAdmin or `sqlite3`.

# Pseudocode:
* Display form<br/>
    * ask for symbol and number of shares
    * check if valid input
    * get stock, number of shares<br/>     
* Add stock to user's portfolio<br/>
    * check if user can afford the stock
        * `SELECT cash from users WHERE id = ##`<br/>
        * if `cash` exceeds the total of `price` x `shares`, then buy the stock and update user's portfolio<br/>
        * new SQL table<br/>
            * who bought what at what price and when<br/>
            * "symbol" and "shares" columns will need to be added to the "users" table for later use in the index.html<br/>
    * buying more of the same stock<br/>
* Update cash<br/> 
    * cash is stored in the "users" table<br/>
    * `UPDATE users SET cash = cash - price*shares WHERE id = ###`<br/>
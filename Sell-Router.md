# Specification:
Complete the implementation of `sell` in such a way that it enables a user to sell shares of a stock (that he or she owns).

Require that a user input a stock’s symbol, implemented as a `select` menu whose `name` is `symbol`. Render an apology if the user fails to select a stock or if (somehow, once submitted) the user does not own any shares of that stock.

Require that a user input a number of shares, implemented as a text field whose `name` is `shares`. Render an apology if the input is not a positive integer or if the user does not own that many shares of the stock.

Submit the user’s input via `POST` to `/sell`.

You don’t need to worry about race conditions (or use transactions).

# Pseudocode:
* Display form<br/>
    * drop-down list of stock symbol for user to select using SELECT<br/>
    * return apology if no symbol is selected or when user does NOT own that stock<br/>
    * text field for user to input number of shares. Return apology if not positive integer or number of stocks is exceeded<br/>
* Submit user's input via POST<br/>
* Remove stock from user's portfolio<br/>
    * DELETE FROM<br/>
      OR<br/>
    * log sale as a negative value<br/>
* update cash<br/>
    * stock is sold at its current price<br/>
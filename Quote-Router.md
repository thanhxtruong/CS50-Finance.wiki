# Specification:
Complete the implementation of quote in such a way that it allows a user to look up a stock’s current price.

* Require that a user input a stock’s symbol, implemented as a text field whose name is symbol.<br/>
* Submit the user’s input via POST to /quote.<br/>
* Odds are you’ll want to create two new templates (e.g., quote.html and quoted.html). When a user visits /quote via GET, render one of those templates, inside of which should be an HTML form that submits to /quote via POST. In response to a POST, quote can render that second template, embedding within it one or more values from lookup.<br/>

# Pseudocode:
* Display form<br/>
    * quote.html<br/>
        * form for stock lookup<br/>
        * form input: symbol the user wants to look up<br/>
* Retrieve stock quote<br/>
    * quote = lookup()<br/>
        * defined in helpers.py<br/>
        * returns a `dict` with `name`, `price`, and `symbol`<br/>
* Display stock quote<br/>
    * another template<br/>
        * ensure stock is valid<br/>
        * else, return apology<br/>
        * passing value from Python to HTML using render_template()<br/>
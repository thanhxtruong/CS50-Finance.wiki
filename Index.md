# Specification:
Complete the implementation of `index` in such a way that it displays an HTML table summarizing, for the user currently logged in, which stocks the user owns, the numbers of shares owned, the current price of each stock, and the total value of each holding (i.e., shares times price). Also display the user’s current cash balance along with a grand total (i.e., stocks' total value plus cash).

# Pseudocode:
* Display:<br/>
    * HTML table with user's portfolio<br/>
        * stocks owned<br/>
        * share owned for each stock<br/>
        * current price for each stock<br/>
        * total value of each holding<br/>
        * use Jinja template:<br/>
          `{% for stocks in stocks %}<br/>
               <p>{{stock.name}}<p><br/>
           {% endfor %}`<br/>
    * user's current cash balance<br/>
    * grand total of cash + stock's total value<br/>
# MCP-server-planning

While completing this assignment, I realized that my newLineItem should have been a PUT operation, not POST, since it creates a new record. I have added a function to update and existing description or amount of an expense to serve as the UPDATE function.

## A. Underlying API

My chosen API is Frankfurter. It covers more than 200 currencies, needs no API key, and returns plain JSON. The MCP server does not call Frankfurter directly. It talks to my Flask Travel Budget API, which calls Frankfurter and adds the budget and expense storage on top. So the chain is: AI model, MCP server, my REST API, Frankfurter. An AI is ideal for this because the functions will be small and clearly defined, which makes them easy for an AI model to choose between. Exchange rates also change daily, so an AI model would be useful for fetching the live data. The server is kept stateless because all the information needed to satisfy a request will be in the request itself, so it doesn't need to hold elements in memory.

## B. MCP capabilities

### Tools
@tool
newBudget - takes totalAmount (float), targetCurrency (str), and baseCurrency (str)
  This function will return a string confirmation with budget ID, base amount, converted amount, and the rate used

getBudget - takes budgetID (int)
  This returns a string of the remaining budget and an expense list

newLineItem - takes budgetID (int), description (str), and amount (float)
  Returns expense ID, new remaining balance, and a warning if you are over budget

editLineItem - takes budgetID (int), itemId (int), description (str), and amount (float)
  This returns an updated expense and a new remaining balance

removeLineItem - takes budgetId (int), and itemID (int)
  Returns what was removed and the refreshed balance.







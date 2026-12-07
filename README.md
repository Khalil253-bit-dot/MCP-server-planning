# MCP-server-planning

While completing this assignment, I realized that my newLineItem should have been a PUT operation, not POST, since it creates a new record. I have added a function to update and existing description or amount of an expense to serve as the UPDATE function.

## A. Underlying API

My chosen API is Frankfurter. It covers more than 200 currencies, needs no API key, and returns plain JSON. The MCP server does not call Frankfurter directly. It talks to my Flask Travel Budget API, which calls Frankfurter and adds the budget and expense storage on top. So the chain is: AI model, MCP server, my REST API, Frankfurter. An AI is ideal for this because the functions will be small and clearly defined, which makes them easy for an AI model to choose between. Exchange rates also change daily, so an AI model would be useful for fetching the live data. The server is kept stateless because all the information needed to satisfy a request will be in the request itself, so it doesn't need to hold elements in memory.

## B. MCP capabilities

### Tools

newBudget - takes totalAmount (float), targetCurrency (str), and baseCurrency (str)
  This function will return a string confirmation with budget ID, base amount, converted amount, and the rate used

@mcp.tool()
async def new_budget(
    total_amount: Annotated[float Field(gt=0, description="Total trip budget in the base (home) currency")],
    target_currency: CurrencyCode,
    base_currency: Annotated[str | None, Field(pattern=r"^[A-Z]{3}$", description="Home currency code. Leave out to use the service default")] = None,
) -> str:

"""Create a travel budget and convert it to the destination currency at today's rate.

    Use this once per trip, before any expenses are logged.
    """

    if base_currency == target_currency:
        raise ToolError(f"base_currency and target_currency are both {target_currency}. Pick a different target currency.")
    currencies = await call_api("GET", "/currencies")
    codes = {c["code"] for c in currencies}
    if target_currency not in codes:
        raise ToolError(f"{target_currency} is not a supported currency. Read currencies://supported for valid codes.")
    payload = {"total_amount": round(total_amount, 2), "target_currency": target_currency}
    if base_currency:
        payload["base_currency"] = base_currency
    data = await call_api("POST", "/budgets", json=payload)
    return (
        f"Budget #{data['id']} created: {data['base_amount']:.2f} {data['base_currency']} = "
        f"{data['exchanged_amount']:.2f} {data['target_currency']} at rate {data['rate']} "
        f"(rate date {data['rate_date']})."
    )

getBudget - takes budgetID (int)
  This returns a string of the remaining budget and an expense list

newLineItem - takes budgetID (int), description (str), and amount (float)
  Returns expense ID, new remaining balance, and a warning if you are over budget

editLineItem - takes budgetID (int), itemId (int), description (str), and amount (float)
  This returns an updated expense and a new remaining balance

removeLineItem - takes budgetId (int), and itemID (int)
  Returns what was removed and the refreshed balance.

### Resources

currencies://supported and budgets:// all are some examples of read-only capabilities in the API. They will map to GET /currencies and GET /budgets and will not need to modify anything to return output. I will use streamable http as the transport.

### Prompts

planTripBudget - Walks the model through gathering the three values for new_budget before calling it.

logExpense - Helps the model pull a clean description and numeric amount out of casual text, then calls new_line_item.

budgetCheckin - Tells the model to read budget://{budget_id} and give a short status: spent, remaining, and whether you are over budget.

# C. Interaction Data Flow

My MCP server will make asynchronous http calls to the Flask API, which will then call Frankfurter. The server will be stateless because every tool will take its inputs as parameters, and they will use no module-level variables. I can also include a stateless_http = true statement so that transport sessions aren't tracked. The SDK will parse and validate JSON against expected values and field constraints. This will catch things like missing fields or negative values. I will have separate functionality in the tools themselves that throw a tool error when it detects things like the base currency not being a valid currency code. The downstream REST API will validate the inputs again for added security.

# D. Prompt Context and Parameter Extraction

Each prompt tells the model what the tool needs, what format each value takes, and what to do when something is missing.




















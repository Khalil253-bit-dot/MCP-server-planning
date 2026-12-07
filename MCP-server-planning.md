# MCP-server-planning

While completing this assignment, I realized that my newLineItem should have been a PUT operation, not POST, since it creates a new record. I have added a function to update and existing description or amount of an expense to serve as the UPDATE function.

## A. Underlying API

My chosen API is Frankfurter. It covers more than 200 currencies, needs no API key, and returns plain JSON. The MCP server does not call Frankfurter directly. It talks to my Flask Travel Budget API, which calls Frankfurter and adds the budget and expense storage on top. So the chain is: AI model, MCP server, my REST API, Frankfurter. An AI is ideal for this because the functions will be small and clearly defined, which makes them easy for an AI model to choose between. Exchange rates also change daily, so an AI model would be useful for fetching the live data. The server is kept stateless because all the information needed to satisfy a request will be in the request itself, so it doesn't need to hold elements in memory.

## B. MCP capabilities

### Tools

newBudget - takes totalAmount (float), targetCurrency (str), and baseCurrency (str)
  This function will return a string confirmation with budget ID, base amount, converted amount, and the rate used

```python
@mcp.tool()

async def new_budget(
    total_amount: Annotated[float Field(gt=0, description="Total trip budget in the base (home) currency")],
    target_currency: CurrencyCode,
    base_currency: Annotated[str | None, Field(pattern=r"^[A-Z]{3}$", description="Home currency code. Leave out to use the service default")] = None,
) -> str:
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
```

getBudget - takes budgetID (int)
  This returns a string of the remaining budget and an expense list

```python
@mcp.tool(annotations=ToolAnnotations(readOnlyHint=True))
async def get_budget(
    budget_id: Annotated[int, Field(ge=1, description="ID of the budget to look up")],
) -> str:
    """Show one budget with its remaining balance and numbered list of expenses."""
    data = await call_api("GET", f"/budgets/{budget_id}")
    cur = data["target_currency"]
    lines = [
        f"Budget #{data['id']}: {data['exchanged_amount']:.2f} {cur} total, "
        f"{data['remaining']:.2f} {cur} remaining."
    ]
    if data["line_items"]:
        lines.append("Expenses:")
        lines += [f"{i['id']}. {i['description']}: {i['amount']:.2f} {cur}" for i in data["line_items"]]
    else:
        lines.append("No expenses recorded yet.")
    if data["over_budget"]:
        lines.append("Warning: this budget is overspent.")
    return "\n".join(lines)

```

newLineItem - takes budgetID (int), description (str), and amount (float)
  Returns expense ID, new remaining balance, and a warning if you are over budget

```python
@mcp.tool()
async def new_line_item(
    budget_id: Annotated[int, Field(ge=1, description="ID of the budget to charge, as shown by get_budget")],
    description: Annotated[str, Field(min_length=1, max_length=120, description="Short label for the expense, e.g. 'ramen'")],
    amount: Annotated[float, Field(gt=0, description="Amount spent in the budget's TARGET currency, not the base currency")],
) -> str:
    """Record one expense against an existing budget and reduce its remaining balance."""

    data = await call_api(
        "POST",
        f"/budgets/{budget_id}/line-items",
        json={"description": description, "amount": round(amount, 2)},
    )
    cur = data["target_currency"]
    text = (
        f"Added expense #{data['item']['id']} '{data['item']['description']}' for "
        f"{data['item']['amount']:.2f} {cur}. Remaining: {data['remaining']:.2f} {cur}."
    )
    if data["over_budget"]:
        text += " Warning: this budget is now overspent."
    return text
```

editLineItem - takes budgetID (int), itemId (int), description (str), and amount (float)
  This returns an updated expense and a new remaining balance
```python

@mcp.tool()
async def edit_line_item(
    budget_id: Annotated[int, Field(ge=1, description="ID of the budget the expense belongs to")],
    item_id: Annotated[int, Field(ge=1, description="ID of the expense to change, as shown by get_budget")],
    description: Annotated[str | None, Field(min_length=1, max_length=120, description="New label for the expense")] = None,
    amount: Annotated[float | None, Field(gt=0, description="New amount in the budget's TARGET currency")] = None,
) -> str:
    """Correct the description or amount of an existing expense and recalculate the balance.

    Send only the fields that change. Use new_line_item for a brand new expense.
    """
    payload = {}
    if description is not None:
        payload["description"] = description
    if amount is not None:
        payload["amount"] = round(amount, 2)
    if not payload:
        raise ToolError("Nothing to update. Provide a new description, a new amount, or both.")
    data = await call_api("PUT", f"/budgets/{budget_id}/line-items/{item_id}", json=payload)
    cur = data["target_currency"]
    text = (
        f"Updated expense #{data['item']['id']}: '{data['item']['description']}', "
        f"{data['item']['amount']:.2f} {cur}. Remaining: {data['remaining']:.2f} {cur}."
    )
    if data["over_budget"]:
        text += " Warning: this budget is overspent."
    return text
```

removeLineItem - takes budgetId (int), and itemID (int)
  Returns what was removed and the refreshed balance.

```python
@mcp.tool(annotations=ToolAnnotations(destructiveHint=True))
async def remove_line_item(
    budget_id: Annotated[int, Field(ge=1, description="ID of the budget the expense belongs to")],
    item_id: Annotated[int, Field(ge=1, description="ID of the expense to remove, as shown by get_budget")],
) -> str:
    """Delete an expense and return its amount to the remaining balance.

    Confirm with the traveler before calling this. The removal cannot be undone.
    """
    data = await call_api("DELETE", f"/budgets/{budget_id}/line-items/{item_id}")
    cur = data["target_currency"]
    return (
        f"Removed expense #{data['removed']['id']} '{data['removed']['description']}' "
        f"({data['removed']['amount']:.2f} {cur}). Remaining: {data['remaining']:.2f} {cur}."
    )
```

### Resources

currencies://supported and budgets:// all are some examples of read-only capabilities in the API. They will map to GET /currencies and GET /budgets and will not need to modify anything to return output. I will use streamable http as the transport.

### Prompts

planTripBudget - Walks the model through gathering the three values for new_budget before calling it.

logExpense - Helps the model pull a clean description and numeric amount out of casual text, then calls new_line_item.

budgetCheckin - Tells the model to read budget://{budget_id} and give a short status: spent, remaining, and whether you are over budget.

# C. Interaction Data Flow

My MCP server will make asynchronous http calls to the Flask API, which will then call Frankfurter. The server will be stateless because every tool will take its inputs as parameters, and they will use no module-level variables. I can also include a stateless_http = true statement so that transport sessions aren't tracked. The SDK will parse and validate JSON against expected values and field constraints. This will catch things like missing fields or negative values. I will have separate functionality in the tools themselves that throw a tool error when it detects things like the base currency not being a valid currency code. The downstream REST API will validate the inputs again for added security.

# D. Prompt Context and Parameter Extraction

Each prompt tells the model what the tool needs, what format each value takes, and what to do when something is missing. For example, I explain to the model in my planTripBudget Prompt that it needs to pull the country code and total amount from the user's response. If either is unclear, clarify it with the user. The other prompts will follow the same logic; allow the user to answer freely and clarify afterwards without making any assumptions.

If the model sends malformed data, the server returns an error message that says three things: what was wrong, what a correct value looks like, and what to do next. For example:

bad input: amount = -50
Message: "amount: Input should be greater than 0. Send the amount as a positive number in the budget's target currency."

Prompts only request information in this server, while tools do the work. Prompts are pure text generators that only take and returns strings. They make no API calls. Only a tool can change data, and I can toggle destructive hints on the tools that are capable of modifying the data.

# E. Technology Stack

- Python 3.11
- MCP Python SDK for its FastMCP class
- FastMCP's streamable http server
- httpx for asynchronous REST calls
- pydantic v2 for field contraints
- Flask for endpoints
- SQLAlchemy
- requests for API calls
- tkinter

# F. Implementation steps

1. Project setup and environment configuration. 

Create the project folder, run uv init, and create the virtual environment. Make sure the extended REST API is running on port 8060 and passes a curl check for every endpoint in the table, including the error cases. The MCP server depends on that API, so it has to be solid first.

2. Write the shared helpers.

Build api_client.py with call_api and explain_http_error. These are small, and every tool depends on them. I will test them with mocked HTTP responses (200, 404, 422, 500, timeout, connection refused) before any tool exists. 

3. Implement the @mcp.tool() functions for the primary data retrieval.

Start with the read-only tools. Then add new_budget and new_line_item, then edit_line_item and remove_line_item. For each tool, write the docstring and Field descriptions first, since the model reads them, then the body. Add the destructiveHint annotation.

4. Define the @mcp.resource() functions. 

Add currencies://supported, budget://all, budget://{budget_id}, and rates://{base}/{quote}. The currency list is the static, 
rarely changing data, so it gets the time-limited cache. The others stay uncached, since budgets change.

5. Create the @mcp.prompt() templates.

Write plan_trip_budget, log_expense, and budget_checkin with the parameter-gathering wording from section d. Confirm that none of them imports the API client.

6. Testing

Use pytest to verify that list calls return expected output over streamable http. Call each tool with good and bad inputs. Then I could connect it to a real model, say Claude, and try using plain text with the server.

7. Final Review

Write a README that lists every tool, resource, and prompt with its parameters and return format, plus the error messages.
















# EJS Tags Demo

An Express app demonstrating various EJS template tags and features including variable output, conditionals, loops, raw HTML rendering, and partial includes.

## What it does
- Renders dynamic content using different EJS tags (`<%= %>`, `<%- %>`, `<% %>`)
- Shows conditional rendering based on whether the current second is even or odd
- Demonstrates looping through arrays in templates
- Includes a reusable footer partial with `<%- include() %>`

## Tech stack
- Node.js + Express (ES modules)
- EJS templating engine

## Setup
1. Install dependencies
   ```bash
   npm install
   ```
2. Run the app
   ```bash
   node index.js   # or nodemon index.js
   ```
3. Visit http://localhost:3000 and refresh to see different outputs

## EJS tags demonstrated

### `<%= %>` - Output with HTML escaping
Displays the variable value with HTML characters escaped (safe for user input).
```ejs
<%= title %>
<%= seconds %>
```

### `<%- %>` - Raw output without escaping
Renders HTML content without escaping (use carefully).
```ejs
<%- htmlContent %>
<%- include("footer.ejs") %>
```

### `<% %>` - Control flow (no output)
JavaScript logic like conditionals and loops.
```ejs
<% if (seconds % 2 === 0) { %>
  <!-- content here -->
<% } else { %>
  <!-- alternative content -->
<% } %>

<% items.forEach((fruit) => { %>
  <li><%= fruit %></li>
<% }); %>
```

## How it works
- `GET /` passes a data object to `index.ejs` containing:
  - `title` - page title
  - `seconds` - current second (0-59)
  - `items` - array of fruit names
  - `htmlContent` - HTML string to render
- The template conditionally shows the items list if the second is even, otherwise displays "No items to display"
- A footer partial is included at the bottom

## Files
- `index.js` - main server with route and data
- `views/index.ejs` - main template demonstrating all EJS tag types
- `views/footer.ejs` - reusable footer partial

## Notes
- Default port is `3000`; change the `port` constant in `index.js` if needed
- Refresh the page to see the second value change and toggle between list/no-list display

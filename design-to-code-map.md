# Design-to-code map

| Design annotation | HTML/CSS decision | What still belongs to later PHP/SQL |
|---|---|---|
|Top header bar with brand name and 3 links  | used <header> with flexbox layout (justify-content: space-between) and wrapped links in <nav> | Dynamically highlighting the active link and showing logged-in user status |
| "Back my plans" Navigation link | placed and anchor tag (<a>) above the <h1> to establish clear hierarchy | routing back to the user's dynamic plan dashboard URL |
| Error Banner at top of form card | styled .error-summary with a 3px solid --error border and role="alert" for screen readers | server-side form validation in PHP to catch empty or invalid inputs on submit |
| text input with helper description | paired <label for =""> with <input> and linked the .hint paragraph via aria-describedby | sanitising user strings (htmlspecialchars) and inserting into a plans SQL tabel |
| primary "save plan" CTA and "cancel" link | used <button type="submit"> styled with --teal alongside a standard <a> tag inside .actions | handling the POST request, writing to the database and redircting with a success message |
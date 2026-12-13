# Remediation Recommendations

Illustrative fixes for each finding in `vulnerability-report.md`. Code shown is representative of the pattern, not a verified patch applied to this specific codebase.

## 1. Password hash in JWT (A02)

**Vulnerable (conceptual):**
```js
const token = jwt.sign({ data: user }, secretKey) // user includes password hash
```

**Safer:**
```js
const { password, ...safeUser } = user
const token = jwt.sign({ data: safeUser }, secretKey)
```
Also: hash passwords with Argon2id or bcrypt instead of MD5.

---

## 2. SQL injection in login (A03 / A07)

**Vulnerable:**
```js
db.query(`SELECT * FROM Users WHERE email = '${email}' AND password = '${hash}'`)
```

**Safer:**
```js
db.query('SELECT * FROM Users WHERE email = ? AND password = ?', {
  replacements: [email, hash]
})
```

---

## 3. DOM-based XSS in search (A03)

**Vulnerable:**
```ts
this.searchValue = this.sanitizer.bypassSecurityTrustHtml(query)
```

**Safer:**
```ts
this.searchValue = query
```
```html
<span>{{ searchValue }}</span>
```
Also add a Content Security Policy header to limit script execution even if an injection slips through.

---

## 4. Broken access control on basket (A01)

**Vulnerable:**
```js
Basket.findByPk(req.params.id)
```

**Safer:**
```js
Basket.findOne({
  where: { id: req.params.id, UserId: req.user.id }
})
```
If no matching record is found, return `403 Forbidden`, not the data.

---

## General principles applied
- **Never trust client input** — validate and authorize on the server for every request.
- **Least privilege in tokens** — store only what's needed to identify the user, nothing sensitive.
- **Parameterize all queries** — never build SQL via string concatenation.
- **Escape output by default** — treat all user input as data, never as HTML/JS, unless explicitly and carefully sanitized.

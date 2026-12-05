# Injection Attacks and Secure Input Handling

## Learning Objectives
- Explain injection as a failure to separate data from instructions.
- Understand SQL, NoSQL, command, and template injection.
- Use parameterized queries and safe APIs.
- Distinguish validation, normalization, encoding, sanitization, and authorization.
- Design safe file, path, URL, and structured-data handling.

## 1. Injection Fundamentals

Injection occurs when untrusted data is interpreted as part of a command, query, expression, or program rather than as data. The recurring root cause is mixing data with executable syntax.

Examples include SQL injection, NoSQL injection, OS command injection, and server-side template injection. The primary defense is to use APIs that preserve the boundary between instructions and values, then apply validation and least privilege as additional layers.

## 2. SQL Injection

### 2.1 Vulnerable Query Construction

~~~ts
// Vulnerable: user input changes SQL syntax
const sql =
  "SELECT id, email FROM users WHERE email = '" +
  req.body.email +
  "'";
const result = await db.query(sql);
~~~

The query is assembled as one SQL string. Special input can alter its structure and intended predicate.

### 2.2 Parameterized Queries

~~~ts
// Safer: query structure and value are sent separately
const result = await db.query(
  "SELECT id, email FROM users WHERE email = $1",
  [req.body.email]
);
~~~

The database driver binds the value as data rather than parsing it as SQL syntax.

For dynamic identifiers such as column names, ordinary value parameters generally cannot be used. Map client choices to fixed application-controlled values:

~~~ts
const sortColumns = {
  createdAt: "created_at",
  email: "email",
} as const;

const column =
  sortColumns[req.query.sort as keyof typeof sortColumns] ??
  "created_at";

const direction = req.query.direction === "asc" ? "ASC" : "DESC";

const rows = await db.query(
  "SELECT id, email FROM users ORDER BY " + column + " " + direction
);
~~~

Only application-defined SQL fragments are interpolated. User input selects from a finite allow-list.

## 3. NoSQL Injection

NoSQL databases may accept structured query objects. If an application passes untrusted JSON directly into a query, the caller may influence operators or query shape.

Risky:

~~~ts
// Risky: request object becomes a database filter
const user = await users.findOne(req.body);
~~~

Safer: validate expected primitive fields and construct the query explicitly.

~~~ts
const email = parseEmail(req.body.email);
const user = await users.findOne({ email });
~~~

Do not accept arbitrary client-supplied query operators, filters, projections, or aggregation stages unless a carefully constrained query language is an explicit product feature.

## 4. OS Command Injection

Command injection occurs when untrusted input changes the command interpreted by a shell or operating system.

Avoid shell command strings where a library or direct API can perform the task. If a subprocess is necessary, prefer an argument array with shell execution disabled, validate every argument, and constrain executable paths.

~~~ts
import { spawn } from "node:child_process";

const child = spawn(
  "/usr/bin/convert",
  ["--", validatedInputPath, validatedOutputPath],
  { shell: false, stdio: "pipe" }
);
~~~

This is illustrative. Validate that paths remain within approved directories, avoid user-controlled executable names, impose time and resource limits, and handle process errors. shell:false reduces shell parsing risk but does not make arbitrary arguments safe for the target program.

## 5. Server-Side Template Injection

Template injection occurs when untrusted input is compiled or evaluated as template syntax rather than inserted as data into a fixed template.

Safer design:
- Keep templates under application control.
- Pass user values as data variables.
- Avoid compiling user-supplied templates unless it is a deliberate, sandboxed feature.
- Use a restrictive execution environment and resource limits for user-authored templates.
- Do not assume HTML escaping prevents server-side expression evaluation.

## 6. Validation, Normalization, Encoding, Sanitization, Authorization

| Operation | Purpose | Example |
|---|---|---|
| Validation | Check expected constraints | Email has expected shape and length |
| Normalization | Convert equivalent representations | Normalize hostname before allow-list check |
| Encoding | Represent data safely for an output context | HTML text encoding |
| Parameterization | Separate query structure from values | SQL bind parameters |
| Sanitization | Remove or transform disallowed active content | Rich-text HTML sanitizer |
| Authorization | Decide whether actor may perform operation | User may update this invoice |

A valid input can still be unauthorized. Normalized data can still be malicious. HTML encoding does not make a value safe for SQL or shell use.

## 7. Schema-Based Validation

Validate request shape at the API boundary. Use explicit allow-lists, types, bounds, and business constraints.

~~~ts
import { z } from "zod";

const CreateProductSchema = z.object({
  name: z.string().trim().min(1).max(120),
  priceInCents: z.number().int().min(0).max(10_000_000),
  categoryId: z.string().uuid(),
}).strict();

const parsed = CreateProductSchema.safeParse(req.body);

if (!parsed.success) {
  return res.status(400).json({ error: "Invalid request" });
}

const product = await createProduct(parsed.data);
~~~

A strict schema can reject unexpected fields such as isAdmin or tenantId. Choose unknown-field behavior intentionally and keep schemas aligned with business rules.

## 8. File and Path Handling

File uploads and path operations introduce traversal and content risks.

- Generate storage names server-side; do not trust the supplied filename as a path.
- Restrict size and accepted formats.
- Inspect actual content where appropriate; MIME type and extension alone are not proof.
- Store uploads outside executable web roots.
- Use a dedicated storage identity with narrow permissions.
- Resolve paths and verify they remain within an approved directory.
- Process risky formats in isolated workers with resource limits.
- Apply authorization to upload and download operations.

## 9. URL and Redirect Validation

If a feature accepts a URL, decide whether it needs a relative application path, an absolute URL from a fixed destination set, or a URL that the server will fetch. These have different risk profiles.

For redirects, prefer named destinations or relative paths. If absolute URLs are required, parse them and compare scheme, hostname, and port against an explicit allow-list. Avoid substring checks. Server-side URL fetching creates SSRF risk, covered in Chapter 08.

## 10. Least Privilege and Database Safety

Parameterized queries prevent a class of SQL injection, but the database account should still have only required permissions.

- Use separate runtime and migration identities.
- Avoid running the application as database owner or superuser.
- Restrict access to required schemas and operations.
- Use transactions for multi-step state changes.
- Keep drivers and servers patched.
- Do not expose detailed SQL errors to clients.
- Monitor unusual query volume and privilege errors.

## 11. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Escape quotes manually for SQL | Escaping is driver- and encoding-sensitive | Parameterized queries |
| Interpolate user-controlled identifiers | Identifiers may not support bind parameters | Allow-list identifiers |
| Validate only in browser | Requests bypass the UI | Validate on server |
| Pass arbitrary JSON to NoSQL query | Client controls query shape | Build query from validated primitives |
| Use shell strings for convenience | Shell syntax can alter execution | Direct APIs or safe argument arrays |
| Trust file extensions | Extension does not prove content safety | Generated names and content inspection |
| Treat validation as authorization | Valid values can target another user's data | Check ownership and permissions |

## 12. Interview Questions and Answers

### Q1. What is injection?
Untrusted input is interpreted as part of a command or expression. It results from mixing data with executable syntax. Parameterized APIs and strict data boundaries are primary defenses.

### Q2. Why are parameterized queries effective?
They send query structure separately from values. The driver binds values as data, preventing them from changing query structure.

### Q3. Can SQL parameters be used for table or column names?
Usually not as ordinary value parameters. Select identifiers from a fixed allow-list and insert only application-controlled constants.

### Q4. Is input validation enough to prevent SQL injection?
No. Validation constrains accepted input but does not reliably preserve SQL syntax boundaries. Parameterization is primary; validation adds correctness and business constraints.

### Q5. What is NoSQL injection?
Manipulation of a structured query through attacker-controlled operators or query shape. Build queries from validated primitives rather than passing arbitrary request objects.

### Q6. How do you reduce command injection risk in Node.js?
Avoid shell execution. Use direct libraries or spawn a fixed executable with an argument array and shell:false. Validate arguments and paths, restrict permissions, and impose resource limits.

### Q7. Validation vs sanitization?
Validation accepts or rejects data based on constraints. Sanitization transforms data to remove or constrain unwanted content. Neither replaces parameterization or authorization.

### Q8. Why are allow-lists preferable to block-lists?
Block-lists try to enumerate dangerous forms and are bypassable when syntax has many variants. Allow-lists define supported values and reject the rest.

### Q9. How should dynamic sorting be implemented?
Map client sort keys to known database columns and constrain direction to ASC or DESC. Never concatenate arbitrary client strings into SQL.

### Q10. Does shell:false make every subprocess safe?
No. The target executable still interprets arguments. Validate them, use a fixed executable, constrain paths and permissions, and understand the program's option syntax.

### Q11. How should uploaded files be handled?
Apply authorization, size limits, generated storage names, content validation, private storage, isolated processing, and safe download behavior.

### Q12. How would you investigate suspected injection?
Trace untrusted data to the interpreter or sink, identify how command structure is built, reproduce only in an authorized environment, replace string construction with safe APIs, add regression tests, and assess impact.

## 13. Practical Exercises

1. Convert a string-concatenated SQL query into a parameterized query.
2. Implement safe dynamic sorting with an allow-list.
3. Replace an arbitrary NoSQL filter endpoint with a strict request schema.
4. Refactor a subprocess call to use a fixed executable and validated argument array.
5. Design a secure upload pipeline and identify trust boundaries, permissions, and resource limits.

## 14. Key Takeaways

- Injection is a failure to separate data from instructions.
- Parameterized queries are the primary defense for SQL values.
- Dynamic identifiers and structured query features need allow-lists.
- Shell-free execution reduces risk but does not eliminate argument hazards.
- Validation, normalization, encoding, sanitization, and authorization are different controls.
- File and URL handling need explicit policies and resource boundaries.
- Least privilege limits impact when defects remain.

## 15. Further Reading

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html)
- [Node.js child_process documentation](https://nodejs.org/api/child_process.html)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)

---

**Next:** Chapter 06 — Authentication, Authorization and Session Security.

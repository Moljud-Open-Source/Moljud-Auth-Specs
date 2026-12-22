# Moljud Auth Standard — v0.1.0

How every Moljud application identifies people and decides what they may do.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** in
this document are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. The rule

1. Everyone signs in through
   [Chancela](https://github.com/Moljud-Open-Source/Chancela), the
   organization's user directory. An application keeps no users of its own.
2. The **root** and the **administrators** of Chancela may do everything.
3. Anyone else may do what two props of the application say:
   - **`readAll`**: read everything;
   - **`writeAll`**: read and write everything.
4. Without any of these, a person has no access.

| In Chancela, the person is | Read | Write |
|---|---|---|
| root or administrator (`root` or `admin` is `true`) | everything | everything |
| `writeAll` is `true` | everything | everything |
| `readAll` is `true` | everything | nothing |
| none of the above | nothing | nothing |

There are no other levels. Section 4 says what "everything" means.

## 2. Scope

This standard applies to every application that has something to protect. It does
not apply to:

- **Chancela itself.** It is the directory: only its administrators and its root
  manage users, grant props, and register applications.
- **Libraries, templates, and specifications** that identify nobody.

## 3. Identifying the person

### 3.1. Configuration

| Secret | Value |
|---|---|
| `CHANCELA_URL` | The address of the Chancela installation. HTTPS, except on `localhost`. |
| `CHANCELA_API_KEY` | The credential (`chk_…`) of this application in Chancela. |

- The credential MUST stay on the server. It MUST NOT reach a browser, a log, or
  the repository.
- An application MUST NOT have passwords, a sign-in page, or administrators of
  its own, and MUST NOT name privileged people in its code or configuration.

### 3.2. The two ways in

| Who | Sends | The application asks Chancela |
|---|---|---|
| A browser | the `chancela_app_session` cookie, or a one-time `chancela_code` | `POST /api/v1/sessions/resolve` |
| A script or an agent | `Authorization: Bearer cht_…`, a personal API token | `POST /api/v1/tokens/resolve` |

Both answers bring the same fields: `valid`, `email`, `admin`, `root`, and
`props`. A personal token is worth exactly what its owner may do.

- An application MUST support browsers if it has pages, and personal tokens if it
  has an API meant for scripts.
- A request with an `Authorization` header MUST be judged by that header alone. A
  bad token MUST NOT fall back to the cookie.
- An application MUST NOT accept a `chk_` credential from a caller.
- The sign-in flow is the one in Chancela's
  [signin.md](https://github.com/Moljud-Open-Source/Chancela/blob/main/docs/signin.md).
  A `chancela_code` MUST be accepted only in the browser that asked for it, by
  comparing a random value in the return address with a cookie set before leaving.

### 3.3. Asking every time

- The application MUST ask Chancela on every request that needs a person, and
  SHOULD NOT cache the answer. Signing out, being deactivated, or losing a prop
  then takes effect at once.
- If Chancela cannot be asked, or answers something unexpected, access MUST be
  refused.

## 4. Deciding what the person may do

### 4.1. The decision

```ts
type Access = { read: boolean; write: boolean };

/** `answer` is what Chancela said about the person, or null when nobody is identified. */
function accessOf(answer: any): Access {
  if (answer?.valid !== true) return { read: false, write: false };
  const write = answer.admin === true || answer.root === true || answer.props?.writeAll === true;
  return { read: write || answer.props?.readAll === true, write };
}
```

- Only the boolean `true` grants. `"true"`, `1`, and a missing value do not.
- The server MUST decide on every route. Hiding a button is not a permission.
- Nothing else grants or removes access: not another prop, not the e-mail or its
  domain, not who created the record.

### 4.2. What "everything" means

**Read** is any operation that shows data without changing it. It includes lists,
reports, exports, previews, settings, and history.

**Write** is any operation that changes data or has an effect outside the
application. It includes creating, editing, deleting, importing, approving,
changing settings, and sending a message.

- `readAll` MUST open every read, and MUST NOT open any write.
- `writeAll` MUST open every read and every write. An application MUST NOT keep an
  operation, such as deleting or changing settings, for administrators only.

`writeAll` gives power over the application's data, not over who has access.
Granting `readAll` and `writeAll` is done by an administrator in Chancela, and an
application MUST NOT write these two props.

### 4.3. What is not a permission

These limits are allowed, because they do not depend on the person's level:

- **Business rules that apply to everyone**, administrators included. Example:
  nothing can be changed in a closed month until it is reopened.
- **Secret values that nobody reads back.** A stored key MAY be hidden from
  everyone. That the key exists, and its history, are ordinary reads.
- **Personal items**, such as a person's saved searches. They MAY be visible only
  to their owner, and MAY be available to anyone signed in.

### 4.4. Public content

An application MAY publish part of its content to anyone, such as a site or a
public folder. It MUST document what is public. Everything else follows this
standard, and public content MUST be read-only for whoever has no `writeAll`.
Endpoints meant for visitors, such as a contact form or a chat, MAY accept their
input.

## 5. The schema in Chancela

The application MUST define its two props itself, by sending this document to
`PUT /api/v1/schema` before it first asks about a person:

```json
{
  "type": "object",
  "properties": {
    "readAll": {
      "type": "boolean",
      "default": false,
      "description": "Reads everything.",
      "x-chancela-selfVisible": true
    },
    "writeAll": {
      "type": "boolean",
      "default": false,
      "description": "Reads and writes everything.",
      "x-chancela-selfVisible": true
    }
  }
}
```

- The names, the type, and the default MUST be these. The description SHOULD say
  what the prop gives in that application, in its language.
- The application MAY add props that are not permissions, such as `department`.
  The document replaces the whole schema, so it MUST always be sent complete: a
  prop left out is deleted with its values.
- A failure to send the schema MUST NOT stop the sign-in. The application SHOULD
  try again on the next request.

## 6. Answers

| Situation | Status |
|---|---|
| Nobody is identified: no credential, or one that is invalid, expired, or revoked | `401`, or a redirect to the sign-in on a page |
| The person is identified but may not do this | `403` |
| Chancela is not configured, refused the application, or did not answer | `503` |

- A `403` SHOULD say which prop is missing and that a Chancela administrator
  grants it.
- A `503` MAY name the missing setting. It MUST NOT show its value.
- An application that accepts the cookie MUST refuse writes that come from another
  origin, with `403`.

## 7. Checklist

An application conforms when all of these are true:

- [ ] It has no users, passwords, or administrators of its own.
- [ ] Every protected route asks Chancela and decides on the server.
- [ ] `admin` and `root` each open everything, with no prop ticked.
- [ ] `writeAll` alone opens every read and every write.
- [ ] `readAll` alone opens every read and is refused with `403` on every write.
- [ ] A person with neither gets `403`, except for public content and personal items.
- [ ] `"true"` and `1` in a prop grant nothing.
- [ ] A bad `Authorization` header gets `401`, even with a valid cookie.
- [ ] With Chancela down, protected routes answer `503`.
- [ ] It sends its own schema, with `readAll` and `writeAll`.
- [ ] Its documentation says what is public, if anything is.

These SHOULD be automated tests in each application.

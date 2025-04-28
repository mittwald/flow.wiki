## Frontend Variants in mStudio

In mStudio, there are two main ways to implement a frontend for your extensions:

### External Frontend

- **How it works**: Opens in a new tab or window.
- **Technology and design**: You have complete freedom to choose any technology stack and design your extension however you like.
- **When to use it**: Ideal if you need full control over your extension’s design and behavior.

External frontends operate independently from mStudio by calling an external service. This approach is perfect if you don't need deep integration with the mStudio environment.

### Embedded Frontend via Frontend Fragments

- **How it works**: Your extension is embedded directly inside mStudio using an iFrame.
- **Technology and design**: You build using the same UI components as mStudio, creating a seamless user experience.
- **When to use it**: Best suited when you want tight integration into mStudio while maintaining a consistent look and feel.

### Benefits of Embedded Frontends

- Provides a consistent and user-friendly interface by reusing mStudio’s UI components.
- Leverages predefined "attachment points" (called "Frontend Fragments") to integrate your extension into the mStudio interface.
- Creates a seamless experience for users without switching between different systems.


## Building a New Extension with Frontend Fragments

Follow these steps to build an extension that uses Frontend Fragments:

### 1. Select and Configure a Fragment

- **Pick a fragment** from the list of available integration points, such as the project menu or a customer detail view.
- Set up the selected fragment according to the [Storing Frontend Fragments in Your Extension](#storing-frontend-fragments-in-your-extension) guide.

### 2. Set Up Local Development

- During development, you can point your fragment’s URL to `http://localhost:3000`.  
This lets you build and test your extension locally before deploying it live.
- A more streamlined development environment for Frontend Fragments is coming soon to make the process even easier.

### 3. Build Your Frontend

- Use `@mittwald/flow-remote-react-components` to develop your frontend.
- For full documentation, visit: [https://mittwald.github.io/flow/](https://mittwald.github.io/flow/).

> **Note**: A detailed guide on known limitations and caveats when using Remote Components will be published soon. It will include important tips and best practices.



## Connecting Your Own Backend

### When Do You Need a Backend?

Adding your own backend makes sense if you:

- Want to persist data (e.g., user settings, logs, or other stored information),
- Need to interact with the **mittwald API** (e.g., fetch project or customer data),
- Require server-side logic or external integrations (e.g., data processing, providing custom APIs).

Having a backend gives you full flexibility to define server-side processes, manage sessions, or build complex business logic.



## Session Handling with Ext Bridge

Because embedded frontends run inside an iFrame, browser restrictions can make cookie handling difficult.

To solve this, you can use `@mittwald/ext-bridge` to securely share a session token between mStudio, your frontend, and your backend — keeping the session intact. Your backend can then verify the session token to authenticate requests.

### Installation

```sh
npm add @mittwald/ext-bridge
```

### How It Works

1. Your frontend creates a session token before every backend request.  
   **Note**: Session tokens expire quickly — generate a fresh token for _each_ request.
2. Your backend verifies the token.
3. Your backend (optionally) uses information like `userId` for authentication.
4. (Optional) Your backend creates an access token to interact with the [mittwald API](https://developer.mittwald.de/de/docs/v2/reference/).



### Frontend Implementation

#### `getSessionToken()`

Use `getSessionToken()` to generate a session token.

**Important:**

- Server-Side Rendering (SSR) is not supported — the function must be called client-side.

Example:

```javascript
import { getSessionToken } from "@mittwald/ext-bridge/browser";

const token = await getSessionToken();
```


#### Example: Axios Interceptors

Since tokens are short-lived, it’s recommended to use an HTTP client middleware or interceptor to attach a fresh token to each request automatically.

Example using Axios:

```javascript
import { getSessionToken } from "@mittwald/ext-bridge/browser";

axios.interceptors.request.use(async (request) => {
  const token = await getSessionToken();
  request.headers.set("x-session-token", token);
  return request;
});
```


### Backend Implementation

#### Example: Express Middleware

```javascript
import { verify } from "@mittwald/ext-bridge";

app.use((req, res, next) => {
  const token = req.headers["x-session-token"];
  if (!token) return next("router");

  verify(token)
    .then((session) => {
      req.sessionToken = session;
      next();
    })
    .catch(() => res.sendStatus(401));
});
```


### Token Structure

Session tokens include the following payload:

```javascript
type SessionTokenPayload = {
  sessionId: string;
  userId: string;
  extensionId: string;
  extensionInstanceId: string;
  contextId: string;
  context: "project" | "organization";
  scopes: string[];
};
```


## 🧩 Available Frontend Fragments

| Fragment Path                                    | Description                          | Additional Properties |
| ------------------------------------------------ | ------------------------------------ | ---------------------- |
| `/projects/project/menu/section/extensions/item` | Menu entry in the project overview   | `projectId`            |
| `/projects/project/apps/detail/menu-top/item`    | Tab in an app's detail view          | `projectId`, `appId`   |
| `/customers/customer/menu/section/extensions/item` | Menu entry in an organization        | `customerId`           |


## 🧷 Storing Frontend Fragments in Your Extension

To register your frontend fragments, call the API:

```plaintext
PATCH https://api.mittwald.de/v2/contributors/{contributorId}/extensions/{extensionId}
```

### Example Configuration

```json
{
  "/projects/project/menu/section/extensions/item": {
    "url": "https://my-extension.com/project/:projectId",
    "additionalProperties": {
      "icon": "<svg>...</svg>",
      "title": "{\"de\": \"Meine Extension\"}"
    }
  }
}
```

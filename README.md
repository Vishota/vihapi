# vihapi

A minimal HTTP API framework on top of `node:http`: a description object maps URLs to handlers, an error is an `HttpError` with a status code, and the answer to an error is JSON.

```sh
npm install vihapi
```

```ts
import api, { HttpError } from 'vihapi/Api'

const server = api({
  '/ping': {
    conditions: [async (req) => {
      if (req.headers.authorization === undefined) throw new HttpError(401, 'no token')
    }],
    handler: async (req, res) => { res.end('pong') },
  },
})

server.listen(3000)
```

Routing is by exact URL (case and repeated slashes are normalised, the query string is ignored). A condition guards the handler by throwing; its boolean result is not used. A handler answers the request itself or throws an `HttpError`.

Published as 1.1.4 on npm; written in 2023 for my own projects.

README written with AI assistance.

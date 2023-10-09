## Login

Dlool uses JWT-Auth. It is possible to generate a token using this SDK, but it isn't yet possible to use it, because no endpoints that would require auth are currently implemented.

```js
const tokenPromise = dlool.auth.login({ username: 'admin', password: 'admin' }).then((data) => data.token)
```

The token is of type `string` and is valid for 1 hour.
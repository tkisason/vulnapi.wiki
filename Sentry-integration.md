To show how to leverage sentry:

Add:

```
import sentry_sdk
from sentry_sdk.integrations.asgi import SentryAsgiMiddleware
sentry_sdk.init(dsn="https://<DSN>@sentry.io/<ID>")
```

add `app = SentryAsgiMiddleware(app)` to the end to wrap the app into ASGI middleware. 
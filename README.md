# xk6-mq

Send messages to an IBM MQ queue from a custom [k6](https://grafana.com/docs/k6/latest/)
binary. The extension can put a timestamped string or the contents of a
local file. It opens the queue for output only.

## Build

The Makefile targets Linux x86-64. Install Go 1.24 or newer, Make, a C
compiler and the [IBM MQ client](https://github.com/ibm-messaging/mq-golang)
with its development headers. The build expects `inc` and `lib64` under
`MQ_INSTALL_PATH` (default `/opt/mqm`).

```sh
make install-xk6
export PATH="$(go env GOPATH)/bin:$PATH"
make build
./k6 version
```

Use the local `./k6` binary. The stock k6 binary does not include
`k6/x/mq`. Use the explicit targets above when the client is already
installed. The default Make target runs a clean step that removes the
configured MQ installation directory.

## Configure a test queue

Set these environment variables in the shell that launches k6. Ensure
the queue exists and the test account has permission to put messages.

| Variable | Meaning | Default or source |
| --- | --- | --- |
| `Q_HOST` | MQ server hostname | `localhost` |
| `Q_PORT` | Listener port | `1414` |
| `Q_CHANNEL` | Client channel | `DEV.APP.SVRCONN` |
| `QMGR_NAME` | Queue manager | `qm1` |
| `Q_NAME` | Output queue | `DEV.QUEUE.1` |
| `Q_USERNAME` | MQ user | Set for your test account |
| `Q_PASSWORD` | MQ password | Supply through the environment |

Use disposable test credentials and keep the logs private. The current
implementation logs connection options during startup.

## Send one message

Save this as `put.js` and run `./k6 run --vus 1 --iterations 1 put.js`
against your test queue.

```js
import mq from 'k6/x/mq';

mq.start();

export default function () {
    mq.put();
}
```

| JavaScript call | Behaviour |
| --- | --- |
| `mq.start()` | Connect to the queue manager and open the output queue before sending. |
| `mq.put()` | Send a text message containing the current time in RFC 3339 format. |
| `mq.putter(fileName)` | Read the local file on each call and send its bytes as one message. |

For a file payload, see [examples/mqput.js](examples/mqput.js). Supply
your own `examples/test.zip` or edit the filename, then run
`./k6 run --vus 1 --iterations 1 examples/mqput.js` from the repository root.

## Read the results

The extension logs connection and put activity. It does not register
custom metrics. In the [k6 summary](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/),
`iterations` counts completed script iterations and `iteration_duration`
measures the entire iteration, including file reads when using `putter`.
Neither measures end-to-end delivery. Check errors and verify receipt
independently with a consumer on the test queue.

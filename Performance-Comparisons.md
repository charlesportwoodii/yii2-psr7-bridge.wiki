Metrics for this page are derived from a 60s, 25 concurrent user `siege` test against a Yii2 applications. The `siege` command used is as follows:

```
siege -c25 -t60S --no-parser http://127.0.0.1:8080
```

> Note that these are point-in-time results. Your results may differ. This page exists to illustrate the potential speedup between default implementations and a PSR7 task runner.

## Yii2 App Basic

Yii2 App Basic was last tested against [Yii2 App Basic 2.0.14](https://github.com/yiisoft/yii2-app-basic/tree/2.0.14).

### Yii2 App Basic with built in PHP Server

Results are derived against the php built in server `./yii serve`.

#### Data

| Label | Data |
|------|-------|
| Transactions | 14964 hits |
| Availability| 100.00 % |
| Elapsed time | 59.18 secs |
| Data transferred | 389.69 MB |
| Response time | 0.10 secs |
| Transaction rate | 252.86 trans/sec |
| Throughput | 6.58 MB/sec |
| Concurrency | 24.97 |
| Successful transactions | 14964 |
| Failed transactions | 0 |
| Longest transaction | 0.20 |
| Shortest transaction | 0.09 |

#### Technical Notes

- `./yii serve` also serves assets from the `web/assets` folder, so the raw data transferred would be higher. Throughput is also expected to be higher.

### Yii2 App Basic + PSR7 Bridge + RoadRunner

Results were derived against a [RoadRunner](https://github.com/spiral/roadrunner) instance with a single persistent worker.

```yaml
rpc:
  enable: true

http:
  address: 0.0.0.0:8081
  workers:
    command: "./../roadrunner"
    pool:
      numWorkers: 1
      #maxJobs: 1
```

The `roadrunner` script used is shown as follows:

```php
#!/usr/bin/env php
<?php

ini_set('display_errors', 'stderr');
require_once __DIR__ . '/../vendor/autoload.php';

$relay = new Spiral\Goridge\StreamRelay(STDIN, STDOUT);
$psr7 = new Spiral\RoadRunner\PSR7Client(new Spiral\RoadRunner\Worker($relay));

defined('YII_DEBUG') or define('YII_DEBUG', true);
defined('YII_ENV') or define('YII_ENV', 'dev');

$config = require_once __DIR__ . '/bootstrap.php';

while ($request = $psr7->acceptRequest()) {
    try {
        $application = (new \yii\Psr7\web\Application($config, $request));
        $psr7->respond($application->handlePsr7Request());
        unset($application);
        gc_collect_cycles();
    } catch (\Throwable $e) {
        $psr7->getWorker()->error((string)$e);
    }
}
```
#### Data
| Label | Data |
|------|-------|
| Transactions | 42486 hits |
| Availability | 99.77 % |
| Elapsed time | 59.98 secs |
| Data transferred | 160.68 MB |
| Response time | 0.04 secs |
| Transaction rate | 708.34 trans/sec |
| Throughput | 2.68 MB/sec |
| Concurrency | 24.93 |
| Successful transactions | 2486 |
| Failed transactions | 97 |
| Longest transaction | 0.16 |
| Shortest transaction | 0.02 |

#### Technical Notes

- Yii2 has ~ 0.33% failure rate due to out-of-memory exceptions that occur. For the time being this is likely unavoidable without more explicit gc cleanups by the `yii\Psr7\web\Application` component.
- The failure rate only shows up in siege tests. Normal browsing doesn't trigger the error at the same frequency.
- Throughput and Data transferred rates will be lower since go's built in web server is handling static assets in `web/assets` and `web/css`.
- PSR7 implementation has roughly 183.92% performance increase even with errors.
- PSR7 implementation can process roughly 180.13% more requests than the built in PHP web server.

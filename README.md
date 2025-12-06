# Things-Kit Redis

**Redis Cache Implementation for Things-Kit**

Lifecycle-managed Redis client that implements the cache.Cache interface.

## Installation

```bash
go get github.com/things-kit/things-kit-redis
```

## Features

- Implements the cache.Cache interface
- Automatic lifecycle management
- Configuration via Viper or environment variables
- Graceful connection and shutdown
- Direct access to underlying Redis client for advanced use cases

## Quick Start

```go
package main

import (
    "context"
    "github.com/things-kit/things-kit/app"
    "github.com/things-kit/things-kit/logging"
    "github.com/things-kit/things-kit/viperconfig"
    "github.com/things-kit/things-kit-redis"
    "github.com/things-kit/things-kit-cache"
)

func main() {
    app.New(
        viperconfig.Module,
        logging.Module,
        redis.Module,
        fx.Invoke(UseCache),
    ).Run()
}

func UseCache(cache cache.Cache) {
    ctx := context.Background()
    
    // Set a value
    cache.Set(ctx, "user:123", "John Doe", time.Hour)
    
    // Get a value
    val, err := cache.Get(ctx, "user:123")
}
```

## Configuration

Via `config.yaml`:
```yaml
redis:
  host: localhost
  port: 6379
  password: ""
  db: 0
```

Or environment variables:
```bash
export REDIS_HOST=localhost
export REDIS_PORT=6379
export REDIS_PASSWORD=secret
export REDIS_DB=0
```

## Advanced Usage

Access the underlying Redis client directly:

```go
func AdvancedRedisUsage(client *redis.Client) {
    // Use full Redis features
    client.HSet(ctx, "user:123", "name", "John", "age", "30")
}
```

## License

MIT License - see LICENSE file for details

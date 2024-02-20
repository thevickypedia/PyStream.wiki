
Environment variables can be loaded from a `.env` file. All env vars are validated using `pydantic`

> PyStream supports custom filename to load the env vars.<br>
> All environment variables are case insensitive.

<details>
<summary><strong>How to use a custom filename for environment variables?</strong></summary>

PyStream can use any file as source for environment variables.

**Example**

```python
import asyncio
import os

import pystream

os.environ['env_file'] = "custom.txt"

if __name__ == '__main__':
    asyncio.run(pystream.start())
```
</details>

# Evaluation: hosted sandbox

PRI is a TypeScript web service, so no evaluation image is published (decision D4).
Vlaander runs a hosted sandbox from the sealed source for the evaluation period; ask sales@vlaander.com for
access. The sandbox holds no production data, is reset when the evaluation ends, and is not licensed
for production use. A licence is at https://www.vlaander.com/products/pri/.

The acceptance suite runs against it:

```bash
ACCEPTANCE_BASE_URL=<sandbox URL> ./acceptance/run.sh
```

# Mystoq Maystro Bridge

> Open helper to bridge a [Maystro Delivery](https://maystro-delivery.com)
> account with a [Mystoq](https://mystoq.com) store.

```bash
npm install @mystoq/maystro-bridge
```

```js
import { MaystroBridge } from "@mystoq/maystro-bridge";
const maystro = new MaystroBridge({ apiToken: process.env.MAYSTRO_TOKEN });
const order = await maystro.createOrder({ order: mystoqOrder, productPrice: 3490 });
```

Mystoq supports Maystro natively. This is for custom integrations.

## License

MIT.

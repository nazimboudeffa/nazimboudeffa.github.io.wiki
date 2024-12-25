ubuntu@vps-1234:~$ sudo su -

root@vps-1234:~# curl -sSL https://dokploy.com/install.sh | sh

```
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  /* config options here */
  eslint: {
    // Warning: This allows production builds to successfully complete even if
    // your project has ESLint errors.
    ignoreDuringBuilds: true,
  },
};

export default nextConfig;
```
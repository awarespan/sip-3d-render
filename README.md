# AWARESPAN 3D Hardware Visualizer (Archived Standalone Source)

The interactive exploded Raspberry Pi assembly from this repository has been integrated into the main AWARESPAN project website: https://github.com/awarespan/awarespan (Hardware page).

This repository preserves the original academic/reference implementation. It is no longer the production deployment target. The standalone Vercel deployment is retired. The renderer is integrated into the AWARESPAN Hardware page; the unified site has a Cloudflare Pages build configuration in the `awarespan` repository.

The integrated viewer uses React 19 and React Three Fiber 9 with Fiber-native damped animation. The 3D assembly is conceptual, not a verified bill of materials; depicted thermal, PIR, cellular, microphone, battery, weatherproofing and deterrence components are not proof of installed or operational hardware.

Local development: run npm ci, npm run dev, npm run lint, npm test and npm run build.

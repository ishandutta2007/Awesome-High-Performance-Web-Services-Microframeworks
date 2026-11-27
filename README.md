# Awesome High-Performance Web Services & Microframeworks 🚀

<div align="center">

<img src="./assets/banner.svg" alt="Awesome High Performance Web Services Microframeworks" width="100%" />

<br/><br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks?style=social&color=white" alt="Repo Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks?style=social&color=white" alt="Repo Forks" /></a>
<a href="https://github.com/ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks?style=flat-square&color=blue" alt="Issues" /></a>
<a href="https://github.com/ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

<br/>

**A definitive, battle-tested curated catalog of ultra-fast web frameworks, asynchronous microservices, V8 isolate edge runtimes, and serverless compute platforms.**

[🌐 SaaS & Hosted Platforms](#-saashosted-platforms) • [🦀 Rust & C++](#-rust--c-ultra-fast-web-frameworks) • [🐹 Go](#-go-high-throughput-microframeworks) • [⚡ JS / TS & Edge](#-javascript-typescript--edge-first-frameworks) • [🐍 Python & JVM](#-python--jvm-asynchronous-microframeworks) • [☁️ Self-Hosted PaaS](#-self-hosted-edge-runtimes-serverless--paas-platforms)

</div>

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🌐 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source Equivalents & Tools](#️-open-source-equivalents--tools)
  - [🦀 Rust & C++ Ultra-Fast Web Frameworks](#-rust--c-ultra-fast-web-frameworks)
  - [🐹 Go High-Throughput Microframeworks](#-go-high-throughput-microframeworks)
  - [⚡ JavaScript, TypeScript & Edge-First Frameworks](#-javascript-typescript--edge-first-frameworks)
  - [🐍 Python & JVM Asynchronous Microframeworks](#-python--jvm-asynchronous-microframeworks)
  - [☁️ Self-Hosted Edge Runtimes, Serverless & PaaS Platforms](#-self-hosted-edge-runtimes-serverless--paas-platforms)
- [🤝 Contributing](#-contributing)
- [💖 Support & Community](#-support--community)
- [📈 Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The global cloud serverless architecture and edge compute hosting sector represents an estimated market size of **$28.5 billion to $35.0 billion**, projected to exceed $90 billion by 2030 at a compound annual growth rate (CAGR) of ~22%. 

The market dynamics exhibit a **moderately fragmented yet tiered oligopolistic structure**: while hyperscalers (Amazon AWS, Microsoft Azure, Google Cloud) capture massive volume through incumbent lock-in and enterprise cloud bundles, hyper-specialized edge networks (Cloudflare) and modern developer-experience platforms (Vercel, Supabase, Fly.io, Railway, Render) fiercely compete and thrive by capturing next-generation microservice workloads with instant deployment cycles, edge isolate architectures, and superior developer ergonomics.

---

## 🌐 SaaS/Hosted Platforms

Commercial managed serverless platforms, edge compute execution environments, and cloud microservice hosting services. Sorted in descending order by company scale (market capitalization / private valuation / revenue tier).

| Platform | Company Valuation / Revenue Tier | Pricing (Starting Paid Tier) | Free Tier Limits (Perpetual / Trial) | Core Capabilities |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Lambda](https://amazon.com)** | **~$2.1T+ Market Cap** (Amazon / AWS Cloud ~$108B+ ARR) | Pay-as-you-go starting at **$0.20 per 1M requests** + $0.0000166667 per GB-second | **1,000,000 requests/month** and **400,000 GB-seconds of compute/month** free indefinitely under the AWS Free Tier. | Flagship event-driven serverless compute runtime with sub-second scaling and native AWS service ecosystem integrations. |
| **[Cloudflare Workers](https://cloudflare.com)** | **~$35B+ Market Cap** (~$1.7B+ ARR) | **Paid Workers Plan at $5.00/month** (includes first 10M requests + $0.30 per additional 1M requests) | **100,000 requests/day**, up to 10ms CPU time per request, across 300+ global edge locations completely free forever. | Distributed V8 isolate runtime executing code directly on edge nodes with zero cold starts and sub-millisecond dispatch. |
| **[Supabase Edge Functions](https://supabase.com)** | **~$5.0B Valuation** (~$50M+ ARR) | **Pro Plan at $25.00/month** (includes 2M function invocations + 8GB database + $2 per additional 1M invocations) | **500,000 edge function invocations/month**, 500MB database, and up to 2 active projects free forever. | Globally distributed TypeScript & Deno edge functions with native Postgres DB, Auth, and Storage integration. |
| **[Vercel Functions](https://vercel.com)** | **~$3.25B Valuation** (~$100M+ ARR) | **Pro Plan at $20.00/user/month** (includes 1,000 GB-hours edge execution and 1M function invocations) | **100,000 edge/serverless requests/day**, 100 GB-hours compute, and 100GB bandwidth free forever for non-commercial projects. | Edge-first deployment platform with seamless framework integrations, global routing, and automatic preview branches. |
| **[Fly.io](https://fly.io)** | **~$1.0B Valuation** (~$30M+ ARR) | **Pay-as-you-go usage plan with a $5.00/month** account credit floor; dedicated micro-VMs from $1.94/month (shared-cpu-1x-256mb) | **Up to 3 shared-CPU-1x 256MB micro-VMs**, 3GB persistent volumes, and 160GB outbound data transfer/month free forever. | Physical hardware cloud running lightweight Firecracker micro-VMs deployed across 30+ regional edge regions. |
| **[Render](https://render.com)** | **~$500M Valuation** (~$25M+ ARR) | **Individual Plan at $19.00/month** + instances starting at $7.00/month (512MB RAM, 0.5 CPU) | **750 free instance hours/month** (spins down after 15 min inactivity), 100GB bandwidth, and free static site hosting forever. | Unified developer cloud for orchestrating web services, background workers, Cron jobs, and managed Postgres. |
| **[Deno Deploy](https://deno.com)** | **~$150M Valuation** (~$10M+ ARR) | **Pro Plan at $10.00/month** (includes 5M requests/month + $2 per extra 1M requests, custom domains) | **1,000,000 requests/month**, 100 GiB outbound data transfer, and 100ms CPU time limit per request free forever. | Multi-tenant distributed V8 isolate engine engineered for instant sub-millisecond edge API execution without cold starts. |
| **[Railway](https://railway.app)** | **~$100M Valuation** (~$15M+ ARR) | **Hobby Plan at $5.00/month** (includes $5 compute credit, 8GB RAM per service, automatic horizontal scaling) | **30-day Free Trial with $5.00 one-time usage credit** and up to 512MB RAM / 1 vCPU execution environment. | Developer-friendly cloud infrastructure offering frictionless Git-push deployments, instant ephemeral staging, and plugins. |
| **[Koyeb](https://koyeb.com)** | **~$30M Valuation** (~$3M+ ARR) | **Starter Plan at $0.00 base + Pay-as-you-go instances from $2.70/month** (Nano micro-VMs) | **1 Nano micro-VM (256MB RAM, 0.1 vCPU)**, 2.5GB persistent volume, 550 hours/month, and global edge routing free forever. | Serverless engine featuring bare-metal Firecracker micro-VM execution, automated edge mesh, and zero-configuration SSL. |
| **[FastAPI Cloud](https://tiangolo.com)** | **Early-Stage Incubator Platform** (~$2M+ Valuation/Tier) | **Developer Tier at $15.00/month** (includes dedicated worker instances, autoscaling, and telemetry) | **14-day full-featured free trial** including 1 managed deployment sandbox, automatic OpenAPI gateway, and monitoring. | Specialized application cloud engineered by the FastAPI creators to streamline high-throughput ASGI microservices. |

---

## 🛠️ Open-Source Equivalents & Tools

Free and open-source software (FOSS) microframeworks, high-throughput HTTP engines, edge runtimes, and self-hosted PaaS/serverless platforms. **Each category is sorted in descending order by repository Stars_Count.**

### 🦀 Rust & C++ Ultra-Fast Web Frameworks

* **[Axum](https://github.com/tokio-rs/axum)** [![Stars](https://img.shields.io/github/stars/tokio-rs/axum?style=social&color=white)](https://github.com/tokio-rs/axum/stargazers) - Ergonomic and modular web application framework built on Tokio, Tower, and Hyper for high-concurrency Rust microservices.
* **[Rocket](https://github.com/rwf2/Rocket)** [![Stars](https://img.shields.io/github/stars/rwf2/Rocket?style=social&color=white)](https://github.com/rwf2/Rocket/stargazers) - Type-safe, blazingly fast web framework for Rust focused on developer ergonomics, security, and minimal boilerplate.
* **[Actix Web](https://github.com/actix/actix-web)** [![Stars](https://img.shields.io/github/stars/actix/actix-web?style=social&color=white)](https://github.com/actix/actix-web/stargazers) - Powerful, pragmatic, and extremely fast web framework for Rust consistently leading TechEmpower benchmarks.
* **[uWebSockets](https://github.com/uNetworking/uWebSockets)** [![Stars](https://img.shields.io/github/stars/uNetworking/uWebSockets?style=social&color=white)](https://github.com/uNetworking/uWebSockets/stargazers) - Simple, secure, and standards-compliant C/C++ web server and WebSocket transport engineered for extreme throughput.
* **[Drogon](https://github.com/drogonframework/drogon)** [![Stars](https://img.shields.io/github/stars/drogonframework/drogon?style=social&color=white)](https://github.com/drogonframework/drogon/stargazers) - Ultra high-performance C++14/17 HTTP application framework built on non-blocking I/O for massive concurrency.
* **[Loco](https://github.com/loco-rs/loco)** [![Stars](https://img.shields.io/github/stars/loco-rs/loco?style=social&color=white)](https://github.com/loco-rs/loco/stargazers) - The Rails of the Rust world: a productive, robust, and batteries-included web framework built on top of Axum.
* **[Salvo](https://github.com/salvo-rs/salvo)** [![Stars](https://img.shields.io/github/stars/salvo-rs/salvo?style=social&color=white)](https://github.com/salvo-rs/salvo/stargazers) - Extremely simple and powerful Rust web backend framework offering native HTTP/3, OpenAPI, and unified routing.
* **[Poem](https://github.com/poem-web/poem)** [![Stars](https://img.shields.io/github/stars/poem-web/poem?style=social&color=white)](https://github.com/poem-web/poem/stargazers) - Full-featured, easy-to-use, and blazingly fast web microframework for Rust with built-in OpenAPI and GraphQL support.

### 🐹 Go High-Throughput Microframeworks

* **[Gin](https://github.com/gin-gonic/gin)** [![Stars](https://img.shields.io/github/stars/gin-gonic/gin?style=social&color=white)](https://github.com/gin-gonic/gin/stargazers) - High-performance HTTP web framework featuring a Martini-like API with ultra-fast radix-tree routing and zero allocation parsing.
* **[Fiber](https://github.com/gofiber/fiber)** [![Stars](https://img.shields.io/github/stars/gofiber/fiber?style=social&color=white)](https://github.com/gofiber/fiber/stargazers) - Express-inspired web framework written in Go built on top of Fasthttp for zero-memory-allocation speed.
* **[go-zero](https://github.com/zeromicro/go-zero)** [![Stars](https://img.shields.io/github/stars/zeromicro/go-zero?style=social&color=white)](https://github.com/zeromicro/go-zero/stargazers) - Web and RPC framework with built-in engineering practices, concurrency control, and microservice governance.
* **[Echo](https://github.com/labstack/echo)** [![Stars](https://img.shields.io/github/stars/labstack/echo?style=social&color=white)](https://github.com/labstack/echo/stargazers) - High-performance, extensible, minimalist Go web framework with an optimized HTTP router and robust middleware ecosystem.
* **[Fasthttp](https://github.com/valyala/fasthttp)** [![Stars](https://img.shields.io/github/stars/valyala/fasthttp?style=social&color=white)](https://github.com/valyala/fasthttp/stargazers) - Fast HTTP engine for Go designed to handle up to 10x more requests per second than standard `net/http` with minimal GC overhead.
* **[Chi](https://github.com/go-chi/chi)** [![Stars](https://img.shields.io/github/stars/go-chi/chi?style=social&color=white)](https://github.com/go-chi/chi/stargazers) - Lightweight, idiomatic, and composable router for building large Go HTTP services using standard `net/http` handlers.
* **[Hertz (CloudWeGo)](https://github.com/cloudwego/hertz)** [![Stars](https://img.shields.io/github/stars/cloudwego/hertz?style=social&color=white)](https://github.com/cloudwego/hertz/stargazers) - High-performance, extensible HTTP framework designed by ByteDance for ultra-large-scale microservice architectures.

### ⚡ JavaScript, TypeScript & Edge-First Frameworks

* **[Express](https://github.com/expressjs/express)** [![Stars](https://img.shields.io/github/stars/expressjs/express?style=social&color=white)](https://github.com/expressjs/express/stargazers) - Fast, unopinionated, minimalist web framework for Node.js powering millions of production microservices globally.
* **[Fastify](https://github.com/fastify/fastify)** [![Stars](https://img.shields.io/github/stars/fastify/fastify?style=social&color=white)](https://github.com/fastify/fastify/stargazers) - Fast and low-overhead web framework for Node.js focused on developer experience and schema-based JSON serialization.
* **[Koa](https://github.com/koajs/koa)** [![Stars](https://img.shields.io/github/stars/koajs/koa?style=social&color=white)](https://github.com/koajs/koa/stargazers) - Next-generation web framework designed by the team behind Express, utilizing async functions to eliminate callback hell.
* **[Hono](https://github.com/honojs/hono)** [![Stars](https://img.shields.io/github/stars/honojs/hono?style=social&color=white)](https://github.com/honojs/hono/stargazers) - Small, simple, and ultrafast web framework built on Web Standards that runs seamlessly on Cloudflare Workers, Deno, Bun, and Node.js.
* **[ElysiaJS](https://github.com/elysiajs/elysia)** [![Stars](https://img.shields.io/github/stars/elysiajs/elysia?style=social&color=white)](https://github.com/elysiajs/elysia/stargazers) - Ergonomic TypeScript web framework supercharged by Bun featuring end-to-end type safety and ahead-of-time code compilation.
* **[Nitro](https://github.com/unjs/nitro)** [![Stars](https://img.shields.io/github/stars/unjs/nitro?style=social&color=white)](https://github.com/unjs/nitro/stargazers) - Next-generation open-source server engine powering Nuxt, compiling universal web APIs for any cloud or edge runtime.
* **[Kyojin](https://github.com/yamz-labs/kyojin)** [![Stars](https://img.shields.io/github/stars/yamz-labs/kyojin?style=social&color=white)](https://github.com/yamz-labs/kyojin/stargazers) - High-performance, lightweight microservice framework engineered for low-latency TypeScript backend architectures.

### 🐍 Python & JVM Asynchronous Microframeworks

* **[FastAPI](https://github.com/fastapi/fastapi)** [![Stars](https://img.shields.io/github/stars/fastapi/fastapi?style=social&color=white)](https://github.com/fastapi/fastapi/stargazers) - Modern, high-performance Python web framework for building APIs based on standard Python type hints, Starlette, and Pydantic.
* **[Sanic](https://github.com/sanic-org/sanic)** [![Stars](https://img.shields.io/github/stars/sanic-org/sanic?style=social&color=white)](https://github.com/sanic-org/sanic/stargazers) - Async Python 3.8+ web server and framework built to run fast, supporting non-blocking async/await and custom event loops.
* **[Quarkus](https://github.com/quarkusio/quarkus)** [![Stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=social&color=white)](https://github.com/quarkusio/quarkus/stargazers) - Kubernetes-native Java stack tailored for OpenJDK HotSpot and GraalVM featuring supersonic startup speeds and tiny memory footprint.
* **[Starlette](https://github.com/encode/starlette)** [![Stars](https://img.shields.io/github/stars/encode/starlette?style=social&color=white)](https://github.com/encode/starlette/stargazers) - Lightweight ASGI framework/toolkit ideal for building high-performance asyncio services in Python.
* **[Litestar](https://github.com/litestar-org/litestar)** [![Stars](https://img.shields.io/github/stars/litestar-org/litestar?style=social&color=white)](https://github.com/litestar-org/litestar/stargazers) - Production-ready, highly performant, and flexible ASGI API framework with first-class OpenAPI 3.1 and dependency injection.
* **[Robyn](https://github.com/sansyrox/robyn)** [![Stars](https://img.shields.io/github/stars/sansyrox/robyn?style=social&color=white)](https://github.com/sansyrox/robyn/stargazers) - Super-fast, async Python web framework backed by an ultra-fast multi-threaded Rust runtime engine.
* **[Micronaut](https://github.com/micronaut-projects/micronaut-core)** [![Stars](https://img.shields.io/github/stars/micronaut-projects/micronaut-core?style=social&color=white)](https://github.com/micronaut-projects/micronaut-core/stargazers) - Modern, JVM-based full-stack microframework designed for building modular microservice and serverless apps with no reflection.
* **[BlackSheep](https://github.com/RobertoPrevato/BlackSheep)** [![Stars](https://img.shields.io/github/stars/RobertoPrevato/BlackSheep?style=social&color=white)](https://github.com/RobertoPrevato/BlackSheep/stargazers) - Asynchronous web framework for Python built with Cython for rapid request parsing and low latency.

### ☁️ Self-Hosted Edge Runtimes, Serverless & PaaS Platforms

* **[Coolify](https://github.com/coollabsio/coolify)** [![Stars](https://img.shields.io/github/stars/coollabsio/coolify?style=social&color=white)](https://github.com/coollabsio/coolify/stargazers) - An open-source, self-hostable Heroku / Netlify / Vercel alternative for deploying applications, databases, and microservices on any server.
* **[Dokku](https://github.com/dokku/dokku)** [![Stars](https://img.shields.io/github/stars/dokku/dokku?style=social&color=white)](https://github.com/dokku/dokku/stargazers) - Docker-powered mini-Heroku: the smallest PaaS implementation you've ever seen, enabling effortless `git push` deployments.
* **[OpenFaaS](https://github.com/openfaas/faas)** [![Stars](https://img.shields.io/github/stars/openfaas/faas?style=social&color=white)](https://github.com/openfaas/faas/stargazers) - Cloud-native serverless framework to deploy event-driven functions and microservices with any container on Kubernetes or Docker.
* **[CapRover](https://github.com/caprover/caprover)** [![Stars](https://img.shields.io/github/stars/caprover/caprover?style=social&color=white)](https://github.com/caprover/caprover/stargazers) - Extremely easy, enterprise-grade automated PaaS providing automated Docker builds, free Let's Encrypt SSL, and zero-downtime deploys.
* **[workerd (Cloudflare)](https://github.com/cloudflare/workerd)** [![Stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white)](https://github.com/cloudflare/workerd/stargazers) - The open-source JavaScript and WebAssembly runtime powering Cloudflare Workers, runnable locally or self-hosted on bare metal.
* **[Spin (Fermyon)](https://github.com/fermyon/spin)** [![Stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers) - Open-source developer framework for building and orchestrating fast, secure, cold-start-free WebAssembly microservices.
* **[Knative](https://github.com/knative/serving)** [![Stars](https://img.shields.io/github/stars/knative/serving?style=social&color=white)](https://github.com/knative/serving/stargazers) - Enterprise Kubernetes-based platform to deploy and manage modern serverless workloads with auto-scaling to zero.
* **[Supabase Edge Runtime](https://github.com/supabase/edge-runtime)** [![Stars](https://img.shields.io/github/stars/supabase/edge-runtime?style=social&color=white)](https://github.com/supabase/edge-runtime/stargazers) - Open-source Deno-based server runtime engineered for hosting and scaling multi-tenant edge functions anywhere.

---

## 🤝 Contributing

Contributions, benchmark updates, and new framework recommendations are warmly welcomed! 🌟

1. 🍴 Fork the repository.
2. 🌿 Create your feature branch (`git checkout -b feature/amazing-microframework`).
3. 📝 Add your project under the appropriate category with exact GitHub Stars_Badge, link to stargazers, and concise technical description.
4. 🚀 Commit your changes (`git commit -m 'Add AmazingFramework'`).
5. 📤 Push to the branch (`git push origin feature/amazing-microframework`).
6. 🎯 Open a Pull Request.

---

## 💖 Support & Community

Thank you so much for exploring and using this repository! If this curated list helped you identify the right high-performance framework or edge runtime for your stack, please consider supporting the project:

- 🌟 **Star the repository** to show your appreciation and help other developers discover it.
- 🍴 **Fork and share** with your teammates, engineering communities, and networks.
- ☕ **Buy me a coffee / Sponsor**: If you find this project valuable, you can support future development and maintenance directly via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-High-Performance-Web-Services-Microframeworks&type=date&legend=top-left)

---

<div align="center">

Maintained with ❤️ by [Ishan Dutta](https://github.com/ishandutta2007) and awesome open-source contributors.

</div>

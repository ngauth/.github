# ngauth

**Lightweight OAuth 2.0 & OpenID Connect Server for Integration Testing**

<div align="center">

[![GitHub stars](https://img.shields.io/github/stars/ngauth/server?style=social)](https://github.com/ngauth/server)
[![Docker Pulls](https://img.shields.io/docker/pulls/ngauth/server)](https://hub.docker.com/r/ngauth/server)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/ngauth/server/blob/main/LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/ngauth/server)](https://github.com/ngauth/server/releases)

</div>

## About

ngauth is a fast, lightweight OAuth 2.0 authorization server and OpenID Connect provider designed specifically for **integration testing**, **development**, and **CI/CD pipelines**.

### Why ngauth?

- ⚡ **Fast Startup** - Ready in 2-3 seconds
- 🪶 **Lightweight** - ~50MB memory, 171MB Docker image
- 🔧 **Zero Configuration** - Works out-of-the-box
- ✅ **Full Compliance** - OAuth 2.0 (RFC 6749) & OIDC Core 1.0
- 🧪 **Testing Focus** - Built for Testcontainers and integration tests
- 🌐 **Multi-Language** - Examples in Java, .NET, Python, Go, Node.js

## Quick Start

```bash
docker run -d -p 3000:3000 ngauth/server:1.0.0
```

## Projects

### [ngauth/server](https://github.com/ngauth/server)

The main OAuth 2.0 & OpenID Connect server implementation.

- Full OAuth 2.0 and OIDC compliance
- RS256 JWT signing with JWKS discovery
- Dynamic client registration
- Rate limiting and security features
- 174 automated tests

**Perfect for:**
- Integration testing with Testcontainers
- Development environments
- CI/CD pipelines
- Learning OAuth 2.0 and OIDC

## Get Involved

- 📖 [Documentation](https://github.com/ngauth/server#readme)
- 🐛 [Report Issues](https://github.com/ngauth/server/issues)
- 💡 [Request Features](https://github.com/ngauth/server/issues/new)
- 🤝 [Contributing Guide](https://github.com/ngauth/server/blob/main/CONTRIBUTING.md)

## License

All ngauth projects are released under the [MIT License](https://github.com/ngauth/server/blob/main/LICENSE).

---

<div align="center">

**[Website](https://github.com/ngauth/server)** • **[Documentation](https://github.com/ngauth/server#readme)** • **[Docker Hub](https://hub.docker.com/r/ngauth/server)**

</div>

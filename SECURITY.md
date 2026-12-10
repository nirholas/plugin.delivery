# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | ✅ Active support  |
| < 1.0   | ❌ No support      |

## Reporting a Vulnerability

We take security seriously. If you discover a security vulnerability in Plugin Delivery or any SperaxOS component:

### Do NOT

- Open a public GitHub issue
- Post about it on social media
- Exploit the vulnerability

### Do

1. **GitHub:** use [private vulnerability reporting](https://github.com/nirholas/plugin.delivery/security/advisories/new) on this repository, or
2. **Email:** Send details to security@sperax.io
3. **Include:**
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Any suggested fixes

### Response Timeline

- **24 hours:** Initial acknowledgment
- **72 hours:** Preliminary assessment
- **7 days:** Detailed response with fix timeline
- **30 days:** Public disclosure (coordinated)

### Scope

This policy covers:

- `@sperax/plugin-sdk`
- `@sperax/chat-plugins-gateway`
- plugin.delivery website
- Official SperaxOS plugins

### Out of Scope

- Third-party plugins
- Vulnerabilities in dependencies (report to upstream)
- Social engineering attacks

## Security Best Practices for Plugin Developers

### Manifest Security

```json
{
  "api": [
    {
      "url": "https://your-secure-api.com/endpoint",
      // Always use HTTPS
    }
  ]
}
```

### API Security

- Validate all inputs
- Use rate limiting
- Implement proper CORS
- Never expose secrets in client-side code

### Data Handling

- Don't store sensitive user data
- Use encryption for any stored data
- Follow data minimization principles

---

Thank you for helping keep SperaxOS secure! 🛡️

## Reporting a Vulnerability

If you discover a security issue, please report it responsibly:

1. **Do NOT** open a public issue
2. Email the maintainer or open a private security advisory on GitHub
3. Include steps to reproduce the vulnerability
4. Allow reasonable time for a fix before disclosure

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. Run it on Node 24 LTS, or Node 22.20 or later. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| Keys and signatures | A scan with three.ws `pq-scan` finds no key exchange, signature or wallet key code in this repository. | Nothing to migrate beyond the transport above. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->

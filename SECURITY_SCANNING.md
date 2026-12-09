# Security Scanning & Malware Protection

AegisMint implements comprehensive automated security scanning to protect against supply chain attacks, malware injection, and malicious code.

## 🛡️ Protection Measures

### 1. Malware Screening

Our CI/CD pipeline automatically scans for:

**Rust-Specific Threats:**
- External process execution in smart contracts
- Network operations (contracts should be fully isolated)
- File system access attempts
- Unsafe memory operations requiring review
- Suspicious base64/hex decoding patterns
- Direct memory manipulation

**Dependency Security:**
- Typosquatting detection for Stellar/Soroban packages
- Git dependency warnings (supply chain risk)
- Wildcard version constraints (unpredictable behavior)
- Known vulnerability scanning via `cargo-audit`

### 2. Code Obfuscation Detection

**Hidden Malware Patterns:**
- Code hidden after unusually long whitespace (200+ spaces)
- Unicode homoglyphs (Cyrillic character spoofing)
- Right-to-left override characters (filename spoofing)
- Suspicious long-whitespace comments

### 3. GitHub Actions Security

**Workflow Safety Checks:**
- Piped shell execution from downloads (`curl | bash`)
- Base64 decoded command execution
- Hardcoded secrets in workflow files
- Unpinned third-party actions (supply chain risk)

### 4. Secret Detection

**Automated Leak Prevention:**
- TruffleHog integration for secret scanning
- Private key detection
- API key pattern matching
- Credential leak monitoring

### 5. Dependency Review

**Pull Request Protection:**
- Automatic dependency security review
- Vulnerability severity checking (moderate+)
- New dependency approval workflow

## 📊 Scan Triggers

Security scans run:
- ✅ On every push to `main` and `dev` branches
- ✅ On every pull request
- ✅ Weekly scheduled scans (Sunday midnight UTC)
- ✅ Manual workflow dispatch

## 🚨 Handling Security Findings

### Critical Issues (Build Fails)
- Malicious code patterns detected
- Known vulnerabilities (moderate+)
- Hardcoded secrets
- Typosquatted dependencies

### Warnings (Build Continues)
- Unsafe Rust blocks (require code review)
- Unpinned GitHub Actions
- Git dependencies

## 🔍 Manual Security Review

Before merging security-sensitive changes:

1. **Review unsafe blocks**: All `unsafe` Rust requires justification
2. **Audit new dependencies**: Check crate reputation and audit status
3. **Verify external calls**: Ensure no network/filesystem access
4. **Test authorization**: Confirm `require_auth()` on all mutating functions

## 📝 Reporting Security Issues

See [SECURITY.md](SECURITY.md) for vulnerability disclosure procedures.

## 🔗 Security Resources

- [Soroban Security Best Practices](https://soroban.stellar.org/docs/learn/security)
- [Rust Security Guidelines](https://anssi-fr.github.io/rust-guide/)
- [Supply Chain Security](https://github.com/ossf/scorecard)

## ✅ Security Badges

[![Security Scan](https://github.com/AegisMint-Labs/aegismint-contract/workflows/Security%20Scan/badge.svg)](https://github.com/AegisMint-Labs/aegismint-contract/actions/workflows/security-scan.yml)
[![OpenSSF Scorecard](https://img.shields.io/badge/OpenSSF-Scorecard-blue)](https://github.com/ossf/scorecard)

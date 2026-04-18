# Secure Coding Principles

VoucherVault is developed with security in mind:

* Configuration and deployment management
  * Version control via git (here GitHub)
  * Adhering to [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification
  * Automated changelogs, release notes and Docker image builds via [CI](https://docs.github.com/de/actions/automating-builds-and-tests/about-continuous-integration)
  * Automated SAST scanning of Python code by Bandit via [CI](https://docs.github.com/de/actions/automating-builds-and-tests/about-continuous-integration)
* Secure initial admin user provisioning with an auto-generated password
* Proper implementation of authentication checks
* Proper implementation of authorization checks
* Proper implementation of session management
* Input and output validation tests + sanitizations
* Proper error handling

# Security in Django Framework

Additionally, the Django framework does a great job at preventing known OWASP Top 10 issues such as Cross-Site Scripting (XSS), SQL Injections (SQLi), Cross-Site Request Forgery (CSRF) and many more. 

May read [here](https://docs.djangoproject.com/en/5.0/topics/security/).

# Security via SAST

Moreover, CI workflow tasks are executed that run various security checks:

- [Bandit](https://github.com/PyCQA/bandit) — SAST scanner against VoucherVault's Python code
- [Semgrep](https://semgrep.dev/) — SAST scanner using rulesets for OWASP Top 10, secrets, XSS, and Python-specific issues
- [Syft](https://github.com/anchore/syft) + [Grype](https://github.com/anchore/grype) — Software Composition Analysis (SCA) that generates a Software Bill of Materials (SBOM) and scans it for known vulnerabilities in dependencies

If a (high) security issue is identified, the Docker image build process won't be triggered at all and no release will be published. 

This way, in theory, you should never receive a release or new Docker image with publicly known security issues.

# Reporting a Security Issue

Nonetheless, there's is no 100% security.

If you find a security issue in VoucherVault, please contact us.

> [!CAUTION]
> Please refrain from opening public GitHub issues with security details.
>
> Just create a new issue with no details to get in touch.
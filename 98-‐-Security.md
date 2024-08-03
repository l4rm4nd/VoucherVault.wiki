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

Moreover, a CI workflow task is executed that runs the [Bandit](https://github.com/PyCQA/bandit) SAST scanner against VoucherVault's Python code. If any security issue is identified, the Docker image build process won't be triggered at all. 

This way, you should never receive a release or new Docker image with publicly known insecure Python code.

# Reporting a Security Issue

Nonetheless, there's is no 100% security.

If you find a security issue in VoucherVault, please contact us.

> [!CAUTION]
> Please refrain from opening public GitHub issues with security details.
>
> Just create a new issue with no details to get in touch.

# 2FA Authentication

Multi-Factor-Authentication (MFA or 2FA) is only available for OIDC SSO.

You can configure this in your Identity Provider like Authelia or Authentik.

Otherwise, if you use regular authentication via username and password, no MFA/2FA is supported.